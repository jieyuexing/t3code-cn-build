# t3code-cn-build — Agent 入口

- 总仓登记 id `t3code-cn-build`；遵守总仓 `code/AGENTS.md` 与总仓根 `AGENTS.md`。
- 本仓只拥有 `.github/workflows/build.yml` 与说明：在 GitHub 托管 runner 上按给定提交构建、验证私有 fork `jieyuexing/t3code-cn` 三平台产物，并按参数在本仓发布 `cn-v` Release（本仓即发版仓，标签打在本仓默认分支 HEAD）；构建步骤与发布条件以 `README.md` 为准。
- 不放 fork 源码、i18n 字典或同步流程（归 fork 仓 `i18n/README.md` 与总仓 `host/docs/FORKS.md`「上游 fork」）。
- `publish=true` 是对外发布；只在 t3code-cn 每日同步流程或用户明确要求时触发。发布用本仓 `github.token`；读私有 fork 的令牌只存仓库 secret（名 `T3CODE_ZH_RELEASE_TOKEN`，沿用改名前的名字，只需 fork 的 Contents 读），只给取源码、校验与 publisher 这几个不跑依赖代码的步骤，不进文件与日志。
