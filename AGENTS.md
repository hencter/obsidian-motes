# AGENTS.md

## 核心原则

1. **数据安全第一** — 绝不丢失用户笔记，所有操作提供可逆路径；Markdown 文件是唯一真相源
2. **移动端优先** — 每次改动在手机/iPad 真机上验证后才发版；桌面端不做降级
3. **零网络依赖** — 所有功能离线运行，不做任何外部网络请求；用户隐私不可侵犯
4. **渐进增强** — 新功能默认可选，不打断现有用户的工作流；设置项保守地默认沿用旧行为
5. **务实优先** — 以解决真实问题为导向，不追求教条式的"最佳实践"；`!important` 比被主题覆盖更糟糕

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
