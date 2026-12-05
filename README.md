<p align="center">
  <img src="assets/icon.png" width="128" alt="MixType">
</p>

<h1 align="center">MixType</h1>

<p align="center">
  <b>越用越懂你</b><br>
  Mac 上中文、英文混在一句里打，不用切换输入法。完全离线，词库只在你自己的设备和你自己的 iCloud 里。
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

不用大模型：词典、规则，加上从你打字里学到的习惯，全部在本机算，不联网，不收集任何输入内容。

## 打起来是这样

| 你打的 | 出来的 |
| --- | --- |
| `zhege bug mingtian fix yixia` | 这个bug明天fix一下 |
| `gen kehu confirm yixia schedule` | 跟客户confirm一下schedule |
| `yxiia` · `zhonngwen` · `recieve` | 一下 · 中文 · receive（拼音、英文打错都认得）|
| `Today's` · `dont` · `Im` | Today's · don't · I'm |
| `zmla` | 怎么啦（只打声母也行）|

- 英文单词后面自动加空格；紧接着打中文或标点时，这个空格自动去掉
- 纠错后马上按删除键，就退回你打的原样
- 选了前面几个字、后面打错了：删除键只删后面没选的字母，选好的字留着
- 终端、VS Code、Xcode 这类写代码的 App 里偏向英文：`ls`、`cd`、`git` 直接出命令，不自动大写、不纠错；App 在设置里可以加减

## 越用越懂你

不用导入词库，从空白开始，按你的习惯慢慢长出来。

| 你做的事 | MixType 学到的 |
| --- | --- |
| 常选某个字词 | 选过的升上来，常用的长期靠前 |
| 删掉刚打的词，重打改选了别的 | 下次同样的字母，你改选的排第一 |
| 人名、公司名、术语打了两次 | 收进「我的词库」，以后整词出现 |
| 词典里没有的英文名、品牌名原样打了两次 | 收进「我的词库」，保留你的大小写 |
| 英文同一个词拼错又改对两次 | 下次直接给对的；纠错被你退回两次的，不再纠 |
| 同一对音（比如 in / ing）打错改对三次 | 自动打开这一对模糊音 |

学错的不会一直留着：自动学到的词半年没在任何设备上用过就淡出；你自己加的词不会动。学乱了可以在「我的词库」里重置，从头学。

<p align="center">
  <img src="assets/mac-settings.png" width="560" alt="设置里的「纠错」：自动纠正、不再纠正、中文改选，每条记着次数和时间">
</p>

## 选词和系统拼音一样

| 按键 | 作用 |
| --- | --- |
| `1`–`9` | 选第几个候选 |
| `空格` | 选高亮的候选 |
| `←` `→` | 移动高亮 |
| `↓` | 展开成候选表，方向键上下左右选 |
| `回车` | 没动过方向键：出你打的字母；动过：出高亮的词 |
| `-` `=` | 翻页 |

可选「整句更准」：下载约 390 MB 的语法模型，按整句挑字，同音字选错少很多，打字速度不变；关掉即删除。

## 完全离线，只经过你自己的 iCloud

- 打字、选词、学习都在本机完成，没有账号，没有统计；只记单个词和词与词的先后，不记句子
- 登录了 iCloud 的几台 Mac 之间自动同步：我的词库、字词排序、纠错、模糊音。数据在你 iCloud 云盘的「MixType」文件夹，不经过任何服务器；设置里可以关掉，关掉就什么都不出这台 Mac
- 词库是普通文本文件，放在 `~/Library/Application Support/MixType/`，随时导出、备份、删除
- 会联网的只有：每天检查一次更新（只从本仓库下载）、你打开「整句更准」时下载模型。设置里都可以关

## 安装

1. 在 [Releases](https://github.com/LinShanify/MixType/releases/latest) 下载最新的 `MixType-x.x.pkg`，双击安装。装到当前用户，不需要管理员密码
2. 安装程序会自动添加输入法；如果菜单栏没有「MIX」，到 系统设置 → 键盘 → 输入法 里添加 MixType
3. 菜单栏「MIX」→「MixType 设置…」可以改标点、管理词库

安装包和程序都经过 Apple 公证，双击就能装，系统不会拦。

## 更新

装好以后每天自动检查一次，有新版本在后台下载，你停下打字一会儿就装上。也可以在菜单栏「MIX」→「检查更新…」手动检查。想先试新版，可以在设置的「关于」里打开「收测试版」。

## 自己的词库

设置里可以加词、导入、导出。文件每行一个词，用 Tab 分隔：

```
米哈游	mihayou	50	!
Kubernetes	kubernetes
```

`!` 表示这串字母一打就排第一；不加的话只进候选，不挤掉常用词。

## iPhone 版（开发中）

和 Mac 版用同一套输入引擎，键盘按 iOS 自带拼音键盘量过；学到的经你自己的 iCloud 和 Mac 共用。还没上架。

<p align="center">
  <img src="assets/touch-zones.gif" width="360" alt="按键判定区：每个键的判定区挪到你手指常落的地方，字母本身不动">
</p>

## 系统要求

macOS 13 或更高，Apple 芯片和 Intel 芯片都可以。目前支持简体中文和英文。

## 隐私

MixType 不收集任何数据，打字全在本机。详见[隐私政策](PRIVACY.md)。

## 用到的开源项目

输入引擎 [librime](https://github.com/rime/librime) 与 librime-lua，自动更新 [Sparkle](https://sparkle-project.org)，可选的整句模型来自万象（amzxyz/RIME-LMDG，CC-BY-4.0）。词库来自 jieba、THUOCL、HanLP、SCOWL、Tatoeba、pinyin-data、phrase-pinyin-data。许可证随安装包附在 `MixType.app/Contents/Resources/SharedSupport/LICENSES/`。

---

<a id="english"></a>

**English** · MixType is a macOS input method for typing Chinese (pinyin) and English together without switching modes. It corrects typos in both languages, keeps the characters you already picked when you delete a typo after them, and learns your words and habits from scratch, with no import. Everything runs offline; your word list and what it learned sync only through your own iCloud, between your Macs, and that can be switched off. The only other network access is a daily update check against this repository and the optional sentence model download. macOS 13+, Apple silicon and Intel. An iPhone version is in development. [Download the latest release](https://github.com/LinShanify/MixType/releases/latest).
