# 🏢 DataCenter Architect (DC-Sizer)

> **新一代数据中心基础设施规划、2D平面布局与智能选型系统**  
> 一键根据机房尺寸与算力密度，自动推导生成全专业工程配置（风火水电、动环、安防、PDU）与造价分析。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Vue 3](https://img.shields.io/badge/Vue-3.x-emerald.svg)](https://vuejs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.x-38bdf8.svg)](https://tailwindcss.com/)
[![Standard: GB50174](https://img.shields.io/badge/Standard-GB%2050174%20%2F%20TIA--942-orange.svg)](#)

---

## ✨ 核心特性

- 📐 **2D 平面自动排布引擎**：基于 HTML5 Canvas，根据长宽与建设等级自动划分白区/黑区，实时渲染机柜阵列、冷通道封闭与动力设备。
- ❄️ **AI 高密液冷自适应**：支持 3kW~40kW+ 算力密度调节。超过 15kW 自动切入“冷板式液冷 + CDU + 行间辅助制冷”模式。
- 🏗️ **结构安全与承重校核**：内置电池组与变配电重型设备荷载算法，超出建筑设计限额时自动触发加固预警。
- 📋 **全专业 EPC 级 BOM 清单**：一键生成供配电（UPS/电池/PDU）、暖通空调、机柜冷通道、动环监控、安防门禁、消防灭火设备清单，支持导出 CSV。
- 💰 **TCO / CAPEX / OPEX 财务模型**：结合区域气候仿真 PUE，自动核算初期投资概算、年化电费与投资回报周期（Payback Period）。

---

## 🚀 在线体验 (Demo)

部署在 GitHub Pages 上的免安装即用地址：  
👉 **[https://manbuyundian.github.io/datacenter-architect/](https://manbuyundian.github.io/datacenter-architect/)** *(开启 GitHub Pages 后生效)*

---

## 🛠️ 本地运行与开发

本系统为零构建依赖（Zero-Build）架构，开箱即用：

```bash
# 1. 克隆代码
git clone https://github.com/manbuyundian/datacenter-architect.git

# 2. 进入目录并用任意浏览器打开 index.html 即可
cd datacenter-architect
open index.html # 或在 Windows 上双击 index.html"# datacenter-architect" 
