# Spire Duel：同机双人卡牌对战

Java 17+、libGDX、Apache Derby Embedded。两人在同一台电脑交替操作。GUI 和 CUI 使用同一个规则引擎与控制器。

## 启动

已经构建的程序位于 `target/spire-hotseat.jar`，需与 `target/lib/` 一起保留。

### Windows

双击上一层的 `开始游戏.cmd`，或本目录的 `run-gui.cmd`。命令行版使用 `run-cui.cmd`。

重新构建与测试：

```powershell
.\mvnw.cmd verify
```

### macOS（Apple Silicon）

在上一层双击 `开始游戏.command`（图形界面）或 `命令行游戏.command`（命令行），或在本目录运行：

```bash
./run-gui.sh    # 图形界面（自动以 -XstartOnFirstThread 启动）
./run-cui.sh    # 命令行界面
```

重新构建与测试：

```bash
./mvnw verify
```

已在本机 Apple Silicon（arm64）MacBook 验证：65 个 JUnit 测试全部通过，GUI 以 91 次界面点击完成 13 回合完整对局（见 `output/gui-smoke.json`）。Intel（x86_64）Mac 尚未验证，见上一层 [TODO.md](../TODO.md)。

Maven Wrapper 首次使用需要网络。构建时从相邻 `../MySlayTheSpire/src/main/resources` 读取原素材，运行打包后的 JAR 不再需要该源码目录。

## 怎么玩

1. 选择 Begin a local duel。
2. 玩家 1 选择 Ironclad、Silent 或 Defect；点击卡牌添加，点击右侧条目移除。也可用 Starter deck 自动填满 15 张后调整。
3. 输入卡组名可 Save deck；Load saved 可加载该职业保存过的卡组。
4. 确认后玩家 2 完成相同步骤。开始对局时将键盘交给当前玩家，点击 Ready 显示手牌。
5. 点击手牌立即支付费用并结算该牌全部效果，随后可继续出牌；点击 End turn 才执行回合结束效果并交给对方。HP 降到 0 判负，结果自动保存。

手牌超过屏幕宽度时横向滚动。Match log 查看战斗记录，主菜单 Match history 查看历史结果。

Settings / Options 可设置全屏/窗口、窗口分辨率、垂直同步、音乐与音效音量；点击 Apply settings 生效并保存到 `data/settings.properties`，下次启动会恢复。在构筑、交接和战斗页面可点击 Options，或按 Esc 打开/关闭设置。菜单中提供 Return to main menu 与 Exit game；正在进行的对局或未保存的构筑会先提示确认，取消可继续。窗口右上角关闭按钮也走相同的退出确认。

每回合基础 3 能量、抽 5 张牌。保留一代三职业初始遗物：Silent 首回合额外抽 2 张，Defect 初始一个闪电球，Ironclad 胜利后恢复 6 HP。职业 HP 按用户要求为 80、65、70。格挡在自己下一回合开始清除；Blur 可保留格挡。

## 当前范围

- 已有可运行的完整对局流程、三职业、卡组构建、CUI/GUI、存档和历史记录。
- 当前实装 122 张基础卡：红 42、绿 28、蓝 37、无色 15。菜单和构筑页只开放已实现的卡牌，不把未实现卡牌当作可用。
- 卡牌升级系统已移除，只允许基础卡。Apotheosis 的唯一效果是升级，因此一起从卡池移除；旧升级卡存档不会删除，加载或导入时会提示重新构筑。
- 支持攻击、格挡、多段攻击、力量、敏捷、虚弱、易伤、毒、人工制品、能力牌、消耗、抽牌、能量及四种充能球等。完整清单见 [卡牌范围](src/main/resources/catalog/SUPPORTED_CARDS.md)。
- 原版共 265 个红/绿/蓝/无色卡牌源码文件；其余 143 张基础卡及更多遗物仍待扩展，逐文件差异见 [SOURCE_CARD_MATRIX.md](SOURCE_CARD_MATRIX.md)。没有实现原版完整单人爬塔流程。
- CUI 输入卡牌编号、GUI 点击手牌均立即结算；抽到的牌和获得的能量可在本回合继续使用。GUI 播放该牌反馈期间暂时锁定操作，完成后继续当前玩家回合。未出的牌在回合结束弃置。
- GUI 使用原版 Spine 骨骼与 Idle/Hit 动画、源码攻击位移、原特效图集、Exordium 分层背景和原音乐/音效。抽牌/弃牌及逐次命中反馈读取真实引擎事件；结束回合的反馈播放结束才交接机器。当前使用英文，未生成新美术素材。
- 城市/彼方场景、火炬交互、所有专用大型卡牌特效及完整原 UI 仍待接入；已有资源不等于已完成移植。

## 存档与文件

默认使用 `data/hotseat-derby/` 保存卡组、玩家资料、比赛记录和日志，无需启动数据库服务。`data/logs/last-match.txt` 为最近一局文本日志。可通过 `-Dpvp.dataDir=路径` 指定独立目录。旧 H2 数据库文件保留在原位，不会自动导入 Derby。已导出的 JSON 卡组可从游戏内重新导入。

CUI 构筑命令 `save 名称`、`load` 操作数据库，`export 路径` 导出 JSON；主菜单 Import deck JSON 导入。非法卡牌、错误职业或非 15 张卡的文件会被拒绝。

## 结构与来源

- `model/`：纯 Java 战斗模型，卡牌父类与攻击/技能/能力子类、CardFactory、状态快照和 Observer。
- `controller/`：CUI/GUI 共享的游戏操作、卡组验证和完成对局保存。
- `view/cui/` 与 `view/gui/`：可替换的文本/图形视图。
- `persistence/`：GameDao 接口与 Derby Embedded/JDBC 实现。
- `scripts/extract-card-catalog.py`：从本地一代源码及英文文本提取卡名、费用、数值和图片路径。

参考工程：[Li-Binghui/MySlayTheSpire](https://github.com/Li-Binghui/MySlayTheSpire)，提交 `c76684426329d59ec95a472792dacb703e59918c`。复用原卡数据和图片、UI、字体资源；依据原卡行动和状态代码适配双玩家引擎，没有直接运行原单人全局状态。源码对应关系见 [SOURCE_NOTES.md](SOURCE_NOTES.md)。原工程保留在相邻目录。

## 验证

当前 65 个 JUnit 测试全部通过，覆盖牌堆、费用、队列延迟、伤害与状态、球、胜负、存档重开、损坏导入保护，以及长对局 CUI。测试报告在 `target/surefire-reports/`。GUI 已通过 91 次界面点击完成 13 回合对局，并验证卡组保存/读取、新增比赛记录、三英雄骨骼、音频播放和逐次战斗反馈（44 次出牌、29 次伤害）。结果见 `output/gui-smoke.json`。

GUI 实机流程验证（Windows 与 macOS 均适用，macOS 需 `-XstartOnFirstThread`）：

```bash
java -XstartOnFirstThread -Dpvp.smoke=true -Dpvp.dataDir=output/gui-test-data -jar target/spire-hotseat.jar
```

Windows 下省略 `-XstartOnFirstThread`：

```powershell
java -Dpvp.smoke=true -Dpvp.dataDir=output/gui-test-data -jar target/spire-hotseat.jar
```

测试通过实际 Scene2D 按钮事件从菜单打到胜负，输出 `output/gui-smoke.json` 及各页面截图。测试存档与正式 `data/` 分开。CUI 流程证据在 `output/cui-smoke.txt`。

Project 1/2 提交材料独立维护在上一层 `提交材料清单.md`，后续再整理。

## CUI 演示：随机选卡

Windows 下从仓库根目录运行 `命令行游戏.cmd`。主菜单的 `4 Starter demo` 使用固定种子和默认卡组，`5 Random match` 随机选择双方职业及各自职业池（含无色卡）中的 15 张卡，并在开局前完整显示卡组；实际战斗仍由两名玩家手动操作。创建自定义对局时，在卡组构筑中输入 `random` 可随机选出 15 张卡，之后可检查、移除或调整再开始。卡牌显示费用、类型、固有/消耗标签和效果说明。
