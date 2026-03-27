# Prompt Versioning

Git for prompts — version control, diffing, A/B testing, rollback, and deployment pipelines for production prompts.

## Overview

### Problem
Prompts are code. But teams manage them in Google Docs, Notion, or hardcoded strings. No version history, no rollback, no testing.

### Solution
```
prompt-registry/
├── agents/
│   ├── customer-support/
│   │   ├── v1.0.0.md    # Initial version
│   │   ├── v1.1.0.md    # Added escalation rules
│   │   ├── v1.2.0.md    # Fixed hallucination issue
│   │   └── config.json  # Active version, A/B split
│   └── sales-qualifier/
│       ├── v1.0.0.md
│       └── config.json
```

### Features
- **Semantic diffing**: Show what behavior changed, not just text
- **A/B testing**: Split traffic between prompt versions
- **Rollback**: One command to revert to previous version
- **Approval workflow**: PR-style review for prompt changes
- **Deployment pipeline**: Staging → canary (5%) → production
- **Quality regression**: Auto-test new version against evaluation set

## Topics

`prompt-management` `versioning` `a-b-testing` `deployment` `ci-cd` `enterprise`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
