# 瘤子荣神桌宠 · Codex / Petex

## 没有 Codex？从这里开始

**只需下载两个文件，就能让荣神在桌面上跑起来。**

1. **[下载 Petex 本体（Windows x64 · 1.1.23）](https://github.com/iebb/petex/releases/download/v1.1.23/Petex-1.1.23-win-x64.exe)**，双击安装后打开 Petex。用 Mac 的朋友请到 [Petex 发布页](https://github.com/iebb/petex/releases/tag/v1.1.23) 选择对应的 Mac 版本。
2. **[下载荣神桌宠（rongshen-petex.zip）](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/rongshen-petex.zip)**，**不用解压**。
3. 打开 Petex 设置，点宠物列表下方的 **导入文件**，选中刚下载的 `rongshen-petex.zip`。
4. 选中 **瘤子荣神 · Petex 专用版**，打开 **动画**，点 **完成**。试着往左拖，荣神就会静步单摸，往右拖就大脚步跑。

想让荣神跟着鼠标转头，或解决越拖越大的问题？Windows x64 用户可以再装[互动补丁](#patch)。已有 Codex 的朋友可以直接看 [Codex 版安装](#codex)。

## 认识荣神

这只桌宠的原型是抖音《无畏契约》主播 **荣誉**，粉丝们喊他 **荣神**。江湖人称「国服第一尚勃勒」「上神话次数最多之人」。

荣神那套「三发猎头」瘤子打法，讲究一个精打细算。队友起长枪，他给金牌猎头买三发子弹，揣着钱包就去静步单摸。三发打完怎么办？那就看地上有没有好心人送来的枪了。

## 选哪个版本？

| 你想怎么玩 | 下载 | 安装方法 |
| --- | --- | --- |
| 让荣神给 Codex 放哨，完工时秀一把 ACE | [Codex 版 · rongshen.zip](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/rongshen.zip) | [一键或手动安装](#codex) |
| 不用 Codex，只想在桌面上拽着荣神跑 | [Petex 版 · rongshen-petex.zip](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/rongshen-petex.zip) | [直接导入](#petex) |
| 在 Petex 里既能跟着鼠标转头，又能左右拖着跑 | [Petex 桌宠＋补丁＋说明](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/Rongshen-Petex-Patch-1.0-Win64.zip) | [安装互动补丁](#patch) |

**已经有荣神了？** 可以[只下载互动补丁](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/Rongshen-Petex-Patch.exe)。补丁仅适配 **Windows x64 上的原版 Petex 1.1.23**。使用 Codex 版无需补丁。

## 怎么逗荣神

| 动作 | 在 Codex 里 | 在 Petex 里 |
| --- | --- | --- |
| 静步单摸 | 按住往左拖 | 按住往左拖 |
| 大脚步跑 | 按住往右拖 | 按住往右拖 |
| 原地起跳 | 鼠标悬停在荣神身上 | 原地长按 |
| 挥手打招呼 | 由客户端触发 | 单击荣神 |
| 转头看你打字 | 在桌宠旁的快捷聊天框打字，荣神会看向文字光标 | 安装补丁后，待机时跟随鼠标转头 |

给 Codex 派个活，荣神就单膝跪地，掏出「高级望远镜」孤高火力替你放哨。任务完成、结果等你查看时，他会把大狙往地上一杵，往上一靠，头顶亮出 **ACE**。动作何时出现、持续多久由 Codex 控制。

Petex 可以独立运行。想看盘腿托腮、抱头红温、举狙放哨或倚狙庆祝，打开设置，在顶部选动作，点 **播放**。Petex 也能随机播放动作，和 Codex 任务进度无关。

<a id="codex"></a>
## Codex 版安装

### 方式一 · 让 Codex 一键安装

把下面整段发给电脑上的 Codex。

```text
请帮我安装「瘤子荣神」Codex 桌宠。
仓库 https://github.com/sakii420/rongshen-codex-pet
只下载最新 Release 中的 rongshen.zip，不下载或运行 Petex 补丁。
将压缩包里的 rongshen 文件夹安装到 CODEX_HOME 下的 pets 目录。
如果没有设置 CODEX_HOME，使用用户主目录下的 .codex。
已有同名桌宠请先备份。安装后检查 pet.json 和 spritesheet.webp 是否齐全，并告诉我怎么启用。
```

### 方式二 · 手动安装

1. 下载并解压 [rongshen.zip](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/rongshen.zip)，找到里面的 `rongshen` 文件夹。
2. 把整个文件夹放进下面的目录。没有 `pets` 文件夹就新建一个。

   | 系统 | 默认目录 |
   | --- | --- |
   | Windows | `%USERPROFILE%\.codex\pets\` |
   | macOS | `~/.codex/pets/` |

   已设置 `CODEX_HOME` 的用户，请使用该目录下的 `pets` 文件夹。

3. 确认文件结构，避免多套一层文件夹。

   ```text
   pets/
   └── rongshen/
       ├── pet.json
       └── spritesheet.webp
   ```

安装后，在支持自定义桌宠的 Codex 桌面端打开桌宠列表，选择 **瘤子荣神**。如果没看到，完全退出并重新打开 Codex。

<a id="petex"></a>
## Petex 版安装

1. 安装 [Petex](https://github.com/iebb/petex/releases)。如果想用互动补丁，请选 [Windows x64 版 1.1.23](https://github.com/iebb/petex/releases/tag/v1.1.23)。
2. 下载 [rongshen-petex.zip](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/rongshen-petex.zip)，**保留 ZIP，不用解压**。如果下载的是桌宠＋补丁分享包，只解压外层，找到里面的 `rongshen-petex.zip`。
3. 打开 Petex 设置，在宠物列表下方点蓝色的 **导入文件**，选中 `rongshen-petex.zip`。
4. 选中 **瘤子荣神 · Petex 专用版**，开启 **动画**，点 **完成**。拖不动时，请关闭 **鼠标穿透宠物**。

用过旧版「拖动版」的朋友，Petex 可能会识别到相同图集并沿用旧名字，直接选中即可。

<a id="patch"></a>
## Petex 互动补丁（推荐安装）

原版 Petex 1.1.23 拖动 V1 荣神时会跑，拖动 V2 荣神时只会转头。补丁让这两版荣神都能在待机时看向鼠标，左拖静步、右拖跑步，松手后恢复跟随。它还修复了 Windows 部分缩放比例下桌宠越拖越大的问题，尺寸修复对全部宠物生效。

**补丁会修改本机 Petex 程序。** 它仅替换安装目录下的 `resources\app.asar`，自动备份原文件。宠物库、桌宠原图、Codex 和系统缩放设置都保持不变。补丁由粉丝制作，未进行数字签名。

1. 从系统托盘右键点击 Petex 图标，选择 **退出**。只关设置窗口，程序仍会在后台运行。
2. 运行 [Rongshen-Petex-Patch.exe](https://github.com/sakii420/rongshen-codex-pet/releases/latest/download/Rongshen-Petex-Patch.exe)。如果没有自动找到安装位置，点 **选择程序…**，选中已安装的 `Petex.exe`。
3. 核对路径后点 **安装补丁**。若提示版本不匹配，请保留原文件，不要强行覆盖。
4. 重新打开 Petex，选中荣神，开启 **动画** 和 **跟随光标**。

**如何还原**　退出 Petex，再次运行同一个补丁，点 **还原原版**。请保留补丁和 `resources\app.asar.rongshen-1.1.23.bak`。建议升级 Petex 前先还原。

**不装补丁时如何临时恢复大小**　将设置中的 **大小** 滑块调到另一个数值，松开后再调回原值。

---

[全部下载与版本记录](https://github.com/sakii420/rongshen-codex-pet/releases) · [Petex 原项目](https://github.com/iebb/petex) · [Petex 许可](licenses/Petex/LICENSE) · [修改说明](licenses/Petex/NOTICE)
