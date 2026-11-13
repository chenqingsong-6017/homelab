# homelab

我的 DevOps 动手实验室（My hands-on DevOps lab）。本仓库是我五格学习路线第 3 格「容器」（Grid 3: Containers），通往全球运维职业，代号 Plan B。

以「证据驱动」记录容器学习：每个单元都留下可复核的实物与验证输出（命令、结论、踩坑），而不是流水账。
Evidence-driven notes: every unit ships reproducible artifacts and verification output, not a diary.

## Goal（目标）
通过动手学容器：引擎 → 镜像 → Dockerfile → compose → 一个陌生人一条命令（`docker compose up`）就能跑起来的 demo。
Learn containers by doing: engine → images → Dockerfile → compose → a demo anyone can run with one command (`docker compose up`).

## Environment（环境）
- 操作系统（OS）：CentOS Stream 9（VirtualBox 虚拟机 VM）
- Docker 引擎社区版（Docker Engine CE）29.9.1、containerd 2.4.2、runc 1.5.2
- `daemon.json` 镜像加速已配置（2026-10-26，`docker info | grep -A 1 "Registry Mirrors"` 已验证生效）

## Progress（进度）
- [x] 第 1 单元（Unit 1）—— Docker 引擎基础：装好 docker-ce、跑通 hello-world、搞懂镜像与容器区别。
- [x] 第 2 单元（Unit 2）—— 镜像与容器生命周期（image & container lifecycle）
- [ ] 第 3 单元（Unit 3）—— 第一个 Dockerfile（实验 A–G 已跑通：`RUN`/`CMD` 执行时机、`COPY` 分层、`EXPOSE` 与 `-p` 端口映射、busybox httpd 网页服务；证据见 `labs/unit03-dockerfile.md`，实物见 `labs/unit03/Dockerfile`。**待本人确认后打勾**）
- [ ] 第 4 单元（Unit 4）—— docker compose
- [ ] 第 5 单元（Unit 5）—— demo 项目（一条命令 docker compose up）

## Repo Layout（仓库结构）

| 路径 | 内容 |
| --- | --- |
| `docs/00-environment.md` | 实验环境搭建记录 |
| `docs/troubleshooting.md` | 环境与网络排障笔记 |
| `labs/unit01-engine.md` | Unit 1 证据：引擎安装、hello-world、镜像与容器区别 |
| `labs/unit02-image-lifecycle.md` | Unit 2 证据：镜像与容器生命周期 |
| `labs/unit03-dockerfile.md` | Unit 3 证据：概念自证、分层、COPY、端口、环境墙实战、排障判读地图 |
| `labs/unit03/Dockerfile` | Unit 3 实物：五行版 Dockerfile（httpd 网页服务） |

按 `unit01 → unit02 → unit03` 顺序阅读；每份笔记都自带预测、验证输出与结论。

## Reproduce（复现 Unit 3 的网页服务）

`labs/unit03/Dockerfile` 里的 `COPY hello.txt` 需要一个尚未入库的文件，先补上再构建：

```bash
cd labs/unit03
echo "hello from inside the image" > hello.txt
docker build -t myhello:web .
docker run -d --rm -p 8080:80 --name myhello-web myhello:web
curl localhost:8080        # → hello from inside the image
docker stop myhello-web
```

- 不加 `-p 8080:80` 时 `curl` 会 `Connection refused`——`EXPOSE 80` 只是元数据声明，这正是 Unit 3 G 节要证明的结论。
- **网络前提**：Docker Hub 在实验所在地区不可直连。基础镜像需先 `pull` 并 `tag` 成本地短名，或按 `labs/unit03-dockerfile.md` 的「环境墙实战」配置 `daemon.json` 加速，否则 build 会在拉基础镜像时失败。

## Known Limitations（已知局限）

- Docker Hub 在我所在地区被墙，且免费镜像站不稳定（daocloud 已收紧白名单、1ms.run 也曾 `not found`）。**当前做法**：先把基础镜像 `pull` 下来并 `tag` 成本地短名，Dockerfile 的 `FROM` 一律写短名——构建时走本地、不联网。
- 用本地镜像 ID 作 `FROM` 只是离线应急：ID 只在本机有效、不可移植，且仅在 `DOCKER_BUILDKIT=0` 老构建器下成立（BuildKit 会把纯 ID 当仓库名去远端查 metadata）。有网络时一律用短名。
- `hello.txt` 尚未入库，`labs/unit03/Dockerfile` clone 后不能直接构建（复现步骤见上）。
- 本仓库是学习记录，不是生产可用的 compose 项目；Unit 4/5 完成后才会有「一条命令可跑」的 demo。
- 笔记随学习进度持续更新。

## License

[MIT](LICENSE) © 2026 chenqingsong-6017
