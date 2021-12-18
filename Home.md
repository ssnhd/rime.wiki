* 帮助文档：https://rime.im/docs/
* 皮肤效果：https://github.com/qingmail/rime-pifu
* 快捷键：https://github.com/rime/rime-prelude/blob/master/key_bindings.yaml
* opencc Emoji：https://github.com/rime/rime-emoji
* 皮肤模拟器：https://zhuanlan.zhihu.com/p/260264590
* 西米在线配色：https://gjrobert.github.io/Rime-See-Me-squirrel/

## 更新日志

#### 2021-12
* 【增加】Emoji：对 ✓ ✅；正确 ✔️ ☑️
* 【调整】朙月拼音简化字 `initial_quality: 0` 英文候选词默认为 `0` 首位
* 【删减】汉字 `luna_pinyin.dict.yaml` 精简至 8008 个
* 【增加】加入常用词 `luna_pinyin.changyongci.dict.yaml` 和聊天词库 `luna_pinyin.chat.dict.yaml`，原综合词库合并到常用词库里。


#### 2021-09
* 【增加】`default.custom.yaml` 里增加第二三候选快捷键（默认关闭）

#### 2021-08
- 【增加】搜狗词库 `luna_pinyin.sogou.dict.yaml` 里增加 `搜狗 sogou` 编码

#### 2021-07
- 【增加】[综合词库](https://github.com/qingmail/rime/blob/master/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/luna_pinyin.zonghe.dict.yaml)增加三角叠字、左右叠字、四方叠字。例如：输入 `tututu` 输出 `垚`。

#### 2021-06
- 【增加】`Tab` 键：默认设为拼音分词功能
- 【修复】Emoji：日本旗帜因编码重复导致“🇯🇵”不显示问题

#### 2021-05
- 【修复】朙月拼音和朙月拼音简化字：开启模糊音无法使用超级简拼
- 【增加】macOS 11.3 Emoji
- 【增加】搜狗词库：增加至约 172 万

#### 2021-04

- 【增加】小鹤双拼和自然码双拼（[双拼练习](https://api.ihint.me/shuang/) 和 [自然码词库](https://github.com/SleepyBag/rime-zrm)）
- 【增加】Emoji：更新中文编码和增加繁体编码
- 【修改】动态时间日期星期：编码 `sj → time`、`rq → date`、`xq → week`
- 【修改】搜狗词库：编码更改为 `汉字 + 拼音`和繁体
- 【增加】朙月拼音（繁体）输入方案
- 【增加】大写数字输入方案
- 【增加】Windows 10 皮肤
- 【增加】英文词典：常用词
- 【删除】自定义短语和英文词典：重复词条
- 【修复】候选词：无法更改个数 [#22](https://github.com/qingmail/rime/issues/22)
- 【增加】回车清码功能

#### 2021-03

- 【删除】搜狗词库：12 个分类合并为一个 `luna_pinyin.sogou.dict.yaml`，并删除重复词条
- 【更改】~~`luna_pinyin.cn_en.dict.yaml`~~ 更改为 `luna_pinyin.zonghe.dict.yaml`

#### 2021-02

- 【删除】动态日期：美式格式 ~~`"%m-%d-%Y"`~~
- 【删除】动态时间：含日期格式 ~~`"%Y%m%d%H%M%S"`~~