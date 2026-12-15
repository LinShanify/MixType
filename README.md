<p align="center">
  <img src="assets/icon.png" width="128" alt="MixType">
</p>

<h1 align="center">MixType</h1>

<p align="center">
  <b>越用越懂你</b><br>
  Mac 上连着打拼音和英文，不用切换输入法。打字和学习都在本机完成。
</p>

<p align="center">
  <a href="https://github.com/LinShanify/MixType/releases/latest"><img src="https://img.shields.io/github/v/release/LinShanify/MixType?label=%E6%9C%80%E6%96%B0%E7%89%88&color=26262a" alt="最新版"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-555" alt="macOS 13+">
  <img src="https://img.shields.io/badge/Apple%20%E8%8A%AF%E7%89%87%20%7C%20Intel-%E9%80%9A%E7%94%A8-555" alt="Apple 芯片和 Intel 通用">
  <img src="https://img.shields.io/badge/%E7%BD%91%E7%BB%9C-%E5%AE%8C%E5%85%A8%E7%A6%BB%E7%BA%BF-2ea44f" alt="完全离线">
</p>

<p align="center">
  <img src="assets/mac-candidates.png" width="560" alt="在文本编辑里打 zhege bug mingtian fix yixia：前面已经是「这个bug明天fix」，候选框里是一下">
</p>

<p align="center">
  <a href="https://github.com/LinShanify/MixType/releases/latest"><b>下载最新版</b></a> ·
  <a href="#安装">安装</a> ·
  <a href="#english">English</a>
</p>

打开「MIX」菜单，进入设置里的「中英混打」，可以直接试下面这些句子。

## 连着打，或者分几段打

**想打「帮我 check 一下 deadline」**，下面三种打法都可以。每行打完再按一次空格。

| 打法 | 按键 |
| --- | --- |
| 整句 | `bangwocheckyixiadeadline` |
| 分段 | `bangwo checkyixia deadline` |
| 逐词 | `bangwo check yixia deadline` |

偏好「帮我check一下deadline」？在「排版与候选框」里关掉「中英文之间加空格」，按键方式不变。

| 你打的 | 出来的 |
| --- | --- |
| `sheheard` | she heard |
| `wecan reviewthe draft` | we can review the draft |
| `woyongMixType` | 我用 MixType |
| `bangwochekcyixia` | 帮我 check 一下 |
| `recieve` | receive |

英文也可以照常按空格。碰到不熟悉的名字，自己断词更稳。纠错后马上按删除键，可以退回原来的拼法。终端、VS Code、Xcode 等应用默认用英文，单按 Shift 切到中英混打。

## 同样打 shijian，哪个词排第一？

在「文字学习」的演示里，在「报警」后选两次「事件」。再看两行结果，一行是「报警事件」，另一行仍是「会议时间」。演示只在当前页面生效。日常打字和「中英混打」页里的试打都会参与学习。

<p align="center">
  <img src="assets/mac-learning.png" width="620" alt="文字学习里的选词演示、学习速度和学习记录">
</p>

「文字学习」里可以选择谨慎、标准或积极，查看每种习惯要学几次。要查某个词什么时候记住的，或者撤销一次纠错，打开下方的学习记录。

## 这台 Mac 的学习报告

打开「学习报告」，选近 7 天或近 30 天，看看自己确认了多少次中文、英文和中英混打，哪些拼音容易打错。整句打完按一次空格，计一次确认。单词搭配、选词和纠错记录可以展开看，具体词语默认隐藏。

## 选词和改字

| 按键 | 作用 |
| --- | --- |
| `1`–`9` | 选第几个候选 |
| `空格` | 选高亮的候选 |
| `←` `→` | 移动高亮 |
| `⌥ ←` `⌥ →` | 回到前后词段改选 |
| `↓` | 展开成候选表，方向键上下左右选 |
| `回车` | 整句连打时保留末段字母。手动移动高亮后按回车选中该词。单个英文拼错时可能自动纠正 |
| `-` `=` | 翻页 |

## 词库和同步

词库保存在 `~/Library/Application Support/MixType/`。需要在自己的设备间共享词库和学习习惯时，可以打开 iCloud 同步。学习报告里的每日输入次数只留在本机，最多保留 30 天。同步和检查更新可以分别关闭。

## 安装

1. 在 [Releases](https://github.com/LinShanify/MixType/releases/latest) 下载最新的 `MixType-版本号.pkg`，双击安装。装到当前用户，不需要管理员密码
2. 安装程序会自动添加输入法。如果菜单栏没有「MIX」，到 系统设置 → 键盘 → 输入法 里添加 MixType
3. 菜单栏「MIX」→「MixType 设置…」可以改标点、管理词库。

安装包和程序均使用 Developer ID 签名并经过 Apple 公证。

## 更新

默认每天检查一次更新。开启后台下载后，MixType 会等当前这句打完并空闲一分钟，再安装更新。也可以在菜单栏「MIX」→「检查更新…」手动检查。想先试新版，可以在设置的「关于」里打开「收测试版」。

## 自己的词库

设置里可以加词、导入、导出。文件每行一个词，用 Tab 分隔：

```
米哈游	mihayou	50	!
Kubernetes	kubernetes
```

`!` 表示这串字母一打就排第一。不加的话只进候选，不挤掉常用词。

## iPhone 版（开发中）

iPhone 键盘和 Mac 版使用同一套输入引擎。键盘会根据手指常落的位置调整按键判定范围。iPhone 版仍在测试。

<p align="center">
  <img src="assets/touch-zones.gif" width="360" alt="按键判定区：每个键的判定区挪到你手指常落的地方，字母本身不动">
</p>

## 系统要求

macOS 13 或更高，Apple 芯片和 Intel 芯片都可以。目前支持简体中文和英文。

## 隐私

MixType 在本机处理按键和学习记录，开发者不会收到你的输入或学习报告。详见[隐私政策](PRIVACY.md)。

## 用到的开源项目

输入引擎 [librime](https://github.com/rime/librime) 与 librime-lua，自动更新 [Sparkle](https://sparkle-project.org)。词库和拼音数据使用万象拼音（rime-wanxiang）、AOSP PinyinIME、SCOWL、pinyin-data 和 phrase-pinyin-data。许可证随安装包附在 `MixType.app/Contents/Resources/SharedSupport/LICENSES/`。

---

<a id="english"></a>

**English** · Type Chinese pinyin and English in the same sentence without switching keyboards. Try `bangwocheckyixia` followed by Space to get “帮我 check 一下”. MixType learns from your choices on your Mac. The report shows 7 or 30 days of typing activity. Daily counts stay on this device. You can turn off iCloud sync and automatic updates separately. Requires macOS 13 or later on Apple silicon or Intel. [Download the latest release](https://github.com/LinShanify/MixType/releases/latest).
