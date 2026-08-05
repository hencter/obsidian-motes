# AGENTS.md

## 核心原则

1. **数据安全第一** — 绝不丢失用户笔记，所有操作提供可逆路径；Markdown 文件是唯一真相源
2. **移动端优先** — 每次改动在手机/iPad 真机上验证后才发版；桌面端不做降级
3. **零网络依赖** — 所有功能离线运行，不做任何外部网络请求；用户隐私不可侵犯
4. **渐进增强** — 新功能默认可选，不打断现有用户的工作流；设置项保守地默认沿用旧行为
5. **务实优先** — 以解决真实问题为导向，不追求教条式的"最佳实践"；`!important` 比被主题覆盖更糟糕

## 审核工具即本地 lint

Obsidian 商店审核工具运行 `eslint-plugin-obsidianmd` 的 **latest（0.4.x）** recommended 配置，比本地锁定的版本更严格。任何本地 lint 通过但审核报错的问题，都应先升级依赖并让本地 lint 复现，再修复。

已踩过的坑：

- **禁止 `eslint-disable obsidianmd/*`** — 0.4.x 的 `eslint-comments/no-restricted-disable` 不允许关闭任何 `obsidianmd/*` 规则，`disable-enable-pair` 也禁止整文件关闭。不要用行首 `eslint-disable` 绕过 `no-unsupported-api`。
- **`no-unsupported-api` 与 minAppVersion** — 当 `minAppVersion < 1.13.0` 时，访问 1.13+ 的类型成员（如 `SettingDefinitionGroup.type`）会被标记。修复方式不是关规则，而是**给 legacy 渲染器用本地结构化类型**（见 `src/settings.ts` 的 `LegacySettingItem`），把 1.13+ 类型挡在双支持边界之外。
- **`display()` 已弃用** — 仅在 `minAppVersion < 1.13.0` 时需要保留 `display()` 兼容旧版；1.13+ 用 `getSettingDefinitions()`。调用 `display()` 时通过结构化引用 `(this as unknown as { display: () => void }).display()` 避免触发 `no-deprecated`，刷新用 `update()`。

## Pre-push verification

Before pushing changes, run:

```bash
npm run lint
npm run build
```

Both must pass with zero errors.

## Version bump checklist

When releasing a new version, update these files:

- `manifest.json` — `version`
- `package.json` — `version`
- `versions.json` — add `"x.y.z": "<minAppVersion>"`
- `CHANGELOG.md` — add release notes

## CI

Pushes and PRs to `main` must pass lint + build (see `.github/workflows/ci.yml`).
Tags trigger the release workflow (`.github/workflows/release.yml`).
