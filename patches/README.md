# patches/

Telegram Pro 对上游 Nekogram 的全部改动，以有序补丁形式存放。

## 约定

1. 上游锁定 commit：`059479b0b19ef918c000246a928ffd04ee9a2188`
   （Nekogram main，APP_VERSION_NAME 13.4.6，2026-12-15 核实）。
   workflow 构建时浅克隆该 commit，再按文件名顺序 `git apply patches/*.patch`。

2. 命名：`NNNN-简短英文名.patch`，编号即应用顺序。
   - `0001-0009` 构建/换皮类（单 ABI、关 Sentry 上传、包名图标等）
   - `0010-0019` 小改功能（保存受保护、截图、去广告）
   - `0020-0029` Ayu 模块移植（防撤回/防编辑、隐身、闪图保存）
   - `0030+` 后续功能

3. 每个补丁头部写清：目的、改动文件、对应功能、默认开关状态。
   敏感功能（防撤回、防编辑、隐身）默认关闭。

4. 上游升级时：改 workflow 里的 `UPSTREAM_SHA`，逐个补丁试 apply，
   冲突的在本地上游克隆里 rebase 后重新导出补丁，编号不变。

5. 不进补丁的东西：api_id/api_hash、keystore、google-services.json
   一律走 GitHub Secrets 注入，仓库与补丁里零凭证。

## 当前补丁

见 `docs/补丁清单.md`（含每项的改动点定位与状态）。
