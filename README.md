# 掌纹占卜 · 读掌

一个纯前端的「掌纹占卜」小应用：写下问题，拍一张手掌照片，本地图像识别会粗略估算手型与生命线、智慧线、感情线、命运线的状态，再生成一句话解读。无后端、不上传照片。

## 使用

- 手机端打开页面后，点「现场拍手」直接调用相机，或点「从相册选照片」选择已有照片。
- 拍完自动读掌并给出结果。
- 识别结果可点开「手动微调」校正。

## 部署到 Render

1. 把本仓库推到 GitHub。
2. 打开 Render，选择 **New > Blueprint**，连接这个 GitHub 仓库。
3. Render 会读取 `render.yaml`，自动创建一个静态站点。
4. 部署完成后你会得到一个 `https://xxx.onrender.com` 地址。

也可以用一键按钮（把 `YOUR_USERNAME` 换成你的 GitHub 用户名）：

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/YOUR_USERNAME/bio-oracle)

## 说明

结果仅供娱乐与自我反思，不是科学预测，也不作为医疗、投资或人生重大决策依据。掌纹识别为本地粗略估算。
