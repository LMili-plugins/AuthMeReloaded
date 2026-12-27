# AuthMeReloaded — LMili 适配版

- 原仓：https://github.com/AuthMe/AuthMeReloaded （克隆时 HEAD `bd40a51`，2026-12-22，版本 6.1.1-SNAPSHOT）
- 协议：GPL-3.0，保留原仓 `LICENSE` 与署名
- 打包模块：上游已有的 `authme-folia` 模块（Folia 平台适配层
  `FoliaPlatformAdapter`：entity/global/async 全部走 Folia scheduler）。
  LMili 基于 Folia，Folia scheduler 在 LMili 上可用，本适配走 Folia 路径，
  未引入 LMili 统一调度适配层。

## 改动清单

- 新增 `authme-folia/src/main/resources/lmili.json`：id `lmili.authmereloaded`，
  通用插件声明 `"mainClass":"fr.xephi.authme.AuthMe"`，trust `LOCAL`，
  dependencies `[]`，version `6.1.1`。随 folia 模块资源进 jar 根目录。
- `authme-folia/src/main/resources/plugin.yml`：已有 `folia-supported: true`，
  新增 `mili-supported: true`。
- `authme-folia/pom.xml`：新增 `io.github.xucy10:lmili-api:26.2-R0.3`
  provided 依赖（与已有 folia-api provided 双依赖，运行时由服务端提供）。
- `authme-core` 的 `BukkitService` 四个旧方法
  （`scheduleSyncDelayedTask`×2、`runTask`、`runTaskLater`，无实体版本）
  原先直调 `Bukkit.getScheduler()`，在 Folia/LMili 上会抛
  `UnsupportedOperationException`；改走已有的 `SchedulingAdapter`
  全局线程路径（Folia 下即 global region scheduler）。
  返回值无 Bukkit 任务 id 可给，分别返回 -1 / null；主代码调用方
  均为实体版本，未受影响。
- `authme-core` 的 `TaskCloser`（关服等待异步任务）调用 Bukkit scheduler
  的 `getActiveWorkers`/`isCurrentlyRunning`，加
  `UnsupportedOperationException` 兜底：Folia/LMili 下视为无待等任务。

## 已知限制（未改，如实记录）

- 自建线程池保留：`CacheDataSource` 的 cached 线程池、premium 模块
  `PremiumVerificationPacketListener` 的 lookup 线程池、HikariCP 连接池、
  内嵌 bStats 线程。均未改走 LMili 统一调度。
- `AbstractSpigotPlatformAdapter` 中的 Bukkit scheduler 调用是 Spigot
  平台实现，folia jar 不走该路径，未改动。
- 只打包 folia 模块；spigot/paper/bungee/velocity 模块未适配。

## 验证结果

- 仅静态核查：lmili.json 为合法 JSON 且 mainClass 类文件存在；
  plugin.yml 含 folia/mili-supported；workflow YAML 合法。
- 按用户指令未做本地构建，构建与 jar 内含 lmili.json 由 CI
  （`.github/workflows/build-release.yml`，JDK 25，
  `mvn -pl authme-folia -am package -DskipTests`）验证。
- 未做 LMili 实机运行验证。
