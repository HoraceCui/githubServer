# githubServer

<!-- github-actions-workflows -->
## GitHub Actions Workflows

本仓库 `.github/workflows/` 下共有 **8** 个 workflow：

| Workflow | 名称 | 触发 | Runner | 主要步骤 | 用到的 secrets / vars |
|---|---|---|---|---|---|
| `eu.yml` | eu | workflow_dispatch（inputs: ssh_user, ssh_port, new_username, ssh_password） | ubuntu-latest | remote-ssh: ✅ Checkout this repository → Set up WARP → 🚀 SSH into remote server and run scripts | secrets: eu |
| `euInit1.yml` | euInit1 | workflow_dispatch（inputs: ssh_addr, ssh_user, ssh_port, ssh_password） | ubuntu-latest | remote-ssh: uses:actions/checkout → Set up WARP → 📦 Init | — |
| `euInit2.yml` | euInit2 | workflow_dispatch（inputs: ssh_addr, ssh_user, ssh_port, new_username, ssh_password, ssh_new_port） | ubuntu-latest | remote-ssh: uses:actions/checkout → Set up WARP → 📦 Init → SSH to remote IPv6 server using password | — |
| `linuxAmd64.yml` | linuxAmd64 | push(branches=main; paths=version); workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → script 1 → Get IP Address → Send IP via curl → end | secrets: UPSTASH_TOKEN, UPSTASH_URL, cloud_github_2, code, id_gt126 |
| `linuxAmd64_ipv6.yml` | linuxAmd64_ipv6 | workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → Set up WARP → script 1 | secrets: cloud_github_3, code, id_gt126 |
| `test.yml` | test | workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → script 1 | secrets: ARCHIVE_PASSWORD |
| `test1.yml` | SSH Remote Command Execution with Manual Input Parameters | workflow_dispatch（inputs: host, username, port） | ubuntu-latest | ssh-command: Checkout code → Set up WARP → SSH to remote IPv6 server using password | secrets: ID_RSA_ARM |
| `windows2022.yml` | windows2022 | push(branches=main; paths=version); workflow_dispatch | windows-latest | win-server: Checkout code → cloudflared → ssh-server → code-server → Don't kill instace | secrets: CODE, cloud_winrdp, id_gt126, pass |
