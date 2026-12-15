<p align="center">
  <img src="assets/icon.png" width="96" alt="MixType">
</p>
<h1 align="center">MixType</h1>
<p align="center"><b>拼音和英文，接着打。</b><br>一款在 Mac 上学习你用词习惯的输入法。</p>
<p align="center">
  <a href="https://github.com/LinShanify/MixType/releases/download/v0.9.1/MixType-0.9.1.pkg"><b>下载 Mac 版 0.9.1</b></a> ·
  <a href="#安装和更新">安装和更新</a> ·
  <a href="PRIVACY.md">隐私说明</a> ·
  <a href="#english">English</a>
</p>
<p align="center">macOS 13 及以上 · Apple 芯片和 Intel · 免费</p>

## 一句话，三种打法

想打 **帮我 check 一下 deadline**，直接连着打，也可以停下来选几个词，再接着打英文。全程不用切换输入法。

<p align="center">
  <img src="assets/mac-typing.png" width="820" alt="中英混打页，整句输入拼音和英文，结果为帮我 check 一下 deadline">
</p>

每行最后再按一次空格。中间的空格表示你按下空格键确认前面那一段。

| 打法 | 按键 |
| --- | --- |
| 整句 | `bangwocheckyixiadeadline` |
| 分段 | `bangwo checkyixia deadline` |
| 逐词 | `bangwo check yixia deadline` |

习惯写「帮我check一下deadline」？在「排版与候选框」里关掉「中英文之间加空格」。三种打法都能用。

英文照常按空格。偶尔漏了空格，`sheheard` 也能打出 `she heard`。想保留名字里的大小写，直接打 `woyongMixType`，就会得到「我用 MixType」。遇到英文纠错改错了，马上按一下删除键，可以退回原来的拼法。

## 你打 shijian，想要「时间」还是「事件」？

打开「文字学习」，在「报警」后选两次「事件」。你会看到「报警事件」排到了前面，「会议时间」仍然保留。MixType 会看前面选了什么词，再决定同音词的顺序。

<p align="center">
  <img src="assets/mac-learning.png" width="820" alt="选词演示完成后，会议接时间，报警接事件。下方可调整学习速度和查看学习记录">
</p>

演示不会写入词库。日常输入和「中英混打」里的试打会参与学习。在「文字学习」里可以调整学习速度，查看和撤销已经记住的改选、拼写和断句。

## 这台 Mac 学到了什么？

「学习报告」可以看近 7 天或近 30 天的中文、英文、混打比例，以及常见的拼音手误。下图是演示数据。

<p align="center">
  <img src="assets/mac-report.png" width="820" alt="学习报告示例，展示每日输入次数、语言比例和拼音手误">
</p>

- 按空格或选词确认一段，记一次。同一段里有中文也有英文，才算混打。代码场景和识别为地址的输入不计入。
- 每日统计只在本机保留，最多 30 天，不通过 iCloud 同步。升级前的输入次数不会补算。
- 当前词库、常用搭配和改选记录按已有记录展示，不受日期筛选影响。具体词语默认隐藏，想看时再展开。

## 选词和改字

| 按键 | 作用 |
| --- | --- |
| 空格 | 确认输入，回到前面改词时可以确认整句 |
| ⌥ ← 或 ⌥ → | 切到前一个或后一个词，改选时保留后面的内容 |
| 1 到 9 | 按编号选候选词。输入 `A100`、`PCIe5` 等型号时，数字可以直接跟在字母后面 |
| ← 或 → | 移动高亮位置 |
| ↓ | 展开候选表，再用方向键选择 |
| Esc | 先收起展开的候选表，或取消还没确认的输入 |
| 回车 | 整句连打时保留末段字母。移动高亮后按回车可选择高亮词。单个英文拼错时可能自动纠正 |

终端、VS Code、Xcode 等应用默认用英文。单按 Shift 可以切到中英混打。要改应用列表或切换方式，打开「App 输入偏好」。

## 安装和更新

1. 下载 [MixType-0.9.1.pkg](https://github.com/LinShanify/MixType/releases/download/v0.9.1/MixType-0.9.1.pkg)，双击安装到当前用户。安装包和程序均经过 Apple 公证。
2. 在菜单栏的输入法菜单中选择 MixType。若列表中没有，在「系统设置 → 键盘 → 输入法」中添加。
3. 从「MIX」菜单打开设置，进入「中英混打」，照着例句试一遍。

已经安装的用户可以在「MIX」菜单里点「检查更新…」。默认每天检查一次更新。开启后台下载后，MixType 会等这句打完、空闲一分钟再安装。可以在「关于 MixType」里修改更新选项。

## 词库和同步

打字、选词和学习在本机完成。Mac 默认开启「用 iCloud 同步」，登录同一个 Apple 账户并启用 iCloud 云盘后，可以在自己的设备间共享词库和学习习惯。可在「iCloud 同步」里关闭。详见[隐私说明](PRIVACY.md)。

在「文字学习 → 我的词库」里可以加词、导入或导出。词库存放在 `~/Library/Application Support/MixType/`。导入时每行一个词，用 Tab 分隔。加 `!` 表示优先显示。

```text
米哈游	mihayou	50	!
Kubernetes	kubernetes
```

## iPhone 和 iPad

移动版仍在测试。与 Mac 共用输入引擎，另外会根据手指常落的位置微调按键判定范围。字母的位置不动。

<p align="center">
  <img src="assets/touch-zones.gif" width="380" alt="iPhone 键盘按键判定范围随触点变化">
</p>

## 开源组件

输入引擎使用 [librime](https://github.com/rime/librime) 和 librime-lua，更新使用 [Sparkle](https://sparkle-project.org)。词库和拼音数据来自万象拼音、AOSP PinyinIME、SCOWL、pinyin-data 和 phrase-pinyin-data。许可证随安装包附在 `MixType.app/Contents/Resources/SharedSupport/LICENSES/`。

## English

MixType is a free macOS input method for typing Chinese pinyin and English in the same sentence. Type `bangwocheckyixia` and press Space to get “帮我 check 一下”. Use Option and the left or right arrow to revisit an earlier word without losing the rest of the sentence.

MixType learns from your choices on your Mac. The activity report shows 7 or 30 days of typing patterns. Daily counts stay on this device. You can turn off iCloud sync and automatic updates independently.

[Download MixType for Mac](https://github.com/LinShanify/MixType/releases/latest) · macOS 13 or later · Apple silicon and Intel · [Privacy](PRIVACY.md)
