# 企业级插装阀资料管理平台

一个面向企业内部的中文化平台，用于管理插装阀产品资料（PDF），并提供角色权限与客户管理能力。

## 核心能力

- **中文界面**：系统页面、提示语全部中文。
- **PDF 管理**：管理员可上传/删除，全部登录用户可下载和在线预览。
- **权限区分**：
  - 管理员：资料上传/删除、客户新增/编辑/删除。
  - 普通用户：资料查看/预览/下载、客户查看。
- **客户管理**：含基础客户档案（可后续扩展更多字段和业务流程）。
- **可云端部署**：提供 Docker 部署方式，可直接在云服务器运行。

## 快速启动（本地）

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python run.py
```

访问：`http://localhost:8000`

默认管理员账号来自 `.env`：
- 用户名：`admin`
- 密码：`Admin@123`

## Docker 启动

```bash
docker build -t valve-doc-platform .
docker run -d --name valve-doc-platform \
  -p 8000:8000 \
  -v $(pwd)/data:/app/data \
  --env-file .env \
  valve-doc-platform
```

## 文档

- 需求分析文档：`docs/01-需求分析文档.md`
- 体系架构设计文档：`docs/02-体系架构设计文档.md`
- 应用部署文档：`docs/03-应用部署文档.md`
