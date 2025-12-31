# PR Playbook

> 定义 PR 流程、AI/人/Action职责边界，保障代码质量和安全

## 角色与职责
- **开发者**：最终决策与确认
- **Cursor/AI**：分析、生成草稿、提示风险
- **GitHub Actions**：自动校验、阻断违规

## 流程概览
1. 本地开发（feature branch 基于 develop）
2. 调用 Cursor 命令生成 PR 草稿
3. 人工审查草稿并确认 "确认创建 PR"
4. GitHub REST API 创建 PR
5. Actions 自动校验
6. 最终人工确认勾选 Checklist
EOF

# 5. README
cat > $ROOT/README.md <<'EOF'
# PR Governance Template

Full PR governance system:

- `.cursor/` → AI commands & prompts
- `.github/` → Actions & templates
- `docs/pr-playbook.md` → Playbook for team
- Enforces Git workflow, security, schema review, and human confirmation
EOF

echo "✅ pr-governance-template setup completed!"