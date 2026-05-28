# DevLinkHub

DevLinkHub 是一个面向开发者与技术决策者的高质量外部资源聚合平台，旨在系统化整理、分类并持续追踪国内活跃的技术型站点与开源生态入口。当前互联网上存在大量分散但极具价值的垂直技术站点（如政策解读平台、工业自动化门户、开发者社区等），然而缺乏统一索引与可信度评估机制。本项目通过结构化元数据采集、定期可用性校验及主题聚类，为工程师、架构师、技术管理者提供可信赖的一站式跳转中枢。

本项目适用于需要快速定位特定领域权威信息源的开发者，尤其适合关注国产软硬件生态、智能制造、开发者工具链及政策合规性的技术团队。DevLinkHub 不仅收录链接，更通过社区维护的标签体系与简要说明，帮助用户在数秒内判断目标站点的相关性与专业度，避免无效检索与信息过载。

## 功能概览

- **结构化资源元数据管理**：每个收录站点均附带主题标签、更新频率、目标受众等结构化字段，便于程序化处理与前端展示。
- **自动化健康检查机制**：每日定时对所有收录链接执行 HTTP 可达性探测，并记录历史状态，确保列表实时有效。
- **多维度分类导航**：按技术领域（如工业控制、开发者工具）、内容类型（如政策库、社区论坛）及运营主体进行交叉索引。
- **社区驱动的增删流程**：支持 GitHub Pull Request 提交新资源或报告失效链接，经维护者审核后合并。
- **轻量级静态站点生成**：基于 Markdown 与 YAML 配置自动生成可部署的静态页面，无需后端依赖。
- **API 兼容导出格式**：提供 JSON 与 OPML 格式导出，便于集成至其他工具链（如 RSS 阅读器、内部知识库）。
- **本地预览与调试支持**：内置开发服务器，允许贡献者在提交前实时预览页面效果。

## 应用场景

- 技术选型调研阶段，快速获取特定细分领域（如 CNC 控制系统）的国内主流厂商或社区入口。
- 企业合规部门需定期查阅最新地方性技术政策文件，通过聚合站点直达官方发布渠道。
- 开源项目维护者寻找潜在合作方或用户聚集地，例如发现活跃的手板加工或电子爱好者社区。
- 新入职工程师通过分类导航快速熟悉国内技术生态中的关键信息节点，缩短环境适应周期。
- 自动化脚本定期拉取资源列表，用于构建内部技术雷达或知识图谱的初始种子数据集。

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/tech-aggregators/devlinkhub.git
cd devlinkhub

# 安装依赖（推荐使用 Python 3.9+ 虚拟环境）
pip install -r requirements.txt

# 启动本地预览服务器（默认监听 http://localhost:8000）
python -m devlinkhub.serve
```

## 安装要求

| 依赖             | 必需 | 说明                                                                 |
|------------------|------|----------------------------------------------------------------------|
| Python           | 是   | 版本 >= 3.9，用于运行构建脚本与健康检查任务                          |
| pip              | 是   | 包管理器，用于安装项目依赖                                           |
| Git              | 是   | 版本控制工具，用于克隆与同步仓库                                     |
| requests         | 是   | Python 库，用于执行 HTTP 健康检查                                    |
| Markdown         | 是   | Python 库，用于将资源描述渲染为 HTML                                 |
| Node.js (可选)   | 否   | 仅当需构建高级前端组件时使用，基础功能无需                           |

## 文档导航

| 层面       | 目录                     | 回答的问题                                                     |
|------------|--------------------------|----------------------------------------------------------------|
| 用户指南   | /docs/user-guide.md      | 如何查找特定领域的资源？如何验证链接有效性？                   |
| 贡献规范   | /docs/contributing.md    | 如何提交新资源？PR 需包含哪些字段？审核标准是什么？            |
| 架构设计   | /docs/architecture.md    | 健康检查如何调度？元数据存储格式？静态站点生成逻辑？           |
| 部署运维   | /docs/deployment.md      | 如何部署到 GitHub Pages？如何配置定时任务？监控指标有哪些？    |

## 资源列表

### 政策与合规

- https://www.sdzhengce.com

### 工业自动化与制造

- https://www.dtyangzhi.com
- https://www.geruicnc.com

### 开发者社区与硬件原型

- https://www.shoubanchang.com
- https://www.nachula.net

## 项目结构

```
devlinkhub/
├── assets/                 # 静态资源（CSS, JS, 图标）
├── data/                   # 结构化资源元数据（YAML 格式）
│   ├── policies.yaml       # 政策类站点定义
│   ├── manufacturing.yaml  # 制造与工业类站点定义
│   └── communities.yaml    # 社区与开发者站点定义
├── docs/                   # 详细文档目录
│   ├── user-guide.md
│   ├── contributing.md
│   ├── architecture.md
│   └── deployment.md
├── scripts/                # 自动化脚本
│   ├── health_check.py     # 链接健康检查主程序
│   └── export_formats.py   # JSON/OPML 导出工具
├── templates/              # 静态站点模板（Jinja2）
├── tests/                  # 单元测试与集成测试
├── requirements.txt        # Python 依赖清单
└── README.md               # 项目主说明文件
```

## 贡献指南

1. Fork 本仓库至个人 GitHub 账户，并创建新分支（命名如 `add-resource-xxx`）。
2. 在 `data/` 目录下对应 YAML 文件中添加新资源条目，必须包含 `url`、`title`、`category`、`description` 字段。
3. 若新增类别，需同步更新 `docs/user-guide.md` 中的分类说明。
4. 提交 Pull Request，标题格式为 `[Add] 站点名称 - 类别`，并在描述中说明收录理由。
5. 维护团队将在 72 小时内完成审核，可能要求补充信息或调整分类。

## 常见问题

**Q: 收录标准是什么？是否接受商业公司官网？**  
A: 优先收录具有公共信息价值、内容持续更新且非纯营销性质的站点。商业公司官网若提供实质性技术文档、开发者 API 或行业白皮书，可酌情收录。

**Q: 发现链接失效怎么办？**  
A: 请提交 Issue 并标注 `[Broken Link]`，或直接发起 PR 将对应条目的 `status` 字段改为 `deprecated` 并注明原因。

## 许可证

本项目采用 MIT 许可证。

Copyright (c) 2026 DevLinkHub Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

> 外链数量: 5 | 生成时间: 2026-05-28 18:54:35
