* 皮肤：https://github.com/xhql/rime-skin
* 佛振帮助文档：https://rime.im/docs/
* 佛振快捷键：https://github.com/rime/rime-prelude/blob/master/key_bindings.yaml
* Emoji 原件：https://github.com/rime/rime-emoji
* 皮肤模拟器：https://zhuanlan.zhihu.com/p/260264590
* 西米在线配色：https://gjrobert.github.io/Rime-See-Me-squirrel/

## 更新日志

#### 配置文件升级最简单的方法是下载对应文件覆盖您的，重新部署即可。

#### 2022-1
* 【增加】聊天词，英文词
* 【删除】朙月拼音`【 】`删除候选项 ~「」、〔〕、[]~
* 【增加】皮肤
* 【增加】Emoji：`日 🌞 ☀️`、`圣诞 🎄`、`美利坚 🇺🇸`、`老美 🇺🇸`、`国旗 🇨🇳`
* 【修改】动态日期、时间、星期编码改为 `rq`、`sj`、`xq`

#### 2021-12
* 【调整】英文候选词位置 `initial_quality: -0.5`
* 【增加】Emoji：`对 ✓ ✅`，`正确 ✔️ ☑️`
* 【增加】聊天词库 `luna_pinyin.chat.dict.yaml`，日本AV女优词库 `luna_pinyin.av.dict.yaml`
* 【增加】皮肤默认为 `米兰/milan`
* 【增加】默认英文输入程序：腾讯柠檬、Xcode、App Cleaner & Uninstaller

#### 2021-09
* 【增加】增加第二三候选快捷键（默认关闭）

#### 2021-08
- 【增加】搜狗词库加入 `搜狗 sogou`

#### 2021-07
- 【增加】综合词库增加三角叠字、左右叠字、四方叠字。例如：输入 `tututu` 输出 `垚`

#### 2021-06
- 【增加】`Tab` 键：默认设为拼音分词功能
- 【修复】Emoji：日本 `🇯🇵` 不显示问题

#### 2021-05
- 【修复】无法使用超级简拼
- 【增加】macOS 11.3 Emoji
- 【增加】搜狗词库增加至约 172 万词条

#### 2021-04

- 【增加】小鹤双拼和自然码双拼（[双拼练习](https://api.ihint.me/shuang/) 和 [自然码词库](https://github.com/SleepyBag/rime-zrm)）
- 【增加】Emoji：更新中文编码和增加繁体编码
- 【修改】动态时间日期星期：编码 `sj → time`、`rq → date`、`xq → week`
- 【修改】搜狗词库：编码更改为 `汉字 + 拼音`和繁体
- 【增加】大写数字输入方案
- 【增加】皮肤
- 【删除】自定义短语和英文词典里的重复词条
- 【修复】候选词：无法更改个数
- 【增加】回车清码功能（默认关闭）

#### 2021-03

- 【删除】搜狗词库：12 个分类合并为一个 `luna_pinyin.sogou.dict.yaml`，并删除重复词条
- 【更改】~~`luna_pinyin.cn_en.dict.yaml`~~ 更改为 `luna_pinyin.zonghe.dict.yaml`

#### 2021-02

- 【删除】动态日期：美式格式 ~~`"%m-%d-%Y"`~~
- 【删除】动态时间：含日期格式 ~~`"%Y%m%d%H%M%S"`~~