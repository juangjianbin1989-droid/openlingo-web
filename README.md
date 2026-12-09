# OpenLingo 网页版

AI 模仿真人对话的英语学习程序，打开链接就能用，不用发布小程序。

- **在线地址**：https://juangjianbin1989-droid.github.io/openlingo-web/
- **功能**：场景对话（AI 导师 + 对话中纠错 + 生词一键保存 + 对话中小测）、生词本 SM-2 复习、录音跟读、Edge TTS 朗读、学习记录。
- **费用**：全程免费。AI 对话默认用 Pollinations 体验版（免 Key）；正式学习用 OpenRouter 免费模型；朗读用免费 Edge TTS。

## 打开后第一步

打开链接 → 点右上角 ⚙️ 设置：

1. **想立刻试一节**：什么都不用填，默认就是「Pollinations 体验版」，直接去「对话」页点「开始对话」。
2. **想正式学**：把服务商切到「OpenRouter」，去 https://openrouter.ai/keys 免费注册一个 API Key（不用绑卡），粘贴到「API Key」一栏，点「测试连接」，看到“连接成功”就可以学了。免费账号每天限 50 次请求。

Key 只存在你自己浏览器的 localStorage 里，不会上传到任何服务器，换浏览器要重新填。

## 为什么不用 apikey.casa

微信小程序版用的是 apikey.casa 的接口，但 apikey.casa 不允许浏览器直接调用（没有跨域许可，浏览器会拦截）。所以网页版改走同样免费、且允许浏览器调用的 OpenRouter 免费模型。想继续用 apikey.casa 的额度，需要另外搭一个中转服务（以后再加）。

## 技术说明

- 单页应用，无构建：`index.html` + `style.css` + `app.js`，直接部署到 GitHub Pages。
- 提示词、SM-2 算法、Edge TTS 握手与微信小程序版一致（见 `../miniprogram/`）。
- 所有数据（设置、生词、对话记录、统计）只存在浏览器 localStorage。
- Edge TTS 是微软未公开端点，`Sec-MS-GEC-Version` 会随 Edge 发版轮换；如果朗读突然没声了，改 `app.js` 里 `CONFIG.EDGE_TTS.gecVersion` 即可。
