<!--
  ════════════════════════════════════════════════════════
  稼穑哨 — 农产品滞销实时预警系统
  Agricultural Product Surplus Early Warning System
  ════════════════════════════════════════════════════════
-->

<p align="center">
  <img src="https://img.shields.io/badge/版本-v2.1-blue" alt="版本">
  <img src="https://img.shields.io/badge/许可-MIT-green" alt="许可">
  <img src="https://img.shields.io/badge/Python-3.9+-orange" alt="Python">
  <img src="https://img.shields.io/badge/状态-可运行-brightgreen" alt="状态">
</p>

<h1 align="center">🌾 稼穑哨</h1>
<h3 align="center">农产品滞销实时预警系统</h3>
<h4 align="center">让每一份耕耘都不被辜负</h4>

<br>

> **稼穑**（jià sè），出自《诗经·魏风·伐檀》："不稼不穑，胡取禾三百廛兮？"
> 春耕曰稼，秋收曰穑。稼穑哨，即为春耕秋收站岗放哨。

---

## 🖥️ 大屏预览

<!-- TODO: 替换为实际截图 -->
<!-- ![大屏截图](docs/screenshot.png) -->
<!-- ![Demo GIF](docs/demo.gif) -->

运行后访问 **http://localhost:5000** 即可看到：

| 风险地图 | KPI 面板 | 预警列表 | 趋势图表 |
|---------|---------|---------|---------|
| 🗺️ ECharts 中国地图，颜色标识风险等级 | 📊 预警总数 / 红色预警 / ML增强 | 📋 TOP 8 预警详情 | 📈 60日真实价格趋势 / 等级分布饼图 |

---

## 🚀 快速开始

### 方式一：一键运行（推荐）

**Windows：**
```bash
双击 run_all.bat
```

**Mac / Linux：**
```bash
sh run_all.sh
```

浏览器自动打开 → http://localhost:5000

### 方式二：手动运行

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 生成模拟数据
python scripts/generate_mock_data.py

# 3. 启动服务
python app.py

# 4. 浏览器访问 http://localhost:5000
```

### 方式三：Docker 部署

```bash
docker compose up -d
# 等待后台数据流水线完成（约 30-60s）
# 访问 http://localhost:5000
```

> ⚠️ 首次启动会自动运行数据流水线（采集 → ML训练 → 预警生成），
> 大屏会显示 "loading" 状态，等待 30-60 秒后刷新页面即可。

---

## ✨ 核心功能

### 📊 四维预警引擎

| 维度 | 满分 | 数据源 | 说明 |
|------|------|--------|------|
| 💰 价格 | 40 | 农业农村部周报 / 用户上传CSV + LSTM预测 | 连续跌价天数、低于30日均线幅度 |
| 🚚 物流 | 25 | 高德地图API | 当前物流时间 vs 历史均值 |
| 🌤️ 天气 | 20 | 心知天气API | 红/橙/黄/蓝四级预警 |
| 👥 社交 | 15 | 农户求助信号 | 求助数量+孤立森林异常检测 |

### 📤 上传自己的数据

**上传 CSV 文件即可得到实时预警分析：**

```csv
province,product,date,avg_price
Shandong,Cucumber,2026-07-01,2.50
Shandong,Cucumber,2026-07-02,2.30
...
```

- 支持自定义省份、品种、日期
- 自动重新训练 ML 模型（需 ≥90 天数据）
- 上传完成后自动跳转到大屏查看结果
- 访问 `/upload` 或点击大屏右上角「📤 上传数据」

### 🤖 AI 增强

- **LSTM 价格预测**：基于你的数据训练，预测未来 7 天价格走势，跌幅 >15% 追加警报
- **孤立森林异常检测**：识别多因子异常组合（价格+物流+天气+社交）
- **可解释评分**：每一分都可溯源到具体原因，非黑箱

### 🎨 可视化大屏

- 🗺️ 中国风险地图（ECharts）
- 📊 KPI 面板（预警总数 / 红色预警 / ML增强）
- 📋 预警列表（TOP 8，可点击筛选省份）
- 📈 60日真实价格趋势线图（按省份+品种分开展示）/ 等级分布饼图
- 🌙 暗色主题，响应式布局

---

## 📖 详细文档

项目详细文档请见 [SKILLS.md](SKILLS.md)，涵盖：

- [x] 命名典故与项目背景
- [x] 四维评分算法详解
- [x] 完整 API 参考（含 JSON 示例）
- [x] 架构设计与数据流
- [x] 支持用户上传数据自定义分析
- [x] 配置文件说明
- [x] 开发路线图

---

## 🧪 运行测试

```bash
# 运行所有测试（40 个测试用例）
pytest tests/ -v

# 仅运行 API 集成测试
pytest tests/test_api.py -v

# 仅运行评分算法测试
pytest tests/test_risk_model.py -v
```

---

## 🏗️ 项目结构

```
jiashe_shao/
├── app.py                  # Flask 主程序（API + 调度 + 上传）
├── config/
│   └── config.yaml         # 全局配置（省份、品种、阈值）
├── scripts/
│   ├── collect_data.py     # 数据采集（API → 模拟降级）
│   ├── ml_model.py         # LSTM 价格预测 + 孤立森林异常检测
│   └── run_model.py        # 四维评分引擎
├── dashboard/              # ECharts 大屏
│   ├── templates/
│   │   ├── dashboard.html  # 主大屏
│   │   ├── region_detail.html  # 省份详情页
│   │   └── upload.html     # 数据上传页
│   ├── static/
│   │   ├── dashboard.js
│   │   ├── dashboard.css
│   │   ├── demo_warnings.json
│   │   └── echarts.min.js
├── utils/                  # 工具（配置加载、日志）
├── tests/                  # 40 个测试用例
├── Dockerfile              # Docker 构建
├── docker-compose.yml      # Docker 编排
└── LICENSE                 # MIT 许可
```

---

## 🔧 配置说明

编辑 `config/config.yaml` 可自定义：

- **监测省份与品种**：`monitoring.provinces` / `monitoring.products`
- **预警阈值**：`alert_levels`（红/橙/黄/绿）
- **ML 模型参数**：`ml.lstm` / `ml.isolation_forest`
- **API 密钥**：`api.seniverse.key` / `api.amap.key`（可选，留空自动使用模拟数据）
- **数据更新间隔**：`update.interval_hours`（默认 6 小时）

---

## 🤝 参与贡献

欢迎一切形式的贡献 — 新数据源、更多品种、改进的 ML 模型、更好的前端。

见 [SKILLS.md](SKILLS.md#参与贡献) 的贡献指南。

---

## 📜 License

MIT © 2026 稼穑哨

*"不稼不穑，胡取禾三百廛兮？" — 愿每一份耕耘都不被辜负。*