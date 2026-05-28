# AnyRouter GPT Image Generator

一个纯前端的 AnyRouter 图片生成页面，通过 AnyRouter 的 OpenAI Responses API 兼容入口调用 `image_generation` 工具生成图片。

项目只有一个核心页面：`index.html`。不需要后端、不需要构建工具，浏览器打开即可使用，也可以直接部署到 GitHub Pages、Nginx、静态文件服务器或任意对象存储静态站点。

## 效果预览

![AnyRouter GPT Image Generator 效果图](./display-image.png)

## 功能特性

- 纯 HTML/CSS/JavaScript 单文件实现
- 支持 AnyRouter `/v1/responses`
- 支持 Codex CLI 风格请求头和请求体
- 支持 `image_generation` 工具生成 PNG 图片
- 支持文生图
- 支持上传参考图片后进行图生图/图片编辑
- 支持多张参考图
- 支持流式 SSE 事件展示
- 自动解析返回里的图片 Base64
- 支持 `result`、`partial_image_b64`、`image_b64`、`b64_json`
- 支持生成结果预览、下载、复制到剪贴板
- 支持 IndexedDB 本地生成记录展馆
- 支持自动拉取 `/v1/models` 模型列表
- 配置保存在浏览器本地，不会提交到仓库

## 快速开始

### 直接打开

双击打开：

```text
index.html
```


## 页面配置

页面上需要填写三个核心配置：

| 字段 | 示例 | 说明 |
| --- | --- | --- |
| Base URL | `https://anyrouter.top/v1` | AnyRouter 的 OpenAI 兼容 API 地址 |
| API Key | `sk-...` | 你的 AnyRouter API Key |
| Model | `gpt-5.5` | 支持 Responses 和图片工具的模型 |

推荐先使用：

```text
Base URL: https://anyrouter.top/v1
Model: gpt-5.5
```

## 使用方式

### 文生图

1. 填写 Base URL、API Key、Model。
2. 不上传参考图片。
3. 在“图片描述”里输入提示词。
4. 点击“生成图片”。

示例提示词：

```text
白色背景上一个红色圆形，极简图标风格
```

### 图生图/图片编辑

1. 填写 Base URL、API Key、Model。
2. 点击参考图片区域的 `+` 上传一张或多张图片。
3. 输入编辑要求。
4. 点击“生成图片”。

示例提示词：

```text
把这张图改成赛博朋克风格，保留主体构图
```

### 请求成功但页面没显示图片

检查 SSE 返回里图片字段是否是：

- `partial_image_b64`
- `result`
- `image_b64`
- `b64_json`

本项目已经支持以上字段。如果上游改了字段名，需要在 `extractBase64AsDataUrl` 里补充字段。


### 生成结果只有文字没有图片

可能原因：

- 模型没有调用 `image_generation`
- 当前模型不支持图片工具
- 提示词过于像普通问答
- 上游暂时禁用了图片工具

本项目的 `instructions` 已经强制要求只能生成图片，通常可以降低文字回答概率。

## 安全说明

- API Key 只保存在浏览器本地 `localStorage`。
- 不要把真实 API Key 写入 HTML 源码。
- 不要把带 Key 的截图、录屏、浏览器网络请求日志发布到公开仓库。
- 如果 Key 已经公开泄露，建议立即到 AnyRouter 后台轮换或禁用。

## 部署到 GitHub Pages

1. 把本仓库推送到 GitHub。
2. 进入仓库 Settings。
3. 打开 Pages。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后访问 GitHub Pages 地址，GitHub Pages 会自动加载根目录下的 `index.html`。


## Acknowledgments

- [linux.do](https://linux.do) community