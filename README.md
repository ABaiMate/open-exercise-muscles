# open-exercise-muscles (开源红肌高亮健身动作图库)

[![Exercises](https://img.shields.io/badge/Exercises-288-blue?style=flat-square)](exercises.json)
[![Images](https://img.shields.io/badge/Dual--Pose%20PNGs-576-crimson?style=flat-square)](images/dual)
[![Featured](https://img.shields.io/badge/Featured%20320px-64-orange?style=flat-square)](images/featured)
[![License](https://img.shields.io/badge/Assets-CC%20BY--SA%204.0-brightgreen?style=flat-square)](LICENSE)

一套基于 [Everkinetic](https://github.com/everkinetic/data) 开源黑白解剖线稿（CC BY-SA 4.0）二次着色的**银灰人体 + 鲜红发力肌群高亮**免费健身动作图库与中英文 JSON 数据集，开箱即可离线集成到 Android / iOS / Web 健身应用中。

> **免责声明 / Disclaimer**：所有动作图示、红肌发力标注与文字要领**仅供参考**，不构成专业医疗或运动康复建议，实际训练请以标准动作姿态与自身身体状态为准。

---

**在线画廊预览（开启 GitHub Pages 后可用）**：https://abaimate.github.io/open-exercise-muscles/

---

## 视觉预览 / Preview

### 飞鸟与夹胸系列（双姿态：起始位 + 发力位）
![Chest & Flyes Preview](preview/chest_flyes.png)

### 背部、肩部与后束飞鸟系列
![Back & Shoulders Preview](preview/back_shoulders.png)

### 腿部、手臂与核心系列
![Legs, Arms & Core Preview](preview/legs_arms_core.png)

---

## 包含内容 / What's Inside

| 目录 / 文件 | 说明 | 数量与规格 |
|---|---|---|
| `images/dual/` | 全量 288 个动作的起始位 (`_1.png`) 与发力位 (`_2.png`) 红肌高亮彩图 | **576 张** · `288×288` PNG（纯白底） |
| `images/featured/` | 精选高频核心动作独立命名高清图（如 `ex_flat_barbell_bench_press.png`） | **64 张** · `320×320` PNG（纯白底） |
| `exercises.json` | 结构化中英文动作目录（部位、器械、目标肌群、中文动作要领、双图路径） | **288 条** UTF-8 JSON |
| `index.html` | 零依赖在线图库浏览器（开启 GitHub Pages 即可直接在线搜索与切换双姿态） | 单文件静态网页 |

---

## 快速开始 / Quickstart

### 1. 读取 JSON 与图片路径

```json
{
  "id": "ek_0042",
  "name_zh": "平板杠铃卧推",
  "name_en": "Bench Press: Barbell",
  "body_part": "胸部",
  "equipment": "杠铃",
  "target_muscles_zh": "胸大肌 · 肱三头肌",
  "images": {
    "start": "images/dual/ek_0042_1.png",
    "peak": "images/dual/ek_0042_2.png"
  }
}
```

### 2. 本地或 GitHub Pages 预览全部 288 个动作

在仓库根目录启动任意静态服务即可浏览（或直接在 GitHub 仓库 Settings → Pages 开启分支部署）：

```bash
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000/
```

---

## 开源协议与署名 / License & Attribution

- **图像素材（`images/`、`preview/`）**：遵循 **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)**（署名-相同方式共享 4.0 国际许可协议）。
  - 原始黑白人体动作线稿版权归 **[Everkinetic](https://github.com/everkinetic/data)** 所有（原协议 CC BY-SA 3.0 / 4.0）。
  - 本仓库在原始线稿基础上进行了**银灰轮廓填色、深灰短裤渲染、目标发力肌群鲜红高亮着色以及中文本地化索引整理**。
  - 使用或二次分发图像时，请保留对 Everkinetic 与本仓库的署名，并继续以 CC BY-SA 4.0 协议共享衍生图像（详见 [ATTRIBUTION.md](ATTRIBUTION.md)）。
- **代码与网页浏览器（`index.html`）**：遵循 **MIT License**。
