# TimeEats 餐饮智能管理系统

一个面向中小型餐饮店铺的一站式管理平台，集成销售记录、供应链管理、数据可视化和 AI 智能分析，帮助店主高效运营和科学决策。

## 功能概览

### 店铺与员工管理
- 创建 / 加入店铺，支持高德地图定位
- 员工管理与权限控制（店主 / 普通员工）
- 管理员后台（超级管理员 / 二级管理员）

### 供应链管理
- 产品与规格管理（支持多规格、价格历史追踪）
- 供应商管理
- 商品库存与采购记录

### 销售与财务
- 每日销售录入（支持 Excel 批量导入）
- 月度固定支出管理（租金、水电、人工等）
- 采购支出自动关联

### 数据分析与可视化
- 数据大屏（ECharts 图表）
- 盈亏平衡分析
- 多维度经营分析（短期 / 月度 / 年度）
- 数据导出（Excel / PDF）

### AI 智能助手
- 对话式 AI 助手（支持多模型切换：DeepSeek、GLM、Kimi、Qwen 等）
- AI 经营分析报告生成
- 采购单图片识别（OCR）
- 知识库上传与 RAG 检索
- 销量预测（基于历史数据 + LLM 修正）

### 其他
- 天气数据集成（Visual Crossing）
- 节假日与农历信息
- 操作日志审计
- JWT 认证与 Token 自动刷新

## 技术栈

| 层级 | 技术 |
|------|------|
| **前端** | Vue 3 + Vite + Element Plus + Tailwind CSS + DaisyUI + ECharts |
| **后端** | Spring Boot 4.0 + Java 21 + MyBatis-Plus |
| **数据库** | MySQL 8.0 |
| **缓存** | Redis |
| **AI 框架** | LangChain4j + SiliconFlow API（多模型） |
| **认证** | JWT (jjwt) |
| **向量存储** | Redis (RAG) |
| **地图** | 高德地图 JS API |
| **天气** | Visual Crossing API |

## 项目结构

本仓库使用 Git Submodule 管理前后端：

```
TimeEats/                       # 主仓库（当前）
├── TimeEats-Frontend/          # [子模块] 前端项目
├── TimeEats-Backend/           # [子模块] 后端项目
├── .gitmodules                 # 子模块配置
└── README.md
```

### 前端 `TimeEats-Frontend/`

```
src/
├── api/                        # API 请求封装
├── assets/                     # 静态资源
├── components/                 # 公共组件（MapPicker、AI Loading 等）
├── router/                     # Vue Router 路由配置
├── stores/                     # Pinia 状态管理
├── utils/                      # 工具函数
└── views/                      # 页面视图
    ├── auth/                   # 登录、注册
    ├── admin/                  # 管理员后台（8 个页面）
    ├── dashboard/              # 主控制台（30+ 页面）
    └── shop/                   # 创建店铺
```

### 后端 `TimeEats-Backend/`

```
src/main/java/com/timeeats/
├── ai/                         # AI 服务（RAG、Embedding、Agent）
├── config/                     # 配置类
├── controller/                 # REST 控制器（15+ 个）
├── dto/                        # 数据传输对象
├── entity/                     # 数据库实体（17 个）
├── interceptor/                # 认证拦截器
├── mapper/                     # MyBatis Mapper
├── prediction/                 # 销量预测模块（feature 分支）
├── service/                    # 业务逻辑层
└── util/                       # 工具类（JWT、BCrypt、API 客户端）
```

## 快速开始

### 环境要求

- **Java** 21+
- **Node.js** 18+
- **MySQL** 8.0
- **Redis** 6.0+（可选，用于 RAG 和缓存）
- **Maven** 3.6+

### 1. 克隆项目

```bash
# 克隆主仓库（含子模块）
git clone --recursive https://github.com/NothingButSeaweedSoup/TimeEats.git

# 或者分步克隆
git clone https://github.com/NothingButSeaweedSoup/TimeEats.git
cd TimeEats
git submodule init
git submodule update
```

### 2. 数据库准备

```sql
CREATE DATABASE time_eats CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

> 表结构由 MyBatis-Plus 自动创建，无需手动建表。

### 3. 后端配置与启动

```bash
cd TimeEats-Backend
```

创建配置文件 `src/main/resources/application-dev.yml`（覆盖默认配置）：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/time_eats?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8&allowPublicKeyRetrieval=true
    username: root
    password: 你的数据库密码

server:
  port: 8081
```

在 `application.yml` 中配置第三方 API Key：

```yaml
ai:
  siliconflow:
    api-key: 你的硅基流动APIKey

langchain4j:
  open-ai:
    chat-model:
      api-key: 你的DeepSeek APIKey
    embedding-model:
      api-key: 你的硅基流动APIKey

visualcrossing:
  api-key: 你的Visual Crossing APIKey

amap:
  web-service-key: 你的高德地图Key
```

启动后端：

```bash
mvn clean compile -DskipTests
mvn spring-boot:run -DskipTests
# 运行在 http://localhost:8081
```

### 4. 前端配置与启动

```bash
cd TimeEats-Frontend
npm install
```

创建 `.env` 文件（可选，用于高德地图）：

```env
VITE_AMAP_KEY=你的高德地图JS API Key
VITE_AMAP_SECRET=你的高德地图安全密钥
```

启动前端：

```bash
npm run dev
# 运行在 http://localhost:5173
```

### 5. 首次登录

后端首次启动时会自动创建默认超级管理员：

- 手机号：`13900000001`
- 密码：`admin123`

> ⚠️ 请登录后立即修改密码。

## 页面功能一览

| 模块 | 页面 | 说明 |
|------|------|------|
| **首页** | Dashboard Home | 店铺概览、今日天气 |
| **销售** | DailySalesRecord | 每日销售录入 |
| | DailySalesList / History | 销售记录查询 |
| **财务** | MonthlyExpenseRecord | 月度支出录入 |
| | BreakevenAnalysis | 盈亏平衡分析 |
| **产品** | ProductManagement | 产品与规格管理 |
| | AddProduct | 新增产品 |
| **供应链** | Suppliers | 供应商管理 |
| | GoodsSupply | 商品库存 |
| | ProcurementRecords | 采购记录 |
| **分析** | DataAnalysis | AI 经营分析（短期/月度/年度） |
| | DataVisualization | 数据大屏图表 |
| **AI** | SmartAssistant | AI 智能对话助手 |
| | KnowledgeBase | 知识库管理 |
| **导出** | ExportDailySales / ExportProducts / ... | Excel / PDF 数据导出 |
| **设置** | ShopInfo / ShopInfoUpdate | 店铺信息管理 |
| | EmployeeManagement | 员工管理 |
| | AccountProfile / Password | 个人信息与密码修改 |
| **管理后台** | AdminDashboard | 管理员总览 |
| | AdminUsers / AdminShops | 用户与店铺管理 |
| | OperationLog | 操作日志审计 |

## API 接口

后端提供完整的 RESTful API，主要模块：

| 模块 | 前缀 | 说明 |
|------|------|------|
| 认证 | `/api/auth/` | 登录、注册、Token 刷新 |
| 管理员认证 | `/api/admin/auth/` | 管理员登录 |
| 店铺 | `/api/shops/` | CRUD、位置管理 |
| 产品 | `/api/shops/{id}/products/` | 产品与规格 |
| 供应商 | `/api/shops/{id}/suppliers/` | 供应商 CRUD |
| 采购 | `/api/shops/{id}/purchases/` | 采购记录 |
| 日销售 | `/api/shops/{id}/daily-sales/` | 销售录入与查询 |
| 月支出 | `/api/shops/{id}/monthly-expenses/` | 固定支出管理 |
| 分析 | `/api/shops/{id}/analysis/` | AI 分析（异步提交 + 轮询） |
| AI 对话 | `/api/ai/chat/` | 智能助手 |
| 知识库 | `/api/shops/{id}/knowledge-base/` | RAG 知识库 |
| 天气 | `/api/weather/` | 天气查询 |
| 导出 | `/api/shops/{id}/export/` | Excel 导出 |

> 完整 API 文档见后端 `API-Document.md`

## 配置说明

### 第三方 API

| 服务 | 用途 | 获取地址 |
|------|------|----------|
| SiliconFlow | AI 模型调用（文本/视觉/Embedding） | https://cloud.siliconflow.cn |
| DeepSeek | AI 对话模型 | https://platform.deepseek.com |
| Visual Crossing | 天气数据 | https://www.visualcrossing.com |
| 高德地图 | 店铺定位、地图选点 | https://console.amap.com |
| 聚合数据 | 农历信息（可选） | https://www.juhe.cn |

### 多模型切换

前端 AI 助手支持在对话中切换不同模型，后端 `application.yml` 中 `ai.chat.models` 配置可用模型列表。

## 分支说明

### `master` — 稳定版

包含上述所有核心功能，适合日常使用。

### `feature/prediction-fixes` — 销量预测实验版

在 master 基础上新增了 **销量预测模块**，使用 XGBoost 基线模型 + LLM 修正系数的混合预测方案。

**新增功能：**

- **单日预测**：预测指定日期的销售额，附带前 14 天历史数据
- **7 日批量预测**：一次性预测未来 7 天的销售趋势
- **实际销售额录入**：记录真实销售数据，用于计算预测偏差（MAE / MAPE）
- **LLM 修正**：通过 RAG 检索当地事件（节日、习俗、商圈活动等），由 LLM 生成修正系数（范围 -0.5 ~ +0.5），叠加到 XGBoost 基线预测上
- **自动训练**：每周一凌晨 3 点自动重训模型（可配置）
- **预测缓存**：预测结果和 LLM 修正结果均有缓存，避免重复计算

**新增 API：**

| 端点 | 方法 | 说明 |
|------|------|------|
| `/api/shops/{id}/prediction/single` | POST | 单日预测 |
| `/api/shops/{id}/prediction/batch` | POST | 7 日批量预测 |
| `/api/shops/{id}/prediction/history` | GET | 历史预测记录 |
| `/api/shops/{id}/prediction/actual` | POST | 录入实际销售额 |

**预测流程：**

```
历史销售数据 → XGBoost 基线预测
                     ↓
RAG 检索当地事件 → LLM 生成修正系数 (-0.5 ~ +0.5)
                     ↓
最终预测 = 基线 × (1 + 修正系数)
```

**使用方式：**

```bash
git checkout feature/prediction-fixes
```

**配置项（application.yml）：**

```yaml
prediction:
  enabled: true
  model:
    storage-path: ./files/prediction-models
    training-window-days: 365
    auto-retrain-cron: "0 0 3 * * MON"
  features:
    lag-days: [1, 2, 3, 7, 14, 30]
    rolling-windows: [7, 14, 30]
  correction:
    llm-coeff-min: -0.5
    llm-coeff-max: 0.5
    llm-model: fast
    cache-ttl: 1h
  cache:
    prediction-ttl: 30m
```

> ⚠️ 该分支为实验性功能，预测精度取决于历史数据量和知识库内容的丰富程度。

## 许可证

MIT
