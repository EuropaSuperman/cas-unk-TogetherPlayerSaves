# Together Player Saves

[中文](#中文) | [English](#english)

## 中文

**Together Player Saves** 是《未知伤亡》（Casualties: Unknown）多人联机 Mod **Casualties: Together** 的房主端存档补丁。

在原有联机存档流程中，如果一名客户端玩家中途退出，房主随后保存游戏，那么该玩家离线时的角色状态可能不会被写入存档。重新载入存档并再次加入后，该玩家可能会变成一个全新的角色。

本补丁会在玩家断开连接时暂存其角色状态，并在房主下一次保存时把该状态加入多人存档。房主载入存档后，该玩家再次加入服务器时会恢复此前的角色状态。

### 功能

- 保存已经断线的客户端玩家状态。
- 将离线玩家状态加入房主之后创建的多人存档。
- 玩家重新加入时恢复身体状态、物品栏及相关角色数据。
- 优先使用 Casualties: Together 当前运行中的原生重连状态。
- 仅在房主/服务器端工作，普通客户端不需要安装。

### 依赖与兼容版本

- [Casualties: Unknown Demo](https://store.steampowered.com/app/4576510/) `7.0.1`
- [BepInEx `5.4.23.4`](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.4)
- [Casualties: Together](https://github.com/creaturefeaturelarry/casualties-together) `4.0.1`
- [QoL Unknown](https://github.com/jimmyking9999999/QoL-Unknown) `1.0.4.8`

其他版本可能可以运行，但尚未验证。所有玩家使用的游戏版本和 Casualties: Together 版本应保持一致。

### 安装

1. 确保房主已经正确安装 BepInEx、Casualties: Together 和 QoL Unknown。
2. 下载 Release 中的 `TogetherPlayerSaves.dll`。
3. 将 DLL 放入游戏目录下的：

   ```text
   BepInEx/plugins/TogetherPlayerSaves/TogetherPlayerSaves.dll
   ```

4. 启动游戏，并在 `BepInEx/LogOutput.log` 中确认出现 Together Player Saves 的加载记录。

只有房主或专用服务器需要安装本补丁。加入游戏的客户端不需要安装它。

### 使用方法

本补丁没有设置界面，也不需要输入额外命令。正常进行联机游戏和保存即可。

### 注意事项

- 本补丁不会自行创建存档；玩家断线后，房主仍需正常执行一次保存。
- 只有玩家曾经成功加入当前游戏后，补丁才能记录其状态。
- 如果发生问题，请同时提供 `BepInEx/LogOutput.log` 和完整复现步骤。

### 关于本仓库

本仓库仅用于分发编译后的 Release，不提供源代码，也不包含游戏或其他 Mod 的文件。

这是一个非官方社区 Mod，与 Casualties: Unknown、Orsoniks、Oro Interactive、Casualties: Together 或 QoL Unknown 的作者及维护者无隶属关系。所有相关名称和资源归其各自所有者所有。

---

## English

**Together Player Saves** is a host-side save compatibility patch for **Casualties: Together**, the multiplayer mod for Casualties: Unknown.

In the existing multiplayer save flow, a client who disconnects before the host saves may be omitted from the multiplayer save. After the save is loaded and that client joins again, they may receive a completely new character.

This patch temporarily archives a player's character state when they disconnect and adds it to the host's next multiplayer save. When the host loads that save, the returning player can recover their previous character state.

### Features

- Preserves the state of disconnected client players.
- Adds offline player data to multiplayer saves subsequently created by the host.
- Restores body state, inventory, and related character data when the player rejoins.
- Gives priority to Casualties: Together's native in-session reconnect state when available.
- Runs only on the host/server; regular clients do not need the patch.

### Requirements and tested versions

- [Casualties: Unknown Demo](https://store.steampowered.com/app/4576510/) `7.0.1`
- [BepInEx `5.4.23.4`](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.4)
- [Casualties: Together](https://github.com/creaturefeaturelarry/casualties-together) `4.0.1`
- [QoL Unknown](https://github.com/jimmyking9999999/QoL-Unknown) `1.0.4.8`

Other versions may work but have not been verified. All players should use matching game and Casualties: Together versions.

### Installation

1. Make sure the host has BepInEx, Casualties: Together, and QoL Unknown installed correctly.
2. Download `TogetherPlayerSaves.dll` from the Releases page.
3. Place the DLL at:

   ```text
   BepInEx/plugins/TogetherPlayerSaves/TogetherPlayerSaves.dll
   ```

4. Start the game and confirm that Together Player Saves appears in `BepInEx/LogOutput.log`.

Only the host or dedicated server needs this patch. Joining clients do not need to install it.

### Usage

The patch has no configuration screen and requires no additional commands. Play and save normally.

### Notes and limitations

- This patch does not create saves by itself. The host must still save normally after a player disconnects.
- A player must have joined the current game successfully before their state can be archived.
- When reporting a problem, include `BepInEx/LogOutput.log` and complete reproduction steps.

### About this repository

This repository distributes compiled releases only. Source code, game files, and files belonging to other mods are not included.

This is an unofficial community mod and is not affiliated with the developers or maintainers of Casualties: Unknown, Orsoniks, Oro Interactive, Casualties: Together, or QoL Unknown. All related names and assets belong to their respective owners.
