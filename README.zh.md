# dsh-err-ledger

错误账本闭环：把犯的错、教训、待完善项记成结构化条目，按严重度分诊，月度巡检汇总销账。触发词：记个错 / 错误账本 / 销账。

把 `err-ledger` 技能打包成 DSH bundle：装一次，技能自动注册进你的 DSH 会话。

## 安装

```
dsh plugin install dsh-err-ledger
```

## 包内有什么

- `skills/err-ledger/SKILL.md` — 操作规程正文（中文，带触发词）
- `index.js` — 插件加载时通过 `ctx.skills.register()` 注册技能
- MIT 许可。无遥测、无网络调用。

## 作者

ZZR-rui-997
