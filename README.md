# 生物培养皿 · 读盘

一个纯前端的「生物占卜」小应用：写下问题，拍一张培养皿照片，本地图像识别会分析菌落的颜色、形状、边缘、表面、数量、分布与抑菌圈，再生成一句话解读。无后端、不上传照片。

## 使用

- 手机端打开页面后，点「拍照」会直接调用相机。
- 拍完自动读盘并给出结果。
- 识别结果可点开「手动微调」校正。

## 部署到 Render

1. 把本仓库推到 GitHub。
2. 打开 Render，选择 **New > Blueprint**，连接这个 GitHub 仓库。
3. Render 会读取 `render.yaml`，自动创建一个静态站点。
4. 部署完成后你会得到一个 `https://xxx.onrender.com` 地址。

也可以用一键按钮（把 `MIMI24517` 换成你的 GitHub 用户名）：

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/MIMI24517/bio-oracle)

## 说明

结果仅供娱乐与自我反思，不是科学预测。培养皿请全程密封、不要打开去闻；用完先用漂白剂灭活再丢弃。
