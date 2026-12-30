# 原理图两版（Gemini第六轮，2026-12-29）

> **历史设计稿（非当前生产规范）**：2026-12-29 最终决定改为 72×92 主控单独打、无源装饰件单独彩打。下文引脚、物料、成本、板框、拼板、工艺/活动或装饰铜线说法属于当时方案；与同版实板网表/固件接口、已确认分板决策冲突处均不沿用。请以 [当前设计状态](DESIGN_STATUS.md) 与其固定技术证据为准。


## 唯一引脚定版
GPIO0 LDR_ADC光敏(ADC1)；GPIO1 PIR_OUT；GPIO2 I2C_SCL(绑定位,10k上拉)；
GPIO3 MOTOR_PWM(100欧栅阻+10k下拉)；GPIO4 EXT_LED_DIN(330欧)；
GPIO5 I2C_SDA(10k上拉)；GPIO6 MP3_TX(1k至DFPlayer RX)；GPIO7 MP3_RX(DFPlayer TX)；
GPIO8 LED_PILLAR_DIN(绑定位,10k上拉+330欧)；GPIO9 KEY2_MODE(绑定位/BOOT,10k上拉+100nF消抖)；
GPIO10 KEY1_PLAY(10k上拉+100nF)；GPIO11 NC禁用(VDD_SPI)；GPIO12 TOUCH_FU(TTP223)；
GPIO18/19 NC原生USB；GPIO20/21 UART0调试。
固件pins.h: LDR0 PIR1 SCL2 MOTOR3 EXT4 SDA5 MP3_TX6 MP3_RX7 LED_PILLAR8 KEY2 9 KEY1 10 TOUCH12

## 240练手版器件
U1合宙ESP32-C3核心板双排1x16排母距17.78mm(画前卡尺实测防15.24版)；
U2 DFPlayer Mini双排1x8距15.24mm TF朝边；U3 HC-SR501 1x3；U4 AHT20 1x4(核对批次线序)；
U5 TTP223 1x3；J_USB Type-C模块(带5.1k CC)；J_SPK/J_MOT XH2.54-2P；
J_PILLAR 1x3居中；J_FRONT 1x5(KEY1/KEY2/TOUCH_PAD/GND/GND)；J_EXT XH2.54-3P；
J_DBG 1x4；F1 PPTC 2A；D1 TVS 1.5KE6.8A；D2续流1N5819(紧贴J_MOT,阴极5V_SYS)；
Q1 IRLZ44N TO-220；LDR GL5528；SW1/SW2 12x12大按键(触摸副板)；
TP_FU福字铜皮14x14菱形覆油背面挖空；LED1~4 WS2812B单颗板(灯柱背靠背+十字黑隔板)；
筒身每面装饰焊盘1x2+0.4mm外框铜线环(掰板后无电,规避工艺品判定)。
阻容: 10k x7,1k,100欧,330欧x2; 1000uF/16V,470uF,100uFx3,100nFx9。

## 电源树与网表要点
J_USB VBUS->F1->5V_SYS(TVS/1000uF/100nF)，供U1.5V/U2/U3/J_MOT/J_PILLAR/J_EXT；
3V3由核心板稳压供U4/U5/LDR/上拉。本地滤波: DFPlayer 100uF+100nF,电机100uF+100nF,
PIR 100uF+100nF,灯柱470uF+100nF。5V主干>=2.5mm,DFPlayer/电机从C1星型拉线。
喇叭SPK_P/SPK_N差分禁接地。灯柱DATA串联LED1->LED4。

## 600正式版差异
机械/榫槽/接插件坐标与240版100%兼容。6层: L1彩印+沉金描边(印章/回纹/羊角开窗露金),
L2 GND平面(天线/福字挖空),L3信号,L4 5V平面(隔离槽切音频/电机岛单点连),L5 GND2,L6模块面。
彩印距铣槽外扩0.3mm。筒内可贴硫酸纸漫反射(台灯模式)/拆纸锐影投影。
可选升级: 1W LED光源亮度5倍,PAM8403功放+3W喇叭,TP4056电池空位预留默认不焊。

## BOM单台约46.6元
C3核心板9.9,DFPlayer+TF5.5,喇叭3.0,N20+硅胶轮5.0,6805轴承3.0(可选),PIR3.5,
AHT20 3.5,TTP223 0.8,Type-C模块1.0,WS2812单颗板x4 1.4,MOS/二极管/TVS/PPTC套3.5,
阻容包3.0,接插件按键套3.5。

## dot审查清单
绑定位GPIO2/8/9上拉无下拉,GPIO11/18/19悬空,GPIO3下拉;5V主干>=2.5mm换层>=6过孔;
实测排距,底层模块防镜像,TF朝边;天线/福字禁铺铜,J_PILLAR对准底环中心孔;
外框400x100,铣槽2.0+邮票孔,榫槽1.75/长6.15/清角,镂空槽>=1.8筋>=1.5;
DRC 0 Error 0飞线,3D无干涉后导出Gerber传仓。
