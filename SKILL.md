# 稼穑哨 — 农产品滞销实时预警系统

| 徽章 | |
|------|------|
| 📦 版本 | v2.1 |
| 📜 许可 | MIT |
| 🐍 Python | 3.9+ |
| ✅ 状态 | 可运行 |
| 🧠 ML后端 | PyTorch + scikit-learn |
| 📊 前端 | ECharts 5 大屏 |
| 🧪 测试用例 | 40 个 |

> **稼穑**（jià sè），出自《诗经·魏风·伐檀》："不稼不穑，胡取禾三百廛兮？" — 春耕曰稼，秋收曰穑。  
> 稼穑哨，即为春耕秋收站岗放哨，守护农民一年的辛劳不被滞销吞噬。

---

## 一句话介绍

一个融合**价格、天气、物流、舆情**四维数据，结合**可解释规则引擎与机器学习**，为农户和基层干部提供**可行动滞销预警**的开源工具。

---

## 它能解决什么问题

| 痛点 | 具体表现 | 稼穑哨的做法 |
|------|---------|-------------|
| 📉 **信息不对称** | 农户不知道市场价格走势，盲目跟风种植，集中上市砸价 | 基于农业农村部周报，监测价格连续下跌天数与偏离幅度 |
| 🔗 **供应链断裂** | 极端天气或物流中断导致"想卖运不出"，产地积压 | 调用心知天气 / 高德地图 API，计算物流时效偏离度 |
| 📊 **市场失灵** | 小农户面对大市场没有议价能力，中间商压价 | 识别价格持续低于 30 日均线 20%+ 的品种 |
| 🛡️ **抗风险弱** | 绝大多数产区缺乏任何数字预警工具，滞销发生后才被动应对 | 四级预警（红/橙/黄/绿）+ 具体原因 + 行动建议，产前预警 |

---

## 核心亮点

### 1. 🌾 民生温度
不止跑数据，更关注人的困境。基于真实滞销新闻构建**脱敏仿真实例库**，让预警模型能识别"数字化求助沉默区" — 那些不上网、不打字的农民的困境。

### 2. 🔍 可解释 AI
不是黑箱：
- **规则引擎**（40+25+20+15 四维评分），每一分都可溯源到具体原因
- **LSTM 价格预测**，输出"预计 7 天再跌 X%" 而非简单分数
- **孤立森林异常检测**，标记异常波动组合
- 前端大屏直接展示扣分原因（"价格 8 天连跌 63.1%"、"物流 1.9x 正常时间"）

### 3. 🚀 零门槛体验
- **无需任何 API Key**，开箱即用
- 双击 `run_all.bat`（Windows）或 `sh run_all.sh`（Mac/Linux）
- 自动完成：**模拟数据 → 数据采集 → ML 训练 → 预警生成 → 打开浏览器**
- 纯前端演示数据兜底，服务器宕机也有大屏展示

### 4. ☀️ 阳光数据策略
| 数据 | 来源 | 合规 |
|------|------|------|
| 农产品价格 | 农业农村部官网周报（公开发布） | ✅ 政府公开数据 |
| 天气预警 | 心知天气 API（免费套餐） | ✅ 授权调用 |
| 物流时效 | 高德地图开放 API | ✅ 授权调用 |
| 农户求助 | 脱敏仿真实例（基于公开新闻报道） | ✅ 无真实个人信息 |

### 5. 🔄 预警闭环
```
风险识别（价格/物流/天气/舆情）
     ↓
分级预警（绿/黄/橙/红）
     ↓
原因解释（可溯源的因子拆解）
     ↓
行动建议（可操作的应对提示，如"寻找电商渠道"）
     ↓
[预留接口] 农业保险触发 / 扶贫对接
```

---

## 快速开始（5 分钟）

### 方式一：零配置体验（推荐）

```bash
# 1. 确保 Python 3.9+ 已安装
# 2. 在项目根目录执行：

# Windows:
run_all.bat

# Mac / Linux:
sh run_all.sh

# 3. 浏览器自动打开 → http://localhost:5000
```

### 方式二：分步启动

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 生成模拟数据（数据日期自动设置为当前日期前 60 天）
python scripts/generate_mock_data.py

# 3. 启动 Flask 服务（自动运行数据流水线 + ML 训练）
python app.py

# 4. 打开浏览器访问
http://localhost:5000
```

### 方式三：使用 API

```bash
# 预警总览
curl http://localhost:5000/api/dashboard_data

# 省份详情
curl http://localhost:5000/api/region_detail/山东

# 系统配置（含映射表）
curl http://localhost:5000/api/config
```

---

## 系统架构

```
┌────────────────────────────────────────────────────────────┐
│                    单人预警大屏 (ECharts 5)                  │
│  风险地图 │ KPI 面板 │ 预警列表 │ 价格趋势 │ 预警分布        │
└──────────────────────────┬─────────────────────────────────┘
                           │ HTTP / API
┌──────────────────────────▼─────────────────────────────────┐
│                    Flask 后端 (app.py)                       │
│  /api/dashboard_data  /api/region_detail/<name>  /api/config│
└──────────┬──────────────┬──────────────┬────────────────────┘
           │              │              │
           ▼              ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌────────────────┐
│  规则引擎     │ │ LSTM 价格预测 │ │ Isolation      │
│  (四维评分)   │ │ (PyTorch)    │ │ Forest 异常检测 │
│  run_model.py │ │ ml_model.py  │ │ (sklearn)      │
└──────────────┘ └──────────────┘ └────────────────┘
           │              │              │
           ▼              ▼              ▼
┌────────────────────────────────────────────────────────────┐
│                  数据处理流水线                               │
│  collect_data.py → 清洗 → price/weather/logistics/liuyan   │
│  来源：周报JSON / Seniverse API / AMap API / 仿真实例库     │
└────────────────────────────────────────────────────────────┘
```

---

## 四维评分算法（可解释 AI）

### 评分公式

```
总分 = min(价格因子 + 物流因子 + 天气因子 + 舆情因子, 100)
```

| 维度 | 满分 | 关键触发条件 | 数据来源 |
|------|------|-------------|---------|
| 💰 **价格** | **40** | 连续下跌天数 ×3（上限21）+ 低于 30 日均线比率（上限19）+ 如有 LSTM 预测再跌 >15% 追加 10 | 周报 / 模拟 CSV |
| 🚛 **物流** | **25** | 当前时长 / 历史均值 ≥ 1.5x → 25；≥ 1.2x → 15；≥ 1.0x → 5 | 高德 API / 模拟 JSON |
| 🌦️ **天气** | **20** | 红色预警 20 / 橙色 15 / 黄色 10 / 蓝色 5 | 心知天气 API / 模拟 JSON |
| 🗣️ **舆情** | **15** | 近 7 天求助 ≥ 5 条 → 15；≥ 3 条 → 10；≥ 1 条 → 5；+ 孤立森林追加 5 | 农户档案 / 留言 CSV |

### 预警等级

| 等级 | 分数区间 | 建议动作 |
|------|---------|---------|
| 🟢 **绿色** | 0-30 | 监控价格和天气变化，准备应急预案 |
| 🟡 **黄色** | 31-50 | 寻找电商渠道，联系批发商，关注物流 |
| 🟠 **橙色** | 51-70 | 启动应急销售方案，对接帮扶渠道 |
| 🔴 **红色** | 71-100 | 立即激活紧急采购和替代销售渠道，上报主管部门 |

---

## 项目结构

```
jiashe-shao/
├── app.py                     # Flask 主程序（API + 大屏 + 计划调度）
├── requirements.txt           # Python 依赖清单
├── run_all.bat                # Windows 一键启动脚本
├── run_all.sh                 # Mac/Linux 一键启动脚本
├── SKILLS.md                  # 本文件 — 项目能力包文档
├── README.md
├── config/
│   └── config.yaml            # 全局配置（省份/品种/API Key/阈值）
├── data/
│   ├── raw/                   # 原始数据（周报JSON、模拟数据CSV/JSON）
│   ├── processed/             # 清洗后的结构化数据（price/weather/logistics/liuyan）
│   └── output/                # 预警结果（warnings.json）
├── scripts/
│   ├── collect_data.py        # 数据采集器（周报 + API + 自动模拟降级 + generate_mock_data 兜底）
│   ├── generate_mock_data.py  # 模拟数据生成器（动态日期，当前日期前 60 天）
│   ├── run_model.py           # 预警引擎（四维规则评分 + ML 增强/自动回退）
│   ├── ml_model.py            # LSTM + Isolation Forest 模型
│   ├── _check_ml.py           # ML 可用性检测子进程
│   └── _load_ml_classes.py    # ML 类 pickle 加载子进程
├── models/
│   ├── lstm_price.pth         # LSTM 价格预测模型
│   └── isolation_forest.pkl   # 孤立森林异常检测模型
├── dashboard/
│   ├── templates/
│   │   ├── dashboard.html     # 预警总览大屏（ECharts 5，中国风险地图）
│   │   ├── region_detail.html # 省份详情页（独立 GeoJSON 加载，不依赖大屏注册）
│   │   └── upload.html        # 数据上传页（拖拽上传 CSV）
│   └── static/
│       ├── dashboard.css      # 暗色主题大屏样式（CSS 变量体系，响应式布局）
│       ├── dashboard.js       # 前端交互逻辑（10秒轮询，三级数据兜底）
│       ├── demo_warnings.json # 演示预警数据（API 不可用时的离线兜底）
│       └── echarts.min.js     # ECharts 5（本地托管）
├── utils/
│   ├── config_loader.py       # YAML 配置加载（带缓存和热重载）
│   └── logger.py              # 统一日志（控制台 + 按天轮转，保留 30 天）
├── tests/
│   ├── test_risk_model.py     # 风险模型单元测试（27 个用例，含边界/极端/空数据场景）
│   └── test_api.py            # API 集成测试（13 个用例，含 404/loading 状态验证）
├── logs/                      # 运行日志（自动生成，保留 30 天）
├── Dockerfile                 # Docker 构建（多阶段构建，移除冗余 gcc）
├── docker-compose.yml         # Docker 编排（数据/配置卷挂载，2G 内存限制）
└── LICENSE                    # MIT 许可
```

---

## 配置说明

主要配置文件 `config/config.yaml`：

```yaml
# 监测区域
monitoring:
  provinces: [Shandong, Henan, Hebei]
  products: [Cabbage, Tomato, Cucumber]

# 预警阈值
alert_levels:
  green:  {min: 0,  max: 30}
  yellow: {min: 31, max: 50}
  orange: {min: 51, max: 70}
  red:    {min: 71, max: 100}

# ML 模型
ml:
  use_ml: true
  isolation_forest: {contamination: 0.1, n_estimators: 100}
  lstm: {seq_length: 30, hidden_size: 64, num_layers: 2, epochs: 100}

# 更新
update:
  interval_hours: 6     # 自动流水线间隔
  retention_days: 365   # 数据保留
```

> **提示**：`api.qweather.key` 和 `api.amap.key` 为可选项，留空自动使用模拟数据。

---

## API 参考

### GET / — 大屏页面
返回预警总览 HTML 页面。

### GET /api/dashboard_data — 预警总览 JSON
```json
{
  "status": "ok",
  "summary": { "total": 9, "red": 1, "orange": 1, "yellow": 3, "green": 4 },
  "warnings": [
    { "province": "山东", "product": "黄瓜", "total_score": 80,
      "level_color": "red", "signal_source": "rule+ml",
      "reason": "Price dropped 8 days straight (63.1% total); ..." }
  ],
  "price_trend": { "大白菜": [ { "date": "2025-06-01", "price": 1.58 } ] },
  "map_data": [ { "name": "山东", "value": 80, "level": "red" } ]
}
```

### GET /api/region_detail/<省份名> — 省份详情
支持中文或英文省份名。

### GET /api/config — 系统配置
返回省份 / 品种映射表、预警等级中英文对照。

---

## 开发路线图

| 阶段 | 功能 | 状态 |
|------|------|------|
| **Phase 1** 数据采集 | 周报解析 + API 采集 + 模拟降级 | ✅ 完成 |
| **Phase 2** 规则引擎 | 四维评分 + 四级预警 + 原因解释 | ✅ 完成 |
| **Phase 3** ML 增强 | LSTM 价格预测 + 孤立森林异常检测 | ✅ 完成 |
| **Phase 4** 可视化大屏 | 风险地图 + KPI 面板 + 趋势图表 | ✅ 完成 |
| **Phase 5** | 增强功能 | 更多省份/品种支持，本地化部署优化 | ✅ 完成 |
| **Phase 6** | 数据新鲜度 & 稳定性 | 动态日期、流水线超时/锁保护、独立地图加载 | ✅ 完成 |

### 下一阶段可能的扩展方向

- **保险对接**：达到橙色/红色预警自动触发保险通知
- **扶贫接口**：对接政府采购与扶贫平台，滞销即对接采购
- **移动端适配**：简化版预警推送（短信 / 微信小程序）
- **多模态扩展**：接入卫星遥感图像（种植面积估算）、短视频评论情感分析
- **因果推断**：从"评分"升级为"如果怎么做，滞销概率降低多少"的反事实推演

---

## 参与贡献

欢迎一切形式的贡献 — 新数据源接入、更多农产品品种、改进的 ML 模型、更好的前端可视化。

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/amazing`)
3. 提交修改 (`git commit -m 'feat: 添加...'`)
4. 推送到分支 (`git push origin feature/amazing`)
5. 提交 Pull Request

---

## License

MIT © 2026 稼穑哨

*"不稼不穑，胡取禾三百廛兮？" — 愿每一份耕耘都不被辜负。*