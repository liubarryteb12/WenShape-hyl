# WenShape-hyl 字数扩展使用说明

> 这是 [unitagain/WenShape](https://github.com/unitagain/WenShape) 的个人二创分支（fork），主改动：解除章节目标字数限制，支持 2 万字级长章。

## 改了什么

| 位置 | 原值 | 现值 |
|---|---|---|
| 后端默认目标字数 `backend/config.yaml` | 3000 | 20000 |
| 后端校验上限（`session.py` 两次 Field 校验） | `le=50000` | `le=60000`，默认值/上限均从 `config.yaml` 读取 |
| 前端会话启动请求 `WritingSession.jsx` | 写死 `target_word_count: 3000` | 读取设置面板偏好 |
| 前端设置面板 `TitleBar.jsx` | 无字数调节 | 新增「章节目标字数」区（预设 + 自定义输入） |
| Maggie 网关 profile `max_tokens` | 8000 | 32768（运行时配置，不在代码里） |

## 怎么用

1. 打开网页，点右上角齿轮（设置）。
2. 「章节目标字数」区：
   - 预设按钮：`3k / 5k / 8k / 1.2w / 2w`，点一个即生效；
   - 或在数字框输入 100 到 60000 之间的任意值，点「应用」；
   - 设置存在浏览器本地（`localStorage`），刷新不丢，改完立即影响下一次写作/续写。
3. 选好字数后正常开章写作即可。

## 说明与限制

- **目标字数是提示词层面的目标**，模型会朝它写，但不保证精确命中。
- **单次模型调用有输出上限**。本项目把 Magpie profile 的 `max_tokens` 抬到了 32768 token，约能一次产出 1.2 到 2 万汉字（中文 1 字约 1.5 到 2 token，还有推理消耗）。2 万字一章建议：
  - 优先用 `group/1`（付费高智商）或 `group/2`，输出上限余量更大；
  - 写到接近上限时用「续写」按钮分段累加，续写会沿用既有事实库与摘要，不会丢设定。
- 想再抬单次输出：网页「LLM 配置」里编辑对应 Profile 的 `max_tokens`（模型上下文 4M，不是瓶颈）。
- 字数说明文案已内置在设置面板里（中英双语）。

## 改动文件清单

- `backend/config.yaml`：`writer.default_target_word_count` → 20000，新增 `writer.max_target_word_count: 60000`
- `backend/app/routers/session.py`：默认值与上限改从配置读取
- `frontend/src/components/ide/TitleBar.jsx`：新增偏好读写函数 + 设置面板「章节目标字数」UI
- `frontend/src/pages/WritingSession.jsx`：`target_word_count` 从偏好读取，监听设置变更
- `frontend/src/i18n/locales/zh-CN.js`、`en-US.js`：新增 4 条文案
