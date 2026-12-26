# 07 · STM32G474 ADC

[返回分类目录](../../README.md)　·　上一章 [06 · 半桥 MOSFET 驱动](../../docs/driver/half-bridge.md)

初次使用 G474 可先完成[单通道轮询练习](first-adc.md)。下面改用双通道和 DMA，两套初始化与启动代码分开使用。

本例用 **STM32G474RE、ADC1 规则组、TIM1 定时触发、DMA 循环搬运**，先搭建可观察的双通道采集。每 10 µs 先测电感电流，再测高压母线。示例只启动采集，保持功率驱动禁用。

## 1. 从电压到二进制数

G474 的 ADC 采用逐次逼近（SAR）。采样阶段，输入开关闭合，信号源给内部采样电容充电。保持阶段，开关断开。内部 DAC 从最高位开始试探，比较器判断保留还是清除这一位，直到得到 12 位结果。前一级源阻抗太大或采样时间过短时，电容可能保留上一个通道的电荷。

以 VREF− = VSSA = 0 V 为例，12 位共有 4096 个量化区间，输出码为 0～4095。VREF+ 为 3.300 V 时，理想 1 LSB = 3.300/4096 ≈ **0.806 mV**。本文用 raw/4095 作工程上的端点线性近似，便于与万用表做两点标定。分辨率只描述码距，精度还受参考源、偏置、增益、非线性和噪声影响。

先按具体封装查 VREF+、VDDA 和 VSSA 的引脚及连接，按手册去耦。若 VREF+ 连接 VDDA，电源波动也会改变换算比例。可测量实际参考，或利用 VREFINT 与出厂校准值估计参考电压。**VREFINT 是内部被测信号，VREF+ 是 ADC 的量程基准端。** 加入内部通道时要使能对应路径，满足启动和最小采样时间，并修改扫描序列。

## 2. CubeMX 配置表

新建 STM32G474RE 工程，先确认板上引脚未被其他外设占用。本例假定时钟树里 HCLK 和 TIM1 kernel clock 均为 160 MHz。实际按 Clock Configuration 显示的频率重算，特别注意 APB 分频对定时器时钟的影响。

| 页面或参数 | 示例设置 | 原因 |
| --- | --- | --- |
| PA0 / PA1 | ADC1_IN1 / ADC1_IN2，Analog，No pull | 分别接[电流放大器](../sensing/current.md)和[母线分压](../sensing/voltage.md) |
| ADC1 Common | Independent，Synchronous clock /4 | HCLK/4 = 40 MHz，核对供电和数据手册允许频率 |
| ADC1 基本设置 | 12 bits，Right alignment，Scan Enabled，2 conversions | 规则序列固定两项 |
| Rank 1 | Channel 1，Single-ended，47.5 cycles | 优先采电流，输入已由放大器驱动 |
| Rank 2 | Channel 2，Single-ended，92.5 cycles | 给约 1.82 kΩ 的分压源留建立时间 |
| 触发 | Timer 1 Trigger Out event，Rising edge | 对应 `ADC_EXTERNALTRIG_T1_TRGO`，每个上升沿启动整组 |
| 转换模式 | Continuous Disabled，Discontinuous Disabled，Auto Wait Disabled，Oversampling Disabled | 每次触发转换两项，结束后等待下次触发 |
| 数据 | EOC Single Conversion，DMA Continuous Requests Enabled，Overrun Data Preserved | 每项由 DMA 读取，溢出要报错并检查数据完整性 |
| DMA / DMAMUX | ADC1 请求，Peripheral to Memory，Circular，外设地址固定、内存递增，两端 Half Word | 依次写入 uint16_t 数组，循环覆盖 |
| NVIC | 开启所选 DMA 通道 IRQ，启用 ADC1_2 IRQ 处理 ADC 错误 | 确认中断函数调用对应 HAL 处理函数 |
| TIM1 | Internal Clock，Up，PSC = 0，ARR = 1599，RCR = 0 | 160 MHz / (1 × 1600) = 100 kHz |
| TIM1 CH4 | PWM mode 2，Pulse = 120，内部使用，无需输出引脚 | 向上计数到 120 时 OC4REF 从低变高 |
| TIM1 Master | TRGO = OC4REF，Master/Slave Mode Disabled | 对应 `TIM_TRGO_OC4REF`，不选 TRGO2 或 Update |

若 CubeMX 界面名称有差异，可在生成代码中查 `hadc1.Init.ExternalTrigConv`、`sConfig.Rank`、`sConfig.SamplingTime`、`sConfigOC.OCMode` 和 `sMasterConfig.MasterOutputTrigger`。检查 `MX_DMA_Init()` 在 `MX_ADC1_Init()` 之前运行，ADC 的 MSP 初始化中已通过 `__HAL_LINKDMA` 关联 DMA。

## 3. 算清采样时刻

12 位单端、未开启过采样时，一次转换约占 **采样周期数 + 12.5** 个 ADC 时钟周期。采样时间决定内部电容能充多久，触发周期决定多久开始一组采集。

```text
周期开始        0 µs
TRGO 上升沿     120/160 MHz = 0.750 µs
Rank 1 电流     采样 47.5/40 MHz = 1.1875 µs，含转换共 1.500 µs
Rank 2 电压     采样 92.5/40 MHz = 2.3125 µs，含转换共 2.625 µs
整组转换        4.125 µs < 10 µs
```

忽略触发同步延迟，电流采样约在 0.750～1.938 µs，电压采样在 2.250～4.563 µs，最后一次转换约在 4.875 µs 结束。两路保持时刻相差约 2.625 µs。每路每秒 10 万个样本，DMA 合计每秒搬运 20 万个半字。

在 50% 边沿对齐 PWM 下，下一次理想换管约在 5 µs。实际要用示波器确认开关尖峰、放大器延迟和采样窗口。占空比变化后，固定 CCR4 可能落到换管边沿。可调整触发点或分开采样。若切换为中心对齐模式，重新计算频率、比较事件和有效沿。真正要求两路同时采样时，可研究 ADC1 与 ADC2 双重同步模式，需另配数据打包和 DMA。

数据手册表 67 的 12 位、60 MHz 条件下，92.5 周期对应快速/慢速通道最大外部源阻抗分别为 4.7/3.9 kΩ。这里 40 MHz 下采样窗口更长。该表用于初筛，外部 RC、放大器恢复和通道切换仍须实测。

## 4. HAL 启动和数据换算

以下是 CubeMX 生成工程里的用户代码片段，使用 STM32CubeG4 HAL。ADC1、DMA 和 TIM1 由上表生成。把变量和函数放在能访问 `hadc1`、`htim1` 和 `Error_Handler()` 的用户代码区，初始化后、主循环前调用一次 `Sampling_Start()`。已有同名回调时合并逻辑。

```c
#include <stdint.h>

enum { DMA_WORDS = 64, HALF_WORDS = DMA_WORDS / 2 };
static volatile uint16_t samples[DMA_WORDS] __attribute__((aligned(4)));
static volatile float current_A, bus_V;
static volatile uint32_t valid_blocks, adc_error;
static uint8_t skip_first_block;
static const float vref_V = 3.300f;       // 换成实测值
static const float zero_code = 2047.5f;   // 换成无电流时的平均码

static void Sampling_Start(void)
{
    skip_first_block = 1;
    valid_blocks = 0;
    adc_error = 0;
    if (HAL_ADCEx_Calibration_Start(&hadc1, ADC_SINGLE_ENDED) != HAL_OK) {
        Error_Handler();
        return;
    }
    if (HAL_ADC_Start_DMA(&hadc1, (uint32_t *)(void *)samples,
                          DMA_WORDS) != HAL_OK) {
        Error_Handler();
        return;
    }
    // CH4 已配置为 PWM2，仅用内部 OC4REF，未使能功率输出
    if (HAL_TIM_Base_Start(&htim1) != HAL_OK) {
        HAL_ADC_Stop_DMA(&hadc1);
        Error_Handler();
    }
}

static void Process_Half(const volatile uint16_t *p)
{
    if (skip_first_block) {
        skip_first_block = 0;
        return;
    }
    if (adc_error != 0U) return;

    uint32_t sum_i = 0, sum_v = 0;
    for (unsigned k = 0; k < HALF_WORDS; k += 2) {
        sum_i += p[k];       // Rank 1
        sum_v += p[k + 1];   // Rank 2
    }
    const float pairs = HALF_WORDS / 2.0f;
    const float lsb = vref_V / 4095.0f;
    current_A = ((float)sum_i / pairs - zero_code) * lsb / 0.100f;
    bus_V = ((float)sum_v / pairs) * lsb * 11.0f;
    ++valid_blocks;
}

void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *h)
{
    if (h == &hadc1) Process_Half(samples);
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *h)
{
    if (h == &hadc1) Process_Half(samples + HALF_WORDS);
}

void HAL_ADC_ErrorCallback(ADC_HandleTypeDef *h)
{
    if (h == &hadc1) adc_error = HAL_ADC_GetError(h);
}
```

- 缓冲区使用 GCC 对齐语法，放在 DMA 可访问的 SRAM。长度 64 表示 64 个半字。HAL 的指针类型不会把半字搬运自动改为 32 位。DMA 中的排列是 I₀、V₀、I₁、V₁……。
- DMA 正在写后半段时处理前半段，反之亦然。每半段 16 组，每 **160 µs** 更新一次显示值。中断处理必须在该半段被复用前完成，不在回调里阻塞打印。丢弃启动后的第一个半块，等 valid_blocks 大于零且 adc_error 为零再使用读数。
- 这里用块平均便于调试。100 kHz 逐周期电流环需要每周期及时获得电流并更新 PWM，可另选注入组或低延迟的同步采样方案。应用中还要检查采集超时、故障关断和跨中断读取一致性。示例没有实现闭环或硬件保护。
- 芯片自校准处理 ADC 自身误差。分流器、放大器和分压网络的零点与斜率仍按[电流标定](../sensing/current.md)和[电压标定](../sensing/voltage.md)分别确定。

## 5. 验证与排错

| 现象 | 先检查什么 |
| --- | --- |
| 数组始终为 0 | 检查 TIM1 CNT 是否计数，CH4 是否 PWM2，TRGO 是否取 OC4REF，DMA 请求是否为 ADC1 |
| 数组更新，回调不进 | 检查 DMA 的 NVIC、IRQHandler 与 HAL_DMA_IRQHandler 传入的句柄 |
| 只采一轮 | 同时检查 DMA Circular 和 ADC DMA Continuous Requests，保留外部触发模式 |
| 电流总在零点一侧 | 检查 Rank 顺序、零点标定和减法前的类型转换 |
| 两路互相影响 | 延长采样时间，比较单通道与扫描结果，排查源阻抗、布局及芯片勘误 |
| 偶发跳变或停止更新 | 检查 OVR、DMA 错误、触发间隔、供电噪声和回调耗时 |

用稳定的模拟输入验证。若两项原始码恒为 2668、2707，示例换算应约为 **+5.00 A、24.00 V**。把第一项改为 1427，电流应约为 **−5.00 A**。这组数只验证换算和顺序，不能代替实板采样。

### 两种容易混淆的勘误

按实物芯片修订号查 ES0430 适用范围。以下条目按 Rev 9 编号。

- **§2.7.9，长间隔后首个结果异常。** 距离上次转换或校准超过 1 ms 时，受影响器件应做连续两次转换，舍弃第一次。示例跳过启动首块，运行中若停触发后恢复，也要处理首个结果。
- **§2.7.8，通道切换扰动。** 若需要采用手册的扫描规避方案，同一输入连续排两次，保留第一项、舍弃第二项。序列变为 I、I、V、V 后，本例整组约 8.25 µs。必须同步修改 Rank 数、DMA 索引、平均分母和采样窗口。上面的双 Rank 示例没有应用这一规避方案。

## 原厂资料

- [STM32G474 数据手册](https://www.st.com/resource/en/datasheet/stm32g474re.pdf) 给出引脚复用、参考电源、ADC 时钟和源阻抗限制。
- [RM0440 参考手册](https://www.st.com/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) 说明 ADC 规则序列、EXTSEL、采样周期和 TIM1 主触发。
- [ES0430 芯片勘误](https://www.st.com/resource/en/errata_sheet/dm00500968-stm32g471xx473xx474xx483xx484xx-device-errata-stmicroelectronics.pdf) 列出不同修订版本的限制和规避方法。
- [STM32G4 HAL ADC 头文件](https://github.com/STMicroelectronics/stm32g4xx-hal-driver/blob/master/Inc/stm32g4xx_hal_adc.h) 和 [TIM 头文件](https://github.com/STMicroelectronics/stm32g4xx-hal-driver/blob/master/Inc/stm32g4xx_hal_tim.h) 可用于核对工程中的宏名称。

---

[返回分类目录](../../README.md)　·　上一章 [06 · 半桥 MOSFET 驱动](../../docs/driver/half-bridge.md)
