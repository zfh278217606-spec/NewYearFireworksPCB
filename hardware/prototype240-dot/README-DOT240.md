# 240 元试制版：Dot 实物制板前审查（2026-12-29）

## 1. 工程状态
- 真实嘉立创 EDA Pro 桌面端 4.1.140.8cc86230；依据仓库 b0207ff 建独立工程，未改 main。实际板为 `PCB1`，原理图 `Fireworks240` 3 页；项目创建时还自动生成空白 PCB1_1 / Schematic1，**不是第二张可打样板**，不要导出它。
- 54 个元器件，201 个原理图/PCB 引脚与明确预期网络逐项比较，差异 0；其中 27 个有意 NC 已标识。实际 PCB 432 段信号/电源走线，18 个过孔；6 个 3.2mm NPTH 装配孔，双面接地覆铜、天线/触摸区禁布线/覆铜，27 颗外贴LED、8组灯带及2个扩展口。
- 本地 Freerouting 2.1.0 读嘉立创真实两层 DSN，输出 SES，重新导入原生编辑器；布局、走线、铺铜、丝印之后的严格 DRC= **PASS / true，原始明细 []**。未降低规则；一般走线 0.20mm 最小 / 0.30mm 默认、间距至少 0.20mm；主电源默认 2mm，GND 默认 1mm。
- 原理图 ERC 无 fatal/error；仍有 1 组 ATTRMATCHCODE warning（部分电阻、电容和库中连接器属性匹配，28 条位号；不假称严格 ERC 零警告）。已核实网表，不用 ERC 警告替代物理验证。`verification.json` 保存原始 ERC、最终 PCB hash、DRC、层记录及测试结果。
- `NewYear240_native_eprj3.zip` 为真正可编辑原生项目目录，`NewYear240.epro2` / `.epro` 为原生导出；解压到独立目录使用 4.1.140+ 打开 .eprj3（不要覆盖其他项目）。`NewYear240_PCB.pdf` 为实际原生导出，包含装配/BOM/顶底层等；`NewYear240_actual_top.png` 来自原生 PDF 第5页，不是 AI 效果图。

## 2. 制造与装配验收（现阶段不下单）
- Gerber board outline 中心线严格 400.000 × 100.000 mm，只有 GTL/GBL 两个铜层；含顶底丝印/阻焊、GKO、PTH 和 NPTH 钻孔。6 个安装孔实际坐标为 (6,6),(160,6),(394,6),(6,94),(200,94),(394,94) mm；检查 ZIP CRC 通过。
- `NewYear240_Gerber_REVIEW.zip` 是原厂完整导出，其中 PTH 全量文件已经包含 18 个过孔，另有单独 via 文件供预览。`NewYear240_Jiepei_CAM_REVIEW.zip` 只保留 7 个必要 Gerber 图层及不重复的全量 PTH、NPTH 共 9 文件，防止重复钻孔解释；仍须捷配在线预览确认和实际工程参数审核，未上传、未下单。黑色油墨、OSP、2层、1.6mm、5片是计划参数，不是自动确认的订单。仓库报价226元/240元券只是计划，实际券适用项和运费未核。
- 合宙官方尺寸图：双排 16×2.54mm，排中心间距 17.78mm（本板由真实 PCB 焊盘坐标确认）。针1在天线端，板正面视图 J1 为右排（合宙1–16），J2为左排（合宙17–32），模块从背面插装；用实体模块/1:1印图核对排母、USB插拔间隙和方向。DFPlayer 库候选 20.3×20.3mm / 排距约18.04mm，正式商家模块与针脚需核实，未做实际卡尺测试。HC-SR501、AHT20、TTP223 通过带标号的独立接线座转接，不假定市场不同模块的固定针序；用线束按功能而非仅按颜色接线。SMD 手焊不需要，贴灯带所需导线焊接仍需要。
- 视觉贴合设计：G1 为两条2灯小段串联（避开前面通孔）、其他7组各3或4灯，合计27颗；按 60灯/米、10mm贴合宽度计算，实际走线/过孔/焊盘布局后选出的9个直条贴合区与焊盘/过孔/正面器件保守间隔至少1.18mm。详见 `strip-lanes.json`。所有LED贴条是外部模块，不在PCB SMT BOM内。正面纯白丝印的福字下方预留无铜区，TTP223 感应面向上贴装，实际灵敏度必须上电试验。

## 3. 关键修正（旧引脚表不能直接用于固件）
- 基于 Espressif 官方启动要求，GPIO9 完全不用作触摸；GPIO11/12/13、GPIO18/19、UART0 GPIO20/21均不接外围。GPIO2/8 上拉，作为经过 AHCT 缓冲的信号输出；GPIO3 控制 NPN 开漏式 OE_N，使缓冲上电默认关闭。PCF8574P 以3.3V供电，P0/P1/P2 接两键及TTP223，避免启动绑定位；P3灌电流驱动外接指示灯。新版明确引脚见 `firmware-pinmap.md`。
- 输入为受保护的5V电源；J3输入、F1 JK16-200T、J4外接具有受控上升时间与1.8–2A限流的5V电源保护模块，再送1000uF与负载。PPTC只用于过流保护而非恒流；**必须选定实际软启动/限流模块，不能直接以普通无保护USB-C模块热插拔带1000uF的电路**。USB-C供电模块需要正确CC电阻及5V输出。J5为主板到核心板5V的可断开电源跳线；USB调试时断开J5，避免回灌，禁止双电源并联。
- 27颗以60mA/颗保守算全白1.62A；固件限制总灯带≤1.1A、高峰其余≤0.67A，总≤1.77A；外接灯带预算与板上灯带合计，不能给每个输出独立1.1A。真实铜线1oz估算主电源1.699–1.999mm，最远J22路径约0.108Ω，极端假设1.77A全流经该路径约0.192V压降（不含接口/保险丝/外部保护模块/地回路），实际分支电流小于此。必须测量满载最远端实际电压、电流及温升。详见 `power-audit.txt`。建议外接三路LED数据输入加100k下拉（防缓冲高阻时随机闪烁）；未直接增加板级焊盘，使用线束安装。
- 这是 DRC 通过的 **试制候选**，不是实际硬件验证。先令 miku 核对实际所买模块针序与尺寸、软启动/限流方案以及固件GPIO分配，再做捷配预览/下单。没有实物且未验证上述条件，不保证通电或比赛入选。

## 4. CouponGuard 真实工程回归
- main `5120d0e71ed245bd163329c44c5c65814154d4a9` Windows Python 3.13，`PYTHONUTF8=1 python -m unittest discover -s tests -q` 217 tests OK；默认GBK重现14失败，输出emoji编码异常。建议CLI在非交互输出统一UTF-8并同步 Windows CI。
- 对当前实际 PCB1.epcb2 运行 `--mode pcb_only --checks erc,power,dfm,trace --official-drc-json official-drc-raw.json --solder-mask black --surface-finish OSP --layers 2 --board-thickness 1.6 --bill --json`，官方DRC绿、板框400×100、54元件识别成功。但 `ORDER-LAYERS-CONFLICT` 误判至少33铜层：实际LAYER的15..46均 `use:false`，1/2 `use:true`；实际路由仅1/2、DSN仅2层、Gerber仅GTL/GBL。解析器还漏了实际网络/走线/焊盘，导致7项以上灰灯；不能把静态工具绿灯或假红当硬件结论。BRD-SIZE-100 属嘉立创默认100×100券，不适用捷配的大板券。

参考：合宙核心板资料 https://docs.openluat.com/esp32/esp32c3/board/ 及 https://docs.openluat.com/esp32/esp32c3/hardware/ ；Espressif 启动绑定位 https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/schematic-checklist.html ；TI AHCT125 https://www.ti.com/lit/ds/symlink/sn74ahct125.pdf ；TI PCF8574 https://www.ti.com/product/PCF8574 ；DFRobot DFPlayer https://wiki.dfrobot.com/dfr0299/ 。

全程使用本机嘉立创普通 CLI 与本地开源 Freerouting，无付费模型/API、无嘉立创 AI/在线布线、无优惠券消费、无订单。
