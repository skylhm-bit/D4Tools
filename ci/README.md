# Windows 单元测试工作流（待启用）

`ci/windows-unit-tests.yml` 是在 Windows runner 上跑全量单元测试的工作流模板。
因为当前 GitHub App 没有 `workflows` 写权限，无法直接放进 `.github/workflows/`，所以先放在这里。

启用方式（任选其一）：

1. 在 GitHub → Settings → Applications → Installed Apps → Configure 里，把 **Workflows** 权限设为 Read and write，
   并确认本仓库在授权范围内；之后由 Mavis 自动放进 `.github/workflows/` 并触发。
2. 手动：在网页上新建 `.github/workflows/windows-unit-tests.yml`，粘贴 `ci/windows-unit-tests.yml` 的内容，然后手动 Run workflow。

该工作流做三件事：Python 3.12 → 安装 `requirements.txt` + pytest → `python -m pytest tests -q`。
