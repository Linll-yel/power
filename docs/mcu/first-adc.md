# 第一次用 STM32G474 读电压

[返回分类目录](../../README.md)　·　[下一步学习定时器触发和 DMA](stm32g474-adc.md)

第一次练习只做一件事，**转动电位器，在 Keil 里看到数字从接近 0 变到接近 4095**。全程使用开发板低压侧，不接半桥、驱动器或功率母线。

## 先认识几个名字

| 名字 | 在本次练习中的作用 |
| --- | --- |
| PA0 | 芯片的一只引脚，电压从这里进来 |
| ADC1 | 片内第一组模数转换器，负责把电压变成整数 |
| IN1 / Channel 1 | ADC1 选择的输入通道，本例连到 PA0 |
| Rank 1 | 转换顺序中的第一项，单通道时只有这一项 |
| HAL | ST 提供的软件库，调用函数就能启动、等待和读取 ADC |
| hadc1 | CubeMX 生成的 ADC1 句柄，传入它的地址让 HAL 知道操作哪个 ADC |
| 轮询 | 程序启动 ADC 后，等它完成，再读结果 |

## 1. 准备硬件

以 STM32G474RE 为例。先核对板上芯片完整丝印和原理图，确认 PA0 已引出、没有被其他器件驱动。本例假设板上 VDDA 和 VREF+ 均为 3.3 V，VSSA 与板上 GND 相连。若使用独立参考，请用不超过实际参考和输入允许范围的测试电压。

断电接线。准备一个 10 kΩ 线性电位器，两端接板上 3.3 V 和 GND，滑动端接 PA0。接线后用万用表确认滑动端电压范围。

```text
板上 3.3 V ──┐
             ╱
             ╲ 10 kΩ 电位器
             ╱←──────── PA0
             ╲
板上 GND ────┘
```

没有电位器时，可用两只 10 kΩ 电阻串在 3.3 V 和 GND 之间，把中点接 PA0。预计读数约 2048。用 PA0 接 GND 还能验证零点。**不可把 5 V、12 V 或 24 V 直接接进 PA0。** 不使用悬空引脚判断 ADC 是否正常。

## 2. 在 STM32CubeMX 新建工程

1. 在 MCU Selector 中选择实物对应的完整型号。例如芯片丝印为 STM32G474RET6 时选择对应的 STM32G474RETx。若有多个封装选项，按实际封装确定。
2. 在 **System Core → SYS** 将 Debug 选为 **Serial Wire**，保留 SWD 调试引脚。使用内部 HSI，先让 HCLK 为 16 MHz。若板级工程另有时钟配置，则按实际时钟重算。
3. 在引脚图点击 **PA0**，选 **ADC1_IN1**。在 **Analog → ADC1** 中检查以下配置。若界面默认隐藏了某项，查看生成的 `MX_ADC1_Init()` 核对。

| 设置项 | 第一次练习的选择 |
| --- | --- |
| Clock Prescaler | Synchronous clock divided by 4，示例 ADC 时钟 4 MHz |
| Resolution / Data Alignment | 12 bits / Right |
| Scan / Continuous / Discontinuous | 全部关闭 |
| Number of Conversions | 1 |
| External Trigger Conversion Source | Software Start，外部触发边沿 None |
| EOC Selection | End of single conversion |
| Rank 1 | Channel 1，Single-ended，Sampling Time 247.5 cycles |
| DMA Continuous Requests / Oversampling / Low Power Auto Wait | 全部关闭 |
| PA0 | 模拟输入，无上下拉 |

4. 在 **Project Manager** 填好工程名，例如 `G474_FirstADC`，工具链选 **MDK-ARM**。按提示安装 STM32CubeG4 固件包，生成代码。若 Keil 找不到 G474，在 Pack Installer 中安装对应的 STM32G4 器件支持包。
5. 用 Keil 打开生成的 `.uvprojx`，先编译一次，确认未修改的工程能通过。若工程把外设初始化拆到单独的文件里，检查 main.c 是否包含 `adc.h`。

## 3. 在 main.c 里加三段代码

只在 CubeMX 生成的对应 `USER CODE BEGIN` 与 `USER CODE END` 之间填写代码，保留原有标记。下面的三段放在不同位置。

**第一段放在 USER CODE BEGIN PV 区域。** 这两个变量用于调试观察，volatile 让编译器保留每次写入。

```c
volatile uint32_t adc_raw = 0;
volatile float adc_volts = 0.0f;
```

**第二段放在 USER CODE BEGIN 2 区域。** 确认它位于 `MX_ADC1_Init();` 之后、主循环之前。这里只校准一次。

```c
if (HAL_ADCEx_Calibration_Start(&hadc1, ADC_SINGLE_ENDED) != HAL_OK) {
    Error_Handler();
}
```

**第三段放在 while (1) 内的 USER CODE BEGIN 3 区域，位于循环右花括号之前。** 保留原来的 while 和花括号，无需再套一个 while。

```c
for (unsigned n = 0; n < 2; ++n) {
    if (HAL_ADC_Start(&hadc1) != HAL_OK) {
        Error_Handler();
    }
    if (HAL_ADC_PollForConversion(&hadc1, 10) != HAL_OK) {
        Error_Handler();
    }
    uint32_t value = HAL_ADC_GetValue(&hadc1);
    if (HAL_ADC_Stop(&hadc1) != HAL_OK) {
        Error_Handler();
    }
    if (n == 1) {
        adc_raw = value;
        adc_volts = (float)adc_raw * 3.300f / 4095.0f;
    }
}
HAL_Delay(100);
```

每轮先启动转换，最多等 10 ms，读取结果，再停止 ADC。一次转换理论上约为 (247.5+12.5)/4 MHz = **65 µs**。每轮间隔约 100 ms，考虑到部分 G474 修订版长间隔后第一笔转换可能异常，这里连续读两次，只显示第二次。详见 [ES0430 第 2.7.9 节](https://www.st.com/resource/en/errata_sheet/dm00500968-stm32g471xx473xx474xx483xx484xx-device-errata-stmicroelectronics.pdf#page=17)。

## 4. 下载并看结果

使用板载调试器或与板子匹配的外部调试器。使用外接 CMSIS-DAP 时按接口定义核对 SWDIO、SWCLK、GND 和目标电平参考，确认供电方式，避免两路电源互相反灌。在 Keil 的 Options for Target → Debug 中选实际使用的调试器，接口选 SW。

编译、下载、进入调试，运行到 `HAL_Delay(100);` 这一行。可先在该行打断点，在 Watch 里加入 `adc_raw` 和 `adc_volts`，转动电位器后继续运行到下一个断点。

| 万用表测 PA0 对地 | adc_raw 约值 | adc_volts 约值 |
| ---: | ---: | ---: |
| 0 V | 0 | 0.00 V |
| 0.825 V | 1024 | 0.83 V |
| 1.650 V | 2048 | 1.65 V |
| 2.475 V | 3071 | 2.47 V |
| 接近 3.300 V | 接近 4095 | 接近 3.30 V |

若原始码随着电压平稳变化，但换算电压有固定比例误差，先把代码里的 3.300f 改成实际测得的 VREF+。若一直为零，检查 PA0 上是否真的有电压、通道是否选对、程序是否进入 Error_Handler。若轮询超时，优先确认 ADC 触发源仍是软件启动。

## 5. 再接着学什么

1. 保持单通道轮询，把电位器换成已验证的[电压分压网络](../sensing/voltage.md)，先从小电压开始，乘以分压倍数。
2. 单独验证[电流放大器](../sensing/current.md)在零电流时的电压，记录零点。注意进阶例子中 PA0 改接电流，PA1 接电压，换线前先断电。
3. 最后学习[双通道、定时器和 DMA](stm32g474-adc.md)。从轮询改到 DMA 时移除上面的轮询和重复启动代码。带 100 ms 延时的程序只适合观察慢信号，不能用于开关电源的逐周期控制。

可查阅 [STM32CubeMX 用户手册 UM1718](https://www.st.com/resource/en/user_manual/um1718-stm32cubemx-for-stm32-configuration-and-initialization-c-code-generation-stmicroelectronics.pdf)、[STM32G474 数据手册](https://www.st.com/resource/en/datasheet/stm32g474re.pdf) 和 [STM32G4 HAL ADC 驱动源码](https://github.com/STMicroelectronics/stm32g4xx-hal-driver/blob/master/Src/stm32g4xx_hal_adc.c)。
