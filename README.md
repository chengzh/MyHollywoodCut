# MyHollywoodCut

**MyHollywoodCut** 是一款基于 Google Gemini AI 的电影人像工坊。它可以利用 AI 技术，将您上传的人像照片完美融入经典的电影场景中，生成具有大片质感的剧照。

## 功能特点

- **高精度面部重构**：保持上传人像的面部特征。
- **电影场景融合**：支持多种画幅比例（16:9, 4:3 等）和景深效果（f/1.2, f/4 等）。
- **实时提示词生成**：根据电影名称自动生成专业的电影感提示词。
- **后期微调**：生成后可对画面进行进一步的修改。
- **纯前端实现**：基于 React 和 Tailwind CSS，通过 ES Modules 在浏览器中直接运行。

## 如何使用

1. 打开 `index.html`。
2. 输入您的 **Gemini API Key**。
3. 上传一张清晰的人像照片。
4. 输入您想生成的电影场景名称。
5. 点击“生成电影剧照”。

## 技术栈

- React (ESM)
- Tailwind CSS
- Framer Motion
- Lucide React
- Google Gemini API

## 安全说明

本项目不会在代码中硬编码任何 API Key。所有的 API Key 均存储在您的浏览器本地存储 (`localStorage`) 中，并直接发送至 Google Gemini 的 API 接口。

---

*Enjoy your cinematic journey!*
