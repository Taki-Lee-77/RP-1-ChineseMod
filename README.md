# RP-1 ChineseMod (KSP RP-1 汉化补丁)

KSP Realistic Progression One (RP-1) 模组全套汉化补丁。

## 覆盖模组

| 模组 | 汉化内容 |
|------|----------|
| RP-1 | 科技树(332节点)、合同(295类型)、项目(42个)、里程碑(13个)、领导人(54位)、部门(8个)、UI文本、程序化航电配置说明与技术等级、科学仪器(48个) |
| RealismOverhaul | 当前 RO 18.0.0 的发动机、AJE、制造商及基础部件文本 |
| RealFuels | 发动机配置表、悬停提示及燃料箱类型中官方遗漏的文本 |
| Contract Configurator | 合同冲突、未知参数及速度条件提示 |
| MechJeb | 上升制导、着陆、进近与姿态控制中的遗漏文本 |
| VAB Organizer | 基础分类及 RP-1 扩展的全部 195 个分类键 |
| Procedural Fairings / RealChute | 关键整流罩转接器与降落伞部件说明 |
| B9 Procedural Wings | RO/RP-1 最终加载的全部 9 个程序化机翼与控制面 |
| InternalRCS | RO/RP-1 最终加载的全部 25 个内置姿态控制喷口 |
| SXT | 当前 RO/RP-1 配置中仍为英文的 57 个部件名称或说明 |
| Ven Stock Revamp | 当前 RO/RP-1 配置中的 39 个结构、电气、乘员与姿态控制部件 |
| ReStock+ | 当前 RO/RP-1 配置中的 33 个姿态控制与反作用轮部件 |
| Station Parts Expansion Redux | 当前 RO/RP-1 配置中的全部 108 个英文部件名，并补全关键乘员资源说明 |
| Squad / Stock | 关键乘员舱、卫星平台、RCS、供电、采集与热控部件共 60 个 |
| ROEngines / ROEnginesExtended | 发动机本地化、未键化部件及发射夹具 |
| ROCapsules | 指令舱部件、服务舱、发射塔及常用操作文本 |
| ROTanks | 基础部件及 RP-1 最终生成的储箱结构变体 |
| ROSolar | 太阳能板(4个) |
| ROHeatshields | 隔热盾(2个) |
| Modular Launch Pads | 当前安装版本的全部 233 个发射设施部件 |
| Procedural Parts | RO/RP-1 环境中最终加载的全部 10 个程序化部件 |

## 安装方法

将整个 `000000_RP-1_ChineseMod` 文件夹放入 KSP 的 `GameData` 目录即可。

## 原理

基于 KSP Module Manager 补丁系统，通过以下方式实现汉化：
- **Localization 键值**：`Localization { zh-cn { #key = 中文翻译 } }`
- **MM @PART 补丁**：直接替换部件 title/description
- **MM FINAL 补丁**：覆盖 RO/RP-1 在后续阶段生成或重写的部件及操作文本
- **MM @CONTRACT_TYPE 补丁**：替换合同文本
- **不修改任何原始文件**，安全可逆

## 协议

MIT License
