# 交接文档 · Mindustry 分支「装包侧」

> 面向：接手本项目的 AI（或未来的自己）。读这一份就能继续干活，不需要翻之前的对话。
> 最后更新：2026-12-06，对应版本 **v4.2**。

---

## 0. 一句话背景

用户是代码小白，无法自己操作 GitHub / 编译。项目分三段：

```
AI Studio（上游 AI，只写 Java 代码，看不到图片）
      ↓ 推送
mindustry-src（源码中转库，仅代码）
      ↓ 装包 AI 合并 + 修编译错误 + 放美术资源
Mindustry（构建/发布库）
      ↓ 触发
mindustry-builder（构建机，Actions 正常）
      ↓ 产物
APK → GitHub Release + 手机 /sdcard/Download/
```

**核心原则**：上游只负责功能代码；构建配置、美术资源、版本号、编译错误修复全部由装包侧负责。

---

## 1. 三个仓库

| 仓库 | 作用 | 需要注意 |
|---|---|---|
| `jinitaimei436/Mindustry` | fork 自 Anuken/Mindustry（约 2 GB）。**唯一构建源 + Release 发布地** | 其 GitHub Actions 被平台禁用（见 §5），不要在这里跑 CI |
| `jinitaimei436/mindustry-src` | 纯代码镜像（872 文件 / 6.7 MB），给 AI Studio 导入用 | 只有 `core/src` + `tests`，**没有任何美术资源** |
| `jinitaimei436/mindustry-builder` | 构建机（普通仓库，Actions 正常）。checkout Mindustry → 编译 → 上传 artifact | **不能删**，删了就没法出包 |

还有一个空壳仓库 `V1.6`（只剩模板 README），待用户自行删除（需要 `delete_repo` 权限，当前 token 没有）。

---

## 2. 当前版本状态

| 版本 | APK | 状态 |
|---|---|---|
| **v4.2** | 78.2 MB | ✅ 当前，`master @ d675dc5` |
| v4.0.3 / v4.0.2 / v4.0.1 / v4.0 | 76.9 MB | ✅ 可玩 |
| v3.9 / v3.1 / v3.0 | 76.8–76.9 MB | ✅ 可玩 |
| v2.8.2 / v2.8.1 / v2.5 / v2.0.1 / v1.6.2 | 76–80 MB | ✅ 可玩 |
| v1.6.1 / v1.6 / v1.5 | 61 MB | ❌ **已标记损坏**（缺图集/未脱糖），Release 已加红色警告 |

所有 APK 都在对应 Release 附件里，永久有效（Actions artifact 会 30 天过期，不要依赖）。

---

## 3. 构建链关键配置（别改，改了会闪退）

### 3.1 `android/build.gradle`（仓库内，已固化）

```gradle
classpath 'com.android.tools.build:gradle:8.13.2'   // 原 8.2.2 有 R8 bug
```

```gradle
tasks.configureEach{ t ->
    if(t.name == 'mergeDebugAssets' || t.name == 'mergeReleaseAssets'){
        t.dependsOn ':tools:pack'
    }
}
```

### 3.2 两个必须理解的因果

| 配置 | 如果破坏 | 崩溃现象 |
|---|---|---|
| R8 **必须开启**（`minifyEnabled = true`） | 关掉后 default interface method 不脱糖 | `AbstractMethodError: arc.Application.addListener`，**一启动就崩** |
| `tools:pack` **必须先于** `mergeDebugAssets` | 顺序反了图集没进包 | `FileNotFoundException: sprites/sprites.aatls`，**加载完资源崩** |
| AGP 必须 ≥ 8.3 | 8.2.2 的 R8 读不到 `merged_java_res/base.jar` | 构建失败（不是运行期） |

### 3.3 构建机 workflow（`mindustry-builder/.github/workflows/build.yml`）

步骤：checkout `jinitaimei436/Mindustry` → JDK17 → clone Arc → 装 SDK 36 → `tools:pack` → `assembleDebug` → **双重校验** → 上传 artifact。

校验（缺一即失败）：
1. APK 内必须有 `assets/sprites/sprites.aatl*` —— 图集在
2. dex 内必须有 `Application$-CC` —— 脱糖在

---

## 4. 标准装包流程（每版照做）

```bash
# 1) 看上游同步了什么
curl -s api.github.com/repos/jinitaimei436/mindustry-src/commits

# 2) 拉快照（源仓库没有 assets，只有代码）
curl -sL codeload.github.com/jinitaimei436/mindustry-src/tar.gz/<sha> -o v.tar.gz

# 3) 只挑 core/ 和 tests/ 的文件，跳过 _DEV_ONLY_DELETE_BEFORE_RELEASE/ 和 public/
# 4) 复制进 /root/work/brepo（构建库的 partial clone，见 §8）
# 5) 更新 VERSION + CHANGELOG.md
# 6) commit + push 到 Mindustry master
# 7) 触发构建机（POST .../actions/workflows/build.yml/dispatches, body {"ref":"main"}）
# 8) 等 run 完成 → 下载 artifact → 解出 apk
# 9) 建 Release（tag=vX.Y）→ 上传 APK 附件
# 10) 复制到 /sdcard/Download/mindustry-vX.Y-debug.apk，删掉旧包
```

> 构建耗时约 5–7 分钟（含 checkout 2 GB 仓库）。

---

## 5. 坑：Mindustry 仓库的 Actions 被禁用

现象：返回 422 「Actions has been disabled for this repository」；推送不触发任何 workflow。

已确认：
- 不是账号问题（同账号新建仓库 dispatch 返回 204 正常）
- 不是权限问题（`PUT /actions/permissions {enabled:true}` 返回 204，但 dispatch 仍 422）
- 不能通过再 fork 一次绕过（GitHub 同一上游只允许一个 fork，返回的是已有 fork）

**唯一可行方案（已实施）**：普通仓库 `mindustry-builder` 作为构建机，跨仓库 checkout 后编译。不要再尝试修复 Mindustry 的 Actions。

---

## 6. 已修复问题总表

### 6.1 源码级（属上游 AI 的锅，值得反馈）

| 版本 | 文件 | 问题 | 修法 |
|---|---|---|---|
| v1.6 | `io/JsonIO.java` | 6 处 `Map.Entry` 与 `mindustry.maps.Map` 冲突 | 改 `java.util.Map.Entry` |
| v2.0.1 | `strategy/GlobalStrategyManager.java` | `applyRemoteProfile` 参数顺序/类型全错 | `(profile, planetName, sectorId, nowMs)` |
| v2.8.1 | `distribution/SectorConveyorPort.java` | `short item.id` 塞进 `ArrayDeque<Integer>` | `(int)item.id` |
| v2.8.3 | `SectorConveyorMath.java:378` / `SectorPowerGridMath.java:604` | `Comparator.comparingInt` 接口静态方法 → 运行期 `NoClassDefFoundError: Comparator$-CC` | 改显式 lambda 比较器 |
| v3.0 | `power/SurgeSectorPowerHub.java` | 缺 `import mindustry.type.*` | 补 import |
| v3.9 | `ui/fragments/HudFragment.java` | `Table.pad(float)` 不存在（`pad` 属 `Cell`） | 改 `margin(8f)` |
| v3.9 | `campaign/TroopLaunchPad.java` | lambda 捕获被重新赋值的 `tierOk`/`fits` | 取 final 快照 |
| v3.9 | `ui/dialogs/PlanetDialog.java` | lambda 捕获被重新赋值的 `agg` | 取 `fAggOuter` 快照 |
| v4.2 | `ui/dialogs/PlanetDialog.java` | 缺 `import mindustry.world.Block` | 补 import |

以上修复中，除 v4.2 那条外**都已回写进 `mindustry-src`**，所以上游拉取后基线是干净的。

### 6.2 构建链（装包侧，已永久固化）

| 版本 | 问题 | 修法 |
|---|---|---|
| v1.6 起 | `android-actions/setup-android@v3` 失效 | 改用 runner 预装 SDK 直调 `sdkmanager` |
| v1.6 起 | AGP 8.2.2 R8 读不到 `merged_java_res/base.jar` | 升级 AGP 8.13.2 |
| v1.6.1 | 图集在 `mergeDebugAssets` 之后才生成 | 仓库内加 `tools:pack` 依赖 + CI 先跑 pack |
| v3.9 起 | Actions 被禁用 | 建 `mindustry-builder` 构建机 |

---

## 7. 美术资源规范（最容易踩坑）

### 7.1 两个方块族的动画帧命名完全不同

| 方块 | 扫描器 | 正确命名 |
|---|---|---|
| `surge-sector-power-hub` | 自带 `scanFrames`，兼容 4 种写法 | `-start0`、`-run0`、`-stop0`（**无连字符**） |
| `*-troop-launch-pad` | `TroopAirliftAssets.loadFrameSequence` | `-bay-0`、`-charge-0`、`-launch-0`、`-cooldown-0`（**必须有连字符**） |
| `*-sector-conveyor-*` | 无帧动画 | 只有 base + `-full` |

> v4.2 曾因发射台用了无连字符命名，四段动画全部失效，132 帧改名才修好。
> 新增动画资源前，务必先看代码拼键：hub 是 `name + "-" + prefix + i`，发射台是 `basePrefix + "-" + i`。

### 7.2 方块名 ≠ 美术名（已发生两次）

| 美术提供 | 代码方块名 |
|---|---|
| `basic-troop-launch-pad` | **`low-troop-launch-pad`** |
| `advanced-troop-launch-pad` | **`high-troop-launch-pad`** |
| `*-sector-input` | **`*-sector-conveyor-receiver`** |
| `*-sector-output` | **`*-sector-conveyor-sender`** |

### 7.3 尺寸与目录

方块贴图 = `size × 32 px`（3×3→96、4×4→128、5×5→160），放 `core/assets-raw/sprites/blocks/<分类>/`，由 `tools:pack` 自动进图集。

### 7.4 已入库资源（v4.2）

| 资源 | 数量 | 位置 |
|---|---|---|
| 枢纽 `surge-sector-power-hub*` | 38 | `blocks/power/` |
| 兵员发射台（low/high/special） | 各 49 | `blocks/campaign/` |
| 区块传送带方块 | 8 | `blocks/distribution/` |

---

## 8. 工作区（/root/work）说明

| 路径 | 用途 |
|---|---|
| `/root/.dsh/gh_token.json` | GitHub token（scope：`public_repo` + `workflow`，**无 delete_repo**） |
| `/root/work/gh.sh` | API 的 curl 封装：`./gh.sh GET /repos/...` |
| `/root/work/brepo` | Mindustry 的 partial clone（`--filter=blob:none --sparse`），避免拉 2 GB |
| `/root/work/.last_sync` | 已合并的 src 提交 SHA |
| `/root/work/v4x/` | 各版 src 快照解压目录 |

### 8.1 `brepo` 使用注意（踩过坑）

```bash
cd /root/work/brepo
git pull --rebase --quiet origin master
mkdir -p <目标目录>          # 稀疏检出后目标目录可能不存在，必须先 mkdir 再 cp
cp <源文件> <目标文件>
git add --sparse <具体文件>   # 必须带 --sparse，否则报 outside of sparse-checkout
```

- **不要用 `git add -A`**：稀疏检出下可能误判成删除
- 提交前先 `git diff --cached --name-status` 核对，确认没有意外的 `D`

---

## 9. 高频坑与自检清单

每次装包前跑一遍：

```bash
cd /root/work/vX
# 1) 已知崩溃写法是否复发
grep -rn 'Comparator\.comparing\|addLast(item\.id)' core/src/mindustry | grep -v 'no Comparator'
# 2) 历史修复标记是否还在（期望 4 / 2 / 2）
grep -c fAggOuter core/src/mindustry/ui/dialogs/PlanetDialog.java
grep -c tierOkFinal core/src/mindustry/world/blocks/campaign/TroopLaunchPad.java
grep -c margin(8f) core/src/mindustry/ui/fragments/HudFragment.java
```

装完包后核对 APK：

```python
txt = zip.read('assets/sprites/sprites.aatls').decode('latin-1')  # 可正则提取区域名
b'Application$-CC' in dex_bytes                                  # 脱糖是否生效
```

---

## 10. 已知遗留 / 风险

| 项 | 说明 |
|---|---|
| `V1.6` 空仓库 | 待用户手动删除（Settings → Danger Zone） |
| `Tests` workflow 常年红 | `tests:test` 有失败用例，不影响 APK 构建与游玩 |
| 手机网络不稳 | 常见 SSL EOF / 断流；下载 artifact 必须「循环 + 断点续传 + zip 完整性校验」 |
| 版本号手工维护 | `VERSION` 由装包侧写，可能与 `Version.forkVersion` 不一致，以 VERSION 为准 |
| 上游偶尔漏同步 | 每次要核对 commit 列表，别只看最新一条（曾整版漏掉 v3.2） |

---

## 11. 与用户沟通的约定

- 用户是代码小白，**不要给步骤让他执行**，能代做的都代做
- 每次装包后汇报：APK 路径、改了哪些文件、修了什么编译错误、验证结果
- 上游 bug 要分类：源码级（值得转给上游 AI）vs 构建链（我们自己修）
- 涉及删文件 / 改版本号 / 换构建方案，先说清影响再动手

---

## 12. 接手第一步

```bash
/root/work/gh.sh GET /repos/jinitaimei436/Mindustry/releases/latest
/root/work/gh.sh GET '/repos/jinitaimei436/mindustry-src/commits?per_page=3'
/root/work/gh.sh GET /repos/jinitaimei436/mindustry-builder/actions/runs?per_page=1
```

然后按 §4 走。卡住先看 §5（Actions 禁用）和 §7（资源命名），这是历史上最耗时的两个坑。
