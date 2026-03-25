# Smart Product Radar — AI 电商智能选品系统

<div align="center">

**基于全球电商平台数据的 AI 智能选品推荐引擎**

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![Ozon](https://img.shields.io/badge/Platform-Ozon-005BFF)](https://ozon.ru)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## 项目简介

Smart Product Radar 是灵翎科技研发的跨境电商智能选品系统，通过对接 Ozon 平台 API 及自研爬虫，实时抓取销量、评价、搜索热度等多维数据，结合 AI 推荐算法，精准定位各国家市场的爆款商品，帮助跨境卖家快速锁定高潜力 SKU。

## 截图预览

![Electronics Category](debug-electronics.png)
![Home & Garden Category](debug-home_garden.png)

## 核心功能

- **多品类筛选** — 覆盖电子、家居、宠物、服饰等全品类
- **多国家市场** — 重点支持俄罗斯（Ozon）市场，可扩展至其他地区
- **实时数据采集** — 对接 Ozon Performance API + 自研爬虫双通道
- **智能推荐引擎** — 基于销量趋势 × 评分 × 搜索热度的综合评分模型
- **可视化看板** — 品类 + 国家双维度交叉分析图表
- **数据导出** — 支持推荐结果导出，对接运营系统

## 技术架构

```
数据采集层          分析处理层           展示层
Ozon API      →   推荐算法引擎    →   React Dashboard
自研爬虫       →   多维度评分      →   数据可视化
多平台适配     →   结果缓存        →   导出功能
```

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Node.js · Express.js |
| 前端 | React · Webpack · CSS Modules |
| 爬虫 | Ozon Real Crawler · Ozon Performance API |
| 数据处理 | 多平台 Generator · Image Service |

## 快速开始

```bash
# 克隆项目
git clone https://github.com/MelodyFair17/smart-product-radar.git
cd smart-product-radar

# 安装依赖
npm install

# 配置 Ozon API（参考 OZON_API_SETUP.md）
cp .env.example .env

# 启动服务
npm start
```

访问 `http://localhost:3000` 打开选品看板。

## 项目结构

```
smart-product-radar/
├── crawler/           # Ozon 爬虫（普通版 + 真实数据版）
├── routes/            # API 路由（分类 / 国家 / 推荐 / 数据）
├── services/          # 图片服务 · 多平台生成器
├── utils/             # Ozon API 封装 · Performance API
├── src/               # 前端 React 组件
├── public/            # 打包产物
└── models/            # 推荐模型
```

## 开发者

灵翎科技（海南）有限公司 © 2025
