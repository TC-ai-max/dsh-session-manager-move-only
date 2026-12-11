# dsh-session-manager 只保留「移动至工作区」+ 刷新按钮

## 目标
`dsh-session-manager` 0.7.13 在会话标题栏/会话面板里渲染的一排动作：
归档、收藏、待回看、标签/备注、移动至工作区、迁移预设、删除。
本补丁只保留第 5 个「移动至工作区」，并在标题栏追加一个「刷新页面」按钮（`window.location.reload()`）。

## 已修改文件
`C:\Users\86183\.dsh\profiles\desktop\node_modules\dsh-session-manager\lib\client.js`

两处位置：
1. 会话标题栏动作区 `h("div", { className: "sm-header" }, ...)`：删掉归档、收藏/待回看/标签、迁移预设、删除按钮，只留「移动至工作区」和「刷新页面」；「更多操作」紧凑菜单隐藏。
2. 会话管理面板的行内动作 `sm-rowActions`：只留「移动至工作区」。
3. 配套调整了容器宽度 CSS，避免窄窗口时动作被隐藏或换成省略号菜单。

原始文件备份：同目录 `client.js.bak-move-only`。

注意：「刷新页面」按钮会用 `window.location.reload()` 重载整个 Web 界面，正在生成的回复会被中断。

## 生效
1. 刷新 DSH 页面（Ctrl+R）。
2. 若仍是旧按钮，完全退出并重启 DeepSeek Harness 桌面端。

## 回滚
把 `client.js.bak-move-only` 复制回 `client.js`，刷新/重启。

## 注意
- 这是对已安装副本的直接补丁；npm 重装或插件市场升级 `dsh-session-manager` 会覆盖，需要重打。
- 重新安装或升级后，在插件目录内执行：
  `git apply --check F:\DSH工作区\代码区\dsh-session-manager-row-move-only\move-only.patch`
  `git apply F:\DSH工作区\代码区\dsh-session-manager-row-move-only\move-only.patch`
  若版本变化导致 patch 失败，再手工按上面位置处理或找我重打。
- 只是隐藏按钮，功能本身仍在：归档、删除、收藏等入口依然存在于插件内部代码和其它界面（例如过滤、工作区操作）。
