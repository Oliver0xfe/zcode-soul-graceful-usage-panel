# zcode-soul-graceful-usage-panel

一个适用于 [zcode-soul](https://github.com/errorcode864/zcode-soul) 的轻量插件（优雅会话用量指示），重构 ZCode 桌面端会话用量指示的布局与历史留存体验：

1. **固定左列垂直对齐**：将双统计胶囊挂在最新一条「工作中 / 已工作 / 已停止」状态节点正后方，固定左列宽度并动态补偿聊天区缩进，确保全会话左右与上下严格对齐。
2. **按轮持久化历史快照**：每轮完成后按轮次键自动持久化统计快照（`sessionStorage` 按会话隔离），React 重建或切换会话后自动巡检恢复，点击任意历史轮次胶囊均可查看对应轮次弹窗。
3. **轮 / 步 / 速率展示**：当 `launch.js` 统计服务提供 `turn` 字段时，自动以 `xx 轮 xx 步 · xx tok/s` 展示当前会话累计回合数与本回合模型请求步数（每轮重新计数；未改造的旧版 `zcode-soul` 自动回退兼容）。
4. **零冲突命名空间**：使用独立的 DOM 与 `sessionStorage` 命名空间，可安全替代或与原版 `usage-panel-plus` 切换使用。

## 效果演示

![优雅会话用量指示效果演示](./docs/preview.svg)

## 前置要求

已安装 [zcode-soul](https://github.com/errorcode864/zcode-soul)（Windows）。

## 安装方法

将本仓库克隆到 `zcode-soul` 安装目录下的 `plugins/` 文件夹中：

```powershell
git clone https://github.com/Oliver0xfe/zcode-soul-graceful-usage-panel.git C:\Users\<你的用户名>\zcode-soul\plugins\graceful-usage-panel
```

> `zcode-soul` 每 5 秒自动检测插件目录变更并热重载，无需重启 ZCode。

### 搭配「轮 / 步」统计（可选）

若希望在胶囊中显示 `xx 轮 xx 步 · xx tok/s`，需配合 `launch.js` `/stats` 接口返回的 `turn` 字段（已提交至 [zcode-soul PR #5](https://github.com/errorcode864/zcode-soul/pull/5)）；未打补丁时本插件仍可正常工作并自动回退为步数 + 速率模式。

## 开关管理

通过 `ZCode (soul)` 启动 ZCode 后，访问扩展管理页 `http://127.0.0.1:9340/`，开启「优雅会话用量指示」，并建议关闭原版「会话用量指示」以避免重复显示。

## License

MIT
