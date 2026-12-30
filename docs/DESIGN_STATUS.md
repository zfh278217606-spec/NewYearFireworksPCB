# 当前设计状态及投产门槛（2026-12-30）

## 已确认决定
用户于 2026-12-29 21:21、21:46（北京时间）确认独立装饰彩打及“72×92 主控单独打”。该裁定优先于 main 老 HANDOFF 的400×100拼板安排（见迁移前固定 [来源 f35cee5](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/f35cee5ae7da707dcdcc49d5d64ed14cd92497e5/HANDOFF.md) 末段及 [真实拆分审查](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_240_SPLIT_CORE_REVIEW_20261229.md)）。中心固定灯柱+底座主控实现带电功能，筒身无源，不需要滑环；装饰件独立彩印及加工，旧一体版只保留历史，不再作为正式结构或下单依据。券用途/主控制造渠道需另确认，禁止以伪网络规避实际券规定。

## 同版证据与状态
- 72×92 主控是已存在的独立候选，原设计私有原件未发布 main；不因为本文件迁移而公开。此前桌面端同版复验：重建两处 GND 铺铜，保存，官方 PCB DRC 零项；闭合外轮廓及原理图/PCB 对冻结连接映射 50 元件/184 引脚零差异；原理图 ERC 仍有2组 ATTRMATCHCODE 警告。旧版早期启动失败的记录保留，读完整 [拆分审查](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_240_SPLIT_CORE_REVIEW_20261229.md) 的后续补记。历史零 DRC 不是本轮新验收、通电、制造或券资格。
- [座位/反插审核](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_CORE_MODULE_SEAT_REVIEW_20261230.md)、[安装固定](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_CORE_MOUNTING_REVIEW_20261230.md)、[托架/净空](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_CORE_TRAY_REVIEW_20261230.md)、[走线压降](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_CORE_TRACE_RESISTANCE_REVIEW_20261230.md)、[电源余量](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_CORE_POWER_MARGIN_REVIEW_20261230.md)、[固件接口](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_CORE_FIRMWARE_INTERFACE_REVIEW_20261230.md)、[光学几何](https://github.com/zfh278217606-spec/NewYearFireworksPCB/blob/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs/DOT_OPTICAL_GEOMETRY_REVIEW_20261230.md) 均为针对候选的可核验技术记录，配套 JSON/SVG 保留在固定 [证据树](https://github.com/zfh278217606-spec/NewYearFireworksPCB/tree/dcfb4a48787cae6b4287a064ddf6532821f37dee/docs)。设计尺寸、计算与静态结果不当作卡尺/实物测量。
- 历史 [400×100 原型及其 Gerber/官方网表/CAM](https://github.com/zfh278217606-spec/NewYearFireworksPCB/tree/e18e4fcbf5be8779cd326c8d0e92e6fa8194bb71/hardware/prototype240-dot) 是 CouponGuard 比对基准，完整保留，不能用于当前板制造。

## 设计文件的优先关系和变更
- 本页锁定分板决策；实板座位与实际网络/固件接口以同版官方导出及上述证据、最终维护者确认的接口表为准。[第六轮原理图](SCHEMATIC_240_600.md)、[第七轮手册](FULL_MANUAL_GEMINI7.md)、[早期设计](DESIGN_GEMINI.md)、[第二轮](DESIGN_ROUND2.md)、[历史需求](../hardware/设计需求.txt)、[早期 BOM](../BOM.md) 是保留的技术来源而非现版制造清单。其中 pinmap、DFPlayer 排距、供电预算、槽宽及拼板方案有历史差异，不自动合并或把任何一份当当前硬件唯一接口。保留实际网表与接口证据，固件按最终硬件实测和冻结 pinmap 编写。
- 机械设计选择：第七轮提出端面摩擦驱动（方形外沿四角卡死），榫槽宽1.80mm/长6.15mm/清角；槽及筋≥1.8mm、至少两处连筋是历史设计目标，需按实际彩印装饰材料实测。顶环镂空窗花、四侧+顶部投影是待核设计要求。装饰件无源；不保留旧稿用装饰铜线/GND“规避工艺品”作为当前要求。主控天线/福字感应禁铜、绑定位、电源星型分配、续流与缓冲仍需同版审查。
- 旧原理图/对话中 400×100 价格、券到期、层数以及 1.77A/5V2A 等预算是历史方案的估计或记录，不是当前价格/实测；第七轮不同限流值亦未据实确认。不要用未验证的电源/连接器规格直接采购。
- 旧触摸方案（ESP32-C3 GPIO 直连被动铜片）不成立，当前意向独立 TTP223 模块；具体引脚必须按当前接口审查确认，不能沿用早期 pinmap。

## 下一阶段真实门槛（未放行）
1. 真实模块/版本、排距、首尾、孔径、反插、USB/SD方向与线束空间；不凭设计文件尺寸判实物兼容。尤其 C3/DFPlayer、PIR、AHT20/TTP、N20 轮子/轴承。
2. 独立主控安装孔/托架、转动筒体、端面摩擦与间隙；1:1 纸卡用旧光学几何模板先测试，不带电验证装配和投影，装饰材质/厚度/耐温/加工公差未知。
3. 假负载和受保护电源逐级量压降、电流及温升，验证电机/灯/音频、USB 与外部电源隔离、天线与线束。禁止凭推估宣称稳定工作。
4. 修改后使用最终同版官方 EDA DRC/ERC、官方网表、真实 Gerber/CAM 与具体板厂/活动条款核验。真实物理验收未闭，当前没有制造文件放行、采购或用券授权。

只有新增实质设计/真实验收证据才提交 Git；过程任务、讨论与回执进入维护者授权的私有协作区。公开指针不暴露私有 Drive 链接。
