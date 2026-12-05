[README.md](https://github.com/user-attachments/files/34518937/README.md)
# personalized-intelligent-agent-manager


<p align="center">
  <strong>面向计算机课程的 AI 学习与认知诊断平台</strong><br>
  结合在线练习、知识图谱、学习分析与大语言模型辅助出题
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-3-000000?logo=flask&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white">
</p>

---

## 🎓 项目简介

智能教育学习系统是一个面向大学计算机课程的学习平台。学生可以浏览课程、完成练习并查看知识掌握情况；教师可以管理课程与题库、分析学习数据，并借助大语言模型从教材内容生成知识点和题目。

- 采用前后端分离式的React+Flask架构，基于 RESTful API 完成前后端通信，搭建面向高校计算机课程的在线学习平台，支持学生在线答题、教师题库与课程管理。
- 基于 LangChain 实现 ReAct Agent，封装知识点抽取、习题生成、Q 矩阵标注、结果校验工具；对接 DeepSeek-OCR（内置 SAM+CLIP+MoE），识别扫描教材、图片习题，自动构建题库，降低教师人工标注成本。
- 实现 IRT 与 NCDM 双认知诊断方案：轻量化 IRT 应对答题数据少的冷启动场景；基于 Q 矩阵构建带 PosLinear 单调性约束的 NCDM 神经网络模型，根据答题日志训练，输出细粒度知识点掌握度。
- 结合知识点依赖关系构建知识图谱，依据诊断结果自适应推送习题；使用 ECharts 实现雷达图等可视化诊断报告，方便教师掌握学生薄弱点。
- 设计题目质量评估机制，前置 Agent 校验内容合法性，学生作答后统计难度系数、区分度与 IRT 参数，筛选高质量习题，保障认知诊断可靠性。

## ✨ 功能特色

- 📚 **课程与练习**：浏览课程和知识点，完成单选题、多选题练习并查看答题记录。
- 🧠 **认知诊断**：根据答题数据评估知识点掌握情况，支持 IRT 和 NCDM。
- 🕸️ **知识图谱**：可视化展示课程知识点及其前置关系。
- 🎯 **个性化推荐**：结合薄弱知识点推荐相关练习。
- 👩‍🏫 **教师工作台**：提供题库、学生、班级学情和薄弱知识点分析功能。
- 🤖 **AI 辅助出题**：解析上传的教材文档，调用配置的大语言模型生成知识点与题目。

## 🧰 技术栈

| 部分 | 技术 |
| --- | --- |
| 前端 | React 18、TypeScript、Vite、Ant Design、ECharts、Axios |
| 后端 | Python、Flask、Flask-SQLAlchemy |
| 关系数据库 | SQLite（默认）或 MySQL |
| 图数据库 | Neo4j（知识图谱相关功能） |
| 诊断模型 | IRT、PyTorch NCDM |
| 大语言模型 | OpenAI 兼容接口（项目文档示例为通义千问） |

## 🏗️ 项目结构

```text
AiedPlatform-main/
├── backend/
│   ├── app.py                 # Flask API 入口
│   ├── models.py              # 数据模型
│   ├── routes/                # 路由模块
│   ├── services/              # AI、诊断、推荐、知识图谱等服务
│   ├── models/                # NCDM 模型文件
│   └── requirements.txt       # Python 依赖
├── frontend/
│   ├── src/
│   │   ├── pages/             # 学生端与教师端页面
│   │   ├── services/api.ts    # 前端 API 调用
│   │   └── layouts/           # 页面布局
│   ├── package.json
│   └── vite.config.ts
├── 示例文档-数据结构.md
└── 项目技术讲解文档.md
```

## 🚀 本地运行

### 环境要求

- Python 3.10 或更高版本
- Node.js 和 npm
- 可选：MySQL、Neo4j，以及兼容 OpenAI API 的大语言模型服务






