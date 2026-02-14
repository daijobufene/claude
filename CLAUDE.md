# CLAUDE.md

## Project Overview

This is a documentation repository containing strategic business guidance for deploying Claude Code within organizations. The content is written in **Japanese (日本語)** and targets executive / management audiences considering organizational adoption of AI-assisted software development.

The repository is **not** a software project — it contains no source code, build systems, dependencies, or tests.

## Repository Structure

```
/
├── CLAUDE.md                             # This file — guidance for AI assistants
└── claude-code-business-strategy.md      # Main strategic document (Japanese)
```

### Key File

- **`claude-code-business-strategy.md`** — Comprehensive strategy document covering ROI analysis, six adoption domains (productivity, quality/security, legacy modernization, testing, knowledge management, DevOps), a three-phase rollout roadmap, risk management, KPIs, and competitive advantage.

## Content Conventions

- **Language**: All content is written in Japanese. New documentation or edits should maintain Japanese unless explicitly instructed otherwise.
- **Format**: GitHub-flavored Markdown with structured headings, tables, and code blocks.
- **Style**: Business/executive tone — clear, structured, and actionable. Avoid overly technical jargon; frame things in terms of organizational impact.
- **Structure pattern**: The strategy document follows a consulting-style structure:
  1. Executive summary
  2. ROI / business case
  3. Use case domains with concrete examples
  4. Phased implementation roadmap
  5. Risk/mitigation matrix (table format)
  6. KPI framework
  7. Competitive positioning
  8. Quick-win action items
  9. Summary / conclusion

## Development Workflow

- **No build, lint, or test commands** — this is a pure documentation repository.
- **No package manager** — no `package.json`, `requirements.txt`, or similar.
- **No CI/CD pipelines** configured.

### Git Conventions

- **Default branch**: `master`
- **Commit messages**: Written in Japanese, structured as a short title line followed by a blank line and bullet-point details explaining what was covered.
- **Author**: Commits are authored as `Claude <noreply@anthropic.com>`.

Example commit message style:
```
Claude Code ビジネス活用戦略ドキュメントを作成

経営者視点でのClaude Code導入戦略を包括的にまとめた:
- ROI構造（コスト削減・収益向上）
- 6つの活用領域（生産性/品質/レガシー/テスト/ナレッジ/DevOps）
- 3段階の導入ロードマップ
- リスクと対策、KPI設計、競合優位性の構築方針
```

## Guidelines for AI Assistants

1. **Preserve the Japanese language** — do not translate existing content to English unless asked.
2. **Maintain the executive/strategic tone** — this is not a technical README; it's a management-oriented strategy document.
3. **Use Markdown tables** for comparisons, risk matrices, and metric summaries.
4. **Follow the established section numbering** (1–7 plus summary) when adding content.
5. **Keep formatting consistent** — use `---` horizontal rules between major sections, bold for emphasis on key terms, and fenced code blocks for examples.
6. **No code changes needed** — there is no source code to modify. Contributions are documentation edits only.
7. **When adding new sections**, place them logically within the existing structure or append before the summary (まとめ) section.
