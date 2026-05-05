# 产品方案库 · Product Portfolio

> 校园生活赛道系列产品方案的统一入口 · 每个项目独立成册，互为生态。

## 🌐 在线浏览

**主入口**：

```
https://panhongwei-cloud.github.io/pangguai-product-docs/
```

打开就是产品方案库总览页，点击卡片进入对应项目。

---

## 📚 项目列表

### 🐧 [胖乖省钱宝](./pangguai/) · 大学生 AI 助理（OpenClaw Agent）

> 替学生**省时间 / 省金钱 / 赚零花**。OpenClaw Agent 跨 App 自动领券 / 抢课 / 办卡，办卡转化率 8× 行业基准。

- **阶段**：概念期 · 待启动 MVP
- **融资**：¥1500w 天使轮
- **资料**：7 份（PRD / 6 屏原型 / MVP 三屏 / 旅程图 / 竞品定位 / BMC / Pitch）
- **入口**：[pangguai/](./pangguai/)

### 🐱 [馋猫星球](./chanmao/) · 校园零食楼长创业平台

> 晚上想吃零食？**5 分钟送到床边**。同栋楼大学生楼长直送，美团进不了的最后 100 米。

- **阶段**：已上线运营（v1.0 → v3.0 待评审）
- **覆盖**：杭州 200+ 宿舍楼
- **资料**：PRD v3.0 + 飞书秒搭交互原型
- **入口**：[chanmao/](./chanmao/)

---

## 🛠 工作流

### 修改某个项目
直接编辑对应子目录下的 HTML / MD 文件，然后：

```bash
cd ~/Documents/pangguai-product-docs
git add .
git commit -m "更新 xxx 项目的某某"
git push
```

约 1 分钟后 GitHub Pages 自动重新部署，URL 不变。

### 新增项目

1. 在仓库根目录创建子目录，比如 `xxx-project/`
2. 在子目录下放 `index.html`（项目首页）+ 任意子文档
3. 编辑顶层 `index.html`，在 `.projects` 区域加一张项目卡片
4. 在本 README 「项目列表」加一行
5. `git push`

---

## 📦 仓库结构

```
pangguai-product-docs/
├── index.html              ← 顶层产品方案库主页
├── README.md               ← 本文件
│
├── pangguai/               ← 胖乖省钱宝（7 份文档）
│   ├── index.html
│   └── 胖乖省钱宝_*.html / md
│
└── chanmao/                ← 馋猫星球（PRD + Demo 链接）
    ├── index.html
    ├── 馋猫星球_PRD_v3.0.md
    └── 馋猫星球_PRD_v3.0.docx
```

---

## 📝 版本

- **v1.0** · 2026-05-04 · 初始 7 份胖乖方案打包
- **v2.0** · 2026-05-04 · 重组为 portfolio 结构，新增馋猫星球项目

© 2026 · maintained by [panhongwei-cloud](https://github.com/panhongwei-cloud)
