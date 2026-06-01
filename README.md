<div align="center">
  <h1>DB-Vuln-Lab (主流数据库漏洞复现实验室)</h1>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Work_in_Progress-brightgreen.svg?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/PRs-Welcome-blue.svg?style=flat-square" alt="PRs Welcome">
</p>

本项目致力于收集、整理和复现主流数据库系统的典型安全漏洞。通过整合来自各类顶尖安全社区及漏洞情报平台的信息，结合实战化的开源靶场平台，为网络安全初学者及从业人员提供一份详尽、结构清晰的数据库漏洞学习与研究参考。

> **⚠️ 法律免责声明 / Disclaimer**  
> 本项目包含的所有漏洞分析、复现过程及测试脚本（PoC/EXP）**仅供合法的网络安全教学、企业安全自查与学术研究使用**。请使用者严格遵守当地相关法律法规，**严禁用于任何未授权的非法攻击目标**。由使用者滥用本项目内容所造成的一切直接或间接后果与损失自行承担，原作者与项目贡献者不承担任何连带责任。

## 📚 项目简介

随着业务系统对数据的依赖日益加深，数据库组件的安全性成为了基础设施防御的重中之重。基于此，本项目的建设遵循以下原则：

- **信息来源权威性**：漏洞情报广泛梳理自 CVE/CNVD/CNNVD 官方通告、长亭科技、360漏洞云等顶尖漏洞研究及监测平台。
- **复现环境标准化**：依赖于 [Vulhub](https://github.com/vulhub/vulhub)、[Vulfocus](https://github.com/fofapro/vulfocus)、Vulnhub、Vulapps 等成熟的开源靶场环境，确保测试过程高度一致且可复现。
- **覆盖生态广泛**：涵盖 PostgreSQL、CouchDB、Redis、MySQL 等常见的关系型与非关系型开源数据库。
- **渐进式持续迭代**：目前已完成部分历史经典高危漏洞的复现和梳理，后续将持续跟进新披露的数据库漏洞并补充优质靶场教程，欢迎社区共建。

## 📂 项目结构与导航

本项目采取动态更新机制，持续跟进并收录各类数据库及关联框架的安全漏洞。为了使得仓库维护更加灵活、避免随时翻新主从文档引起的冗余，本说明页不再罗列具体的漏洞 CVE 编号清单。

教程与环境主要以**目标组件/平台**作为一级子目录进行归纳收拢。您可以直接进入相对应的目录板块进行探索：

- 🐘 **`/postgreSQL/`**：PostgreSQL 数据库生态中相关的越权操作、命令注入验证及提权漏洞。
- 🛋️ **`/couchDB/`**：CouchDB 数据库框架下的垂直越权、Cookie 解析及 RCE 相关经典漏洞。
- 🔺 **`/redis/`**：Redis 缓存数据库系统内的未授权访问、Lua 沙盒逃逸机制以及主从架构缺陷的利用场景。
- ⚙️ **`/vulfocus/` & `/vulnerable/`**：衍生收纳自各大开源综合靶场（如 Vulhub/Vulfocus 等）所涉及的其他 Web 框架、CMS 管理后台或应用平台组件安全漏洞（涵盖诸如 Django、InfluxDB、GeoServer 等高危缺陷挖掘）。

> **💡 学习与探索提示**：随着项目的推进更迭，会不断有新的体系和单品实战演练方案并入。请直接进入您感兴趣的各大类文件夹，查阅针对独立单体建立的漏洞分析 `.md` 文档及可能附带的辅助概念证明执行文件（PoC / EXP）。

---

## 🚀 快速开始

### 1. 基础环境准备
为了顺利运行各个漏洞的复现环境，建议您的测试机预装以下基础工具：
- [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/install/) (用于快速拉取和启动靶场)
- Python 3.7+ (用于运行大部分 PoC/EXP 脚本)

### 2. 使用方法
将本仓库克隆到本地计算机：

```bash
git clone https://github.com/YourUsername/DB-Vuln-Lab.git
cd DB-Vuln-Lab
```

进入您想要学习的漏洞目录，阅读该目录下的 Markdown 说明文档（如 `cve-xxx.md`）进行复现。例如：
```bash
cd postgreSQL/cve-2022-1552/
cat cve-2022-1552.md
```
部分目录已提供开箱即用的自动化测试脚本（如 `poc.py`）。在执行脚本前，请务必确认已经正确启动了对应的环境，并安装了脚本可能依赖的第三方库（如 `requests` 等）。

## 🤝 参与贡献

网络安全生态的发展离不开开源共享。由于本项目尚处于不断完善的阶段，我们非常期待并欢迎同行/社区伙伴提交 **Issue** 讨论或者直接发起 **Pull Request**：

1. **Fork** 本项目仓库
2. 创建您的特性分支 (`git checkout -b feature/NewDatabaseVuln`)
3. 遵循现有的文档排版规范，添加新的漏洞研究与代码 (`git commit -m 'Add steps for CVE-XXXX-XXXX'`)
4. 推送分支到您的远程仓库 (`git push origin feature/NewDatabaseVuln`)
5. 开启一次 **Pull Request**

提交复现文章时，推荐附带清晰的过程截图以及必要的环境搭建指令。

## 📄 开源许可证

本项目主要采用 [MIT License](LICENSE) 许可协议开源。
