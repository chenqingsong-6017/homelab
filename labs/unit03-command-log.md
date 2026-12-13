# 单元3 · 命令记录（Unit 3: Command Log）

> **这是什么**：W2（本周）Dockerfile/build/run/logs/exec 一线的**真实命令记录**——命令＋关键输出＋一句判读，三要素一条。
> **来源与边界**：本周新敲部分全部取自 Cedar 的屏幕实证与工作日志（2026-11-30 / 12-01 / 12-02），逐条标日期；历史部分引用同目录 `unit03-dockerfile.md` 的 A~G 实证，不重复抄。**成功与失败照实记**——失败和待验不粉饰成成功，这是命令记录的价值。
> **状态**：整理稿，待 Cedar 核对。按 `规则.md`「AI 代写不算产出」，内容虽来自你的真实屏幕，仍需你过目、必要时补一句自己的话，才算你的交付物。

---

## 第一节 · 本周新敲（11-30 ～ 12-02）

### 1. `ls -l /etc/services`（12-01，VM `Linux-chen-1` / chen）

```
-rw-r--r--. 1 root root 692252 Jun 23  2020 /etc/services
```

- **判读**：②栏 `1` ＝ **链接数**＝有几个名字指着这份内容，**不是「有一个文件」**（11-23、11-30 两次答错处）。当天复核：数字读对了，L1 解释仍卡住。
- **屏幕差异**：小抄历史实测写 `677K`，本机屏幕是 `692252`（字节）——显示格式不同，以屏幕为准。

### 2. `ls -ld /tmp`（12-01，VM / chen）

```
drwxrwxrwt. 15 root root 4096 Dec  1 22:04 /tmp
```

- **判读**：末位 `t` ＝ **粘滞位**，占 `x` 那格但表示仍有 `x`（叠加不是顶替）；谁都能写、只能删自己放的，管别人不管房东 root。
- **顺带实证**：②栏 `15` ＝ 目录链接数（目录最少 2、每多一子目录 +1）；⑤栏 `4096` ＝ 目录名单大小（贴什么量什么）。
- **当天状态**：字符读出正确；L1 解释（谁在拦、t 与 rwx 关系）考试未过，留错区。

### 3. `systemctl status sshd`（12-01，VM / chen）— 首次失败、重敲成功

第一次（失败）：
```
$ systemctl status sshd
Unknown command verb status.
```
第二次（原样重敲，成功）：
```
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-01 21:51:26 CST; 32min ago
   Main PID: 815 (sshd)
     CGroup: /system.slice/sshd.service
             └─815 "/usr/sbin/sshd -D [listener] 0 of 10-100 startups"
```
- **判读**：`Active: active (running)` ＝服务活着（11-24 那题的现场答案）；`Loaded` 的 `enabled` 是登记状态、`preset: enabled` 是出厂建议，**两回事**；`Main PID` 认房东不认装修队。
- **首次失败推断**：`status` 动词拼写正确却报 `Unknown command verb`，原样重敲即成功——按「归错对象」判据，是**混进了屏幕上看不见的字符**（输入法/粘贴），整条删掉重敲。**推断，非已验证**。

### 4. `ps -e | grep sshd`（12-02，VM / chen）

```
815 ?        00:00:00 sshd
```

- **判读**：`815` 与第 3 条 status 屏的 `Main PID: 815` **两屏互证**；`?` ＝ TTY 栏系统开机自起（无终端挂靠）；`00:00:00` ＝真烧的 CPU 时间（闲时几乎为零）。**服务＝长住后台程序**，非敲完就走的前台命令。`|` 是半角竖线（管道，把左边输出送进右边 grep）。

### 5. `docker run myhello:v1`（11-30，VM / chen）— ⚠️ 两次卡住，失败/待验

第一次（时间戳 63.x）：
```
$ docker run myhello:v1
[   63.145379] exe: overlay not supported
[   63.583691] docker0: port 1(veth936a67c) entered blocking state
... eth0: renamed from vethabe2715b ... forwarding state
```
第二次（时间戳 197.x）：
```
$ docker run myhello:v1
[  196.974591] exe: overlay not supported
[  197.294891] docker0: port 1(vethf86a775) entered blocking state
... forwarding state
```
- **判读**：两次都**只有内核消息**（建容器网络），**无 `hi`、无报错、无回提示符**——不判成功也不判失败。`overlay not supported` 含负面词但成因**未验**；网络层消息出现⇒镜像可能已找到（推断）。昨晚关机，完整输出丢失；**`myhello:v1` 到底在不在仍待验**。
- **诚实标注**：这条不能写成「run 跑通」——两次都没抓到结果。

---

## 第二节 · 历史实证（索引，不重复抄）

本节命令的**完整原文与输出**在同目录 `unit03-dockerfile.md`，这里只列索引与结论：

| 实证 | 命令 | 结论（详见原文） |
|---|---|---|
| A 建文件 | `cat > Dockerfile` | 手打建文件，`Ctrl+D` 存盘；查换行用 `cat -A` |
| B 构建运行 | `docker build -t myhello .`／`docker run myhello` | build 无 `hi`、run 出 `hi` ⇒ CMD 只在 run 时执行 |
| C 两种 CMD | `docker inspect --format '{{.Config.Cmd}}' myhello:latest myhello:v2` | shell 形式套 `/bin/sh -c`、exec 形式原样 |
| D 分层 | `docker history myhello:v2` | CMD 层 0B、根文件系统 8.11MB；`<missing>`＝中间层 |
| E 时机证人 | Dockerfile 加 `RUN echo building now` | RUN 在 build 执行并固化成层，CMD build 时不执行 |
| F COPY | `DOCKER_BUILDKIT=0 docker build -t myhello:v4 .` | COPY 写文件进层（1.4kB）、CMD 是配置（0B）；层体积看文件系统变没变 |
| G 端口 | 五行版 Dockerfile ＋ `-p 8080:80` ＋ `curl localhost:8080` | `EXPOSE` 只是声明，`-p` 才在内核写 DNAT 真开门 |

**环境墙四次实战**：见 `unit03-dockerfile.md`「环境墙实战」段——FROM 带域名必撞墙、本地短名/ID 应急法及边界、daemon.json 加速、BuildKit 把纯 ID 当仓库名。

---

## 未做 / 待验（照实留账）

- **未做**：粘滞位删除实验（root 造文件、chen 删被拦）——12-01 你喊停、取消，未碰写操作。
- **未做**：`systemctl stop`／`enable`——写操作留清单，未经点头。
- **待验**：`docker run myhello:v1` 成没成；build 的 daocloud `403 allowlist` 归因（网络／VPN 出口／名单）。
- **L1 未过**：链接数、粘滞位（两次考试同型：会读会敲、解释不出机制），台账记在 `进度.md`「能力台账」。

---

> **交付判定**：本文件＝W2 三样交付物之一的「命令记录」。按 `规则.md`，`AI 代写不算产出`——需 Cedar 核对/补一句自己的话，并在 GitHub Desktop 提交，才算落盘收口。
