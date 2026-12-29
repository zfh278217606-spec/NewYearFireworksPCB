# 72×92独立主控：固件接口与供电边界审查（2026-12-30 01:15 北京时间）

## 本轮结论
main f35cee5 / HANDOFF追加3仍未变。保持72×92独立主控及另行彩打，继续实际审查。读取已保存官方原理图及 PCB 网表，184端点全等；独立板 SHA256 a463060dd48e847dc767b1d8e108f0702252f338eb7548b52893123a445945a6 未变。按合宙正式编号和板上实际网名完成32项排针映射核对及71项网络端点断言（全部成立；是静态连接证据，不是103项实物测试）。详细映射及断言见 `DOT_CORE_FIRMWARE_INTERFACE_AUDIT_20261230.json`。PCB未修改，DRC仍是上一轮官方0；无固件运行、无通电、无下单。**旧手册 pins.h 不能直接用：GPIO10实际是灯带总使能，不是按键；GPIO9/12无外接功能。另有J5断开的电源时序门槛，需要确定硬件/调试使用模式后才可放行。**

## 1. 固件与连接器唯一候选接口
合宙原厂[CORE ESP32-C3管脚定义](https://docs.openluat.com/esp32/esp32c3/board/)按32个引脚逐项对照（J1为1–16，J2为17–32）。实际 GPIO 映射：

| 功能 | GPIO/器件端 | 物理针位 / 说明 |
|---|---|---|
| LDR光敏ADC | GPIO0 | 核心2、J1.2，LDR至3V3及R1 10k下拉，C1滤波 |
| PIR | GPIO1 | 核心3、J1.3，R15下拉；模块由5V供电，输出高电平须确认在3.3V域容许范围 |
| I2C SCL | GPIO2 | 核心19、J2.3，R3 4.7k并R5 10k上拉 |
| 电机 PWM | GPIO3 | 核心20、J2.4，R11 10k下拉，接TC4427A非反相通道 |
| 外扩LED数据 | GPIO4 | 核心28、J2.12，经AHCT125 |
| I2C SDA | GPIO5 | 核心27、J2.11，R4 4.7k上拉 |
| DFPlayer TX（MCU发） | GPIO6 | 核心22、J2.6，R2 1k到模块RX |
| DFPlayer RX（MCU收） | GPIO7 | 核心23、J2.7，由模块TX直连，实际模块电平待核 |
| 灯柱LED数据 | GPIO8 | 核心29、J2.13，R6 10k上拉，AHCT125后端下拉 |
| LED_EN 高有效 | GPIO10 | 核心21、J2.5，Q1驱动 OE_N，**不是 KEY1** |
| KEY1/KEY2 | PCF8574 P0/P1 | U2.4/U2.5，J9/J10按键接地，低有效 |
| TOUCH | PCF8574 P2 | U2.6，J8.2，模块3V3供电；实际TTP223极性/跳线/瞬时或锁存模式未核 |

GPIO9(BOOT)在J2.14、GPIO12在J1.4、GPIO11/13/18/19、20/21均没有主控PCB外部网络；简约核板USB保留烧录。实际板无手册J_DBG，若选经典款/其它核板须重新核对接口及驱动方式，不能假设插上即同版。烧录前核实实物型号与插装方向，不使用烧熔丝方式解锁GPIO11。官方核心板资料也说明12/13依赖DIO与芯片版本。旧手册的GPIO0–8九个直接功能与实际一致；KEY1/GPIO10、KEY2/GPIO9、TOUCH/GPIO12三个映射作废（本报告基于真实网表，不擅改main或宣称用户已批准固件定版）。

## 2. I2C 扩展和启动逻辑
- U2标称 PCF8574P（非A型），A0/1/2均接地，7位地址0x20；AHT20芯片0x38，二者不冲突。原厂 [PCF8574/74A](https://www.nxp.com/docs/en/data-sheet/PCF8574_PCF8574A.pdf) 和 [AHT20](https://www.aosong.com/userfiles/files/media/Data%20Sheet%20AHT20.pdf)；I2C先用100kHz，不能按仅AHT20能力设400k。U2 INT未接，应轮询。P0–P7保持写1释放为输入（必要初始化0xFF），读取P0/P1低有效；P2的触摸极性必须来自实物，不能沿用旧GPIO9低有效假设。[Tontek](https://www.tontek.com.tw/product/category?lang=en&lv1=4&lv2=8)显示TTP223部分版本的输出极性/模式可选。若实际采购A型扩展器，地址将不同；先测I2C扫描，禁止未经核对替换。PCF8574P DIP旧料供应可能受限，若需替代，找当前供应的同脚位非A型（如TI PCF8574N，[元件页](https://www.ti.com/product/PCF8574/part-details/PCF8574N)），再核实封装上板，未采购。
- R3∥R5≈3197Ω、SDA R4=4700Ω；仅板端，理想SCL拉低电流≈1.032mA，SDA≈0.702mA，AHT20模块可能另带上拉。须实查上拉总阻值、上升沿和低电平；不据此保证100k可靠。GPIO2/8/9绑定位与[Espressif原厂指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/schematic-checklist.html)核对，GPIO2/8实际均有上拉，GPIO9未接主控外设；I2C器件若在复位时异常拉低SCL仍需实测启动，非硬件绝对证明。
- U3 SN74AHCT125N，实际OE_N由R7 10k拉5V，Q1 C接OE_N、B经R8 4.7k从LED_EN、R9 10k下拉、E接地。GPIO10低/高阻时理想禁用输出，GPIO10高则反相下拉OE_N启用；两个不用通道输入GND、OE接5V禁用，符合[TI原厂逻辑](https://www.ti.com/product/SN74AHCT125)。R16/17下拉实际位于后端DIN，不是GPIO8。程序应先令LED_EN低，电机PWM低，灯柱/外扩数据初始化为空/低；确认5V、电源保护、结构与转动条件才启用LED。**BC546BTF精确料号在onsemi 2026年[BC550/D p4](https://www.onsemi.com/pdf/datasheet/bc550-d.pdf)列为停产**，原来的C/B/E脚位1/2/3与网表一致，但采购锁定及替代待核；可优先验证同BC547BBU活跃料号及实际外形/针序，不更改PCB或采购。此处仅元件选型建议，不证明可下单现货。
- 电机U4实际2=INA、4=INB/GND，7=OUTA、6=VDD/5V；非反相TC4427A，R10串100Ω、R12栅极10k下拉，Q2 G/D/S与IRLZ44N符号一致；D2阴极5V、阳极MOTOR_SW（续流方向静态正确）。厂商 [Microchip数据表](https://www.microchip.com/content/dam/mchp/documents/APID/ProductDocuments/DataSheets/TC4426A-TC4427A-TC4428A-1.5A-Dual-High-Speed-Power-MOSFET-Drivers-20001423.pdf) 的最低工作VDD 4.5V、推荐输入0..VDD，3.3V逻辑1高于其2.4V阈值，但5V跌落不能假定仍驱动可靠。D1阴极VIN_F/阳极GND方向正确；1.5KE6.8A脉冲 TVS（以[Littelfuse同规格](https://www.littelfuse.com/assetdocs/tvs-diodes-1?assetguid=9d02c7d2-86a5-4bff-9251-966d6af02bf7)为参考，实际品牌待核）6.45V以上击穿起点、额定脉冲钳位10.5V，不是5V稳压/限流/长期过压保护。外置J4限流器需明确数据表、截止或恢复策略、是否有反向阻断。
- U1 DFPlayer符号管脚与网名实际对应，RX串1k，SPK1/2接浮地扬声器对（无GND）；[DFRobot](https://wiki.dfrobot.com/dfr0299/)有同样RX串1k建议。实际模块克隆/排距及TX电平未量，不宣称安全。**不得把SPK任一端接地**。

## 3. P0：J5是一个电源连接件，不是完整隔离或供电选择电路
从官方网表：J3→F1→VIN_F→J4限流器输入，J4输出→5V；J5把5V和5V_CORE连接，合宙核心板两个5V针均与USB VBUS相连。主控没有实际5V电源有效的GPIO检测（现有9个GPIO全占已列功能，未接其它GPIO）。以下是电源路径分析，不是实测：

| 工况 | 风险/放行 |
|---|---|
| USB拔除、外部5V已限流、J5闭合 | 单电源候选；先确认J4模块/稳定5V，再依次空载、核心、外设、马达，无实体验证 |
| USB插入且J5闭合 | USB VBUS连接整板5V，若外5V也接，可能两电源冲突回灌；即使外源关，也可能USB给整板负载供电，**禁止直接使用此模式** |
| 核心USB单独供电、J5断开、外部5V断 | 3V3仍可供PCF/触摸等，且GPIO3可能驱动未上电TC4427A。原厂输入绝对限值VDD+0.3（VDD=0时0.3V），3.3V高将超限；串100Ω在栅极输出侧，不隔离输入。未知固件/重启/掉电时不能仅靠软件保证。在核板完全拔离底座情况下独立烧录为稳妥流程 |
| 外部5V通电、USB不供电、J5断开 | 核板无5V_CORE，PIR/DFPlayer TX仍可通过信号向核心GPIO施压，可能反向供电。避免这种组合 |
| USB与外部5V均有、J5断开 | 电源路径名义隔开但信号通过不同电源域相连；上电先后、断电跌落及共地条件未验。调试前必须验证/加合适防反灌或断电高阻接口、硬件电源有效联锁，未放行 |

最简安全调试策略候选：**把核心板拔离控制底座、单独USB烧录 → 完全断电拔USB → 插入底座、仅用经J4限流的外部5V和J5闭合运行。** 如比赛确实需要装机在线调试，再评估带反灌保护的单电源选择/独立信号隔离或断电容忍缓冲，以及电源良好联锁；不在原板上随意补线，不以固件低电平代替保护。这种工况约束应进入手册。

## 4. 给固件同伴的实际验收步骤（未运行）
1. 主控板单独供电并限制电流前，真实J4限流器规格、J5状态、两电源条件、模块3V3外设负载与C3核心板LDO余量必须明确。核心独立USB烧录不装底座且不连接外电。
2. 单源限流上电先保持LED_EN和PWM关闭；I2C扫描应见0x20/0x38，PCF读入三键、AHT20单次读取，验证三键各自变化、按住复位时不进入BOOT（GPIO9已无键）。TTP223检测实际极性/模式，不能软件盲猜。
3. 再分别以实际灯珠数量与合适限流测试LED数据、OE默认关闭与关机高阻，实际电压纹波、DFPlayer音频及PIR输出电平。没有J4保护和5V良好条件不启马达。
4. 仅在实际电源/马达规格确定后，低占空/空载、小负荷、正常旋转分阶段记录；短时受阻保护须按器件安全规格操作，不做持续堵转。检查上电/欠压/复位状态安全，主控不复位、供电不崩。本轮未进行任何上述物理测试。

下一步：补齐实物料号（BC546替代、PCF非A型DIP、限流模块/N20、PIR/TTP/AHT接插件）和调试电源模式；没有实物仍可做机械托架尺寸关系与电源方案比较。用户此前选择的独立72×92主控与另行彩印不变。未生成Gerber，不领券/用券，不下单。
