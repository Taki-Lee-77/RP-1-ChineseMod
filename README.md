# RP-1 ChineseMod (KSP RP-1 汉化补丁)

KSP Realistic Progression One (RP-1) 模组全套汉化补丁。

## 覆盖模组

| 模组 | 汉化内容 |
|------|----------|
| RP-1 | 科技树(332节点)、合同(295类型)、项目(42个)、里程碑(13个)、领导人(54位)、部门(8个)、UI文本、科学仪器(48个) |
| ROEngines | 发动机翻译(~788键值)、发射夹具(10个) |
| ROCapsules | 指令舱部件(~254个，含水星/双子星/阿波罗/猎户座/东方号等) |
| ROTanks | 模块化储箱(15个) |
| ROSolar | 太阳能板(4个) |
| ROHeatshields | 隔热盾(2个) |

## 安装方法

将整个 `000000_RP-1_ChineseMod` 文件夹放入 KSP 的 `GameData` 目录即可。

## 原理

基于 KSP Module Manager 补丁系统，通过以下方式实现汉化：
- **Localization 键值**：`Localization { zh-cn { #key = 中文翻译 } }`
- **MM @PART 补丁**：直接替换部件 title/description
- **MM @CONTRACT_TYPE 补丁**：替换合同文本
- **不修改任何原始文件**，安全可逆

## 协议

MIT License
