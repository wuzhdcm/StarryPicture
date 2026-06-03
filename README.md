# StarryPicture 智能协同云图库

StarryPicture 是一个基于 Spring Boot + Vue 3 的智能协同云图库平台，支持图片上传、检索、审核、空间管理、用量分析、AI 扩图和多人实时协同编辑等能力。

## 功能特性

- 用户体系：用户注册、登录、权限校验、管理员管理用户
- 公共图库：图片上传、图片列表、图片详情、图片审核、图片管理
- 私有空间：个人空间创建、空间图片管理、空间容量控制
- 团队空间：空间成员管理、成员角色和权限控制
- 图片检索：按关键词、分类、标签、颜色、以图搜图等方式检索
- 图片编辑：图片裁剪、批量编辑、AI 扩图任务创建和查询
- 实时协作：基于 WebSocket 的多人图片编辑协同
- 数据分析：空间用量、图片分类、标签、大小、用户上传行为等分析
- 性能优化：Redis + Caffeine 多级缓存、Disruptor 队列、ShardingSphere 动态分表
- 对象存储：集成腾讯云 COS 管理图片文件

## 技术栈

### 后端

- Java 8
- Spring Boot 2.7.6
- MyBatis-Plus
- MySQL
- Redis
- Spring Session
- Sa-Token
- ShardingSphere
- WebSocket
- Disruptor
- Caffeine
- Knife4j
- 腾讯云 COS
- 阿里云 AI

### 前端

- Vue 3
- TypeScript
- Vite
- Ant Design Vue
- Vue Router
- Pinia
- Axios
- ECharts
- vue-cropper
- OpenAPI 代码生成

## 项目结构

```text
.
├── picture-backend/   # Spring Boot 后端
├── picture-frontend/  # Vue 3 前端
└── README.md          # 项目说明
```

## 环境要求

- JDK 8+
- Maven 3.6+
- Node.js 18+
- MySQL 8.x
- Redis 6+

## 本地启动

### 1. 初始化数据库

创建数据库：

```sql
CREATE DATABASE yu_picture DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

导入建表脚本：

```text
picture-backend/sql/create_table.sql
```

### 2. 修改后端配置

编辑后端配置文件：

```text
picture-backend/src/main/resources/application.yml
```

需要根据本地环境修改：

- MySQL 地址、用户名、密码
- Redis 地址和端口
- 腾讯云 COS 的 `host`、`secretId`、`secretKey`、`region`、`bucket`
- 阿里云 AI 的 `apiKey`

注意：不要把真实密钥提交到公开仓库，建议使用环境变量、私有配置文件或部署平台密钥管理。

### 3. 启动后端

```bash
cd picture-backend
mvn spring-boot:run
```

默认接口地址：

```text
http://localhost:8123/api
```

Knife4j 接口文档地址通常为：

```text
http://localhost:8123/api/doc.html
```

### 4. 启动前端

```bash
cd picture-frontend
npm install
npm run dev
```

前端默认运行在：

```text
http://localhost:5173
```

## 前端常用命令

```bash
npm run dev          # 本地开发
npm run build        # 类型检查并构建
npm run pure-build   # 仅构建
npm run lint         # ESLint 修复
npm run format       # Prettier 格式化
npm run openapi      # 根据接口文档生成前端 API 代码
```

## 后端常用命令

```bash
mvn spring-boot:run  # 启动项目
mvn test             # 运行测试
mvn package          # 打包
```

## 核心模块说明

- `controller`：接口入口，处理用户、图片、空间、空间成员、空间分析等请求
- `service`：业务逻辑，包括用户服务、图片服务、空间服务、分析服务
- `manager`：通用能力封装，包括 COS、文件上传、权限、WebSocket、分片等
- `model`：实体、请求 DTO、返回 VO 和枚举
- `mapper`：MyBatis-Plus 数据访问层
- `api`：第三方 API 接入，包括图片搜索和 AI 扩图
- `config`：跨域、JSON、MyBatis、COS、WebSocket 等配置

## 部署建议

- 前端执行 `npm run build` 后，将 `dist` 目录部署到 Nginx 或静态资源服务
- 后端执行 `mvn package` 后，部署生成的 Jar 包
- 生产环境建议关闭 SQL 日志输出
- 敏感配置建议通过环境变量或配置中心注入
- 图片文件建议统一存储到对象存储服务
- Redis、MySQL、对象存储和 AI 服务需要提前完成生产环境配置

## 注意事项

- 当前项目依赖 MySQL、Redis、COS 和阿里云 AI，未配置时部分功能无法正常使用
- 公开仓库中不要提交真实数据库密码、对象存储密钥和 AI Key
- 使用 OpenAPI 生成前端接口代码前，需要保证后端接口文档服务已启动
- 团队空间协同编辑依赖 WebSocket，部署时需要确认代理服务器支持 WebSocket 转发
