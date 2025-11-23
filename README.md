# Agentic Workflow Template

A comprehensive template for organizing AI-assisted development workflows, documentation, and knowledge management in any code project.

## 🎯 Purpose

This template provides a structured approach to:
- **Document solutions** to complex problems as reusable guides
- **Plan large tasks** before implementation to save tokens and improve quality
- **Track completed work** with implementation summaries
- **Analyze bugs** with detailed root cause documentation
- **Record architectural decisions** with thorough trade-off analysis
- **Organize knowledge** for both AI agents and human developers

## 📦 What's Included

```
agents-template/
├── AGENTS.md              # Main rules and requirements (customize for your project)
├── agents/
│   ├── README.md          # Directory structure guide and workflows
│   ├── guides/            # How-to guides and troubleshooting
│   │   └── INDEX.md
│   ├── plans/             # Task plans before execution
│   │   └── PLAN_TEMPLATE.md
│   ├── implemented/       # Completed feature documentation
│   │   └── INDEX.md
│   ├── bug-reports/       # Known issues and analyses
│   │   └── INDEX.md
│   ├── analysis/          # Architecture and design analysis
│   │   └── INDEX.md
│   └── tmp/               # Temporary scratch files (gitignored)
│       └── .gitkeep
├── vscode-chat-focus/     # VS Code extension for focusing chat (git submodule)
└── .gitignore             # Excludes agents/tmp/
```

## 🚀 Quick Start

### 1. Copy to Your Project

```bash
# Option A: Copy entire structure
cp -r /path/to/agents-template/* /path/to/your-project/

# Option B: Initialize as git submodule (for updates)
cd /path/to/your-project
git submodule add <url-to-this-repo> .agents-template
cp -r .agents-template/* .
```

### 2. Set Up VS Code Chat Focus (Optional but Recommended)

The template includes a VS Code extension that lets you return focus to Copilot Chat from terminal commands - useful for workflows where you run commands and want to immediately see results in chat.

**Install the extension:**
```bash
# From the template directory
cd vscode-chat-focus
code --install-extension chat-focus-0.0.1.vsix
```

**Add shell command to your `.bashrc`:**
```bash
# Replace with actual path where you copied/cloned the template
export AGENTS_TEMPLATE="$HOME/git/private/agents-template"
alias focus_chat="$AGENTS_TEMPLATE/vscode-chat-focus/focus-chat.sh"
```

**Reload your shell:**
```bash
source ~/.bashrc
```

**Usage:**
```bash
# Append to any command to return focus to chat
cargo test; focus_chat
npm run build; focus_chat
python test.py; focus_chat
```

See `vscode-chat-focus/README.md` for more details.

### 3. Customize AGENTS.md

Edit `AGENTS.md` to match your project:

- **Project Structure**: Update the "Project Structure" section with your modules/packages
- **Testing Commands**: Replace with your project's test commands (and consider appending `; focus_chat`)
- **Documentation Resources**: List your project's key documentation files
- **Technology Stack**: Adapt examples to your programming language/framework
- **Workflow Patterns**: Keep as-is or adjust to your team's preferences

Key sections to customize:
```markdown
## Project Structure
[Describe your project's architecture]

## Testing & Debugging
[Your test commands and debugging workflow]

## Documentation Resources
[Your docs: README, API docs, architecture guides, etc.]

## Key Documentation Files
[Links to your important docs]
```

### 3. Update .gitignore

Ensure your project's `.gitignore` includes:
```gitignore
# Agent temporary files
agents/tmp/
```

### 4. Initialize for Your Team

Share `AGENTS.md` with your team and AI agents:
- Place `AGENTS.md` in project root
- Reference it in your project's README
- Include link in your AI agent's system prompt
- Add to onboarding documentation

### 5. Start Using

Begin documenting as you work:
- **Confused?** → Create guide in `agents/guides/`
- **Large task?** → Create plan in `agents/plans/`
- **Found bug?** → Document in `agents/bug-reports/`
- **Feature complete?** → Summarize in `agents/implemented/`
- **Architecture decision?** → Analyze in `agents/analysis/`

**Always update INDEX.md files** when adding new documents!

**Tip:** Use `focus_chat` after terminal commands to quickly return to AI chat for feedback.

## 📚 Workflow Patterns

### Pattern 1: Problem Solving
```
1. Check guides/INDEX.md by tags
2. Quick research (10-15 min max)
3. Still unclear? → Ask maintainer
4. After clarification → Document in guides/
5. Update guides/INDEX.md
```

### Pattern 2: Large Features
```
1. Create plans/PLAN_<name>.md (use template)
2. Research and plan thoroughly
3. Get review/approval
4. Execute in focused session
5. Document in implemented/
6. Update implemented/INDEX.md
```

### Pattern 3: Bug Discovery
```
1. Reproduce and investigate
2. Document in bug-reports/BUG_<name>.md
3. Update bug-reports/INDEX.md
4. Fix (or mark as known issue)
5. After fix: Update guides/ with pattern
6. Mark resolved in INDEX.md
```

## 🎨 Customization Tips

### Language-Specific Adaptations

**Python Projects:**
- Update test commands: `pytest`, `python -m unittest`
- Add virtual environment paths to .gitignore
- Reference `setup.py`, `requirements.txt`, `pyproject.toml`

**JavaScript/TypeScript:**
- Update test commands: `npm test`, `jest`, `vitest`
- Reference `package.json`, `tsconfig.json`
- Add `node_modules/` considerations

**Java/Kotlin:**
- Update test commands: `mvn test`, `gradle test`
- Reference `pom.xml`, `build.gradle`
- Add build directory patterns

**Go:**
- Update test commands: `go test`
- Reference `go.mod`, `go.sum`
- Update module structure

**Rust (already configured):**
- Test commands: `cargo test`
- Reference `Cargo.toml`, crate structure
- Works out of the box

### Framework-Specific Tags

Add framework-specific tags to `guides/INDEX.md`:

**Web Frameworks:**
- `#react` `#vue` `#angular` `#svelte`
- `#nextjs` `#nuxt` `#gatsby`
- `#express` `#fastapi` `#django` `#rails`

**Mobile:**
- `#ios` `#android` `#flutter` `#react-native`

**Data/ML:**
- `#pytorch` `#tensorflow` `#pandas` `#numpy`
- `#scikit-learn` `#huggingface`

**Infrastructure:**
- `#docker` `#kubernetes` `#terraform`
- `#aws` `#gcp` `#azure`

## 🔧 Advanced Usage

### Integration with AI Agents

Include in your AI agent's system prompt:
```
Before starting work, read AGENTS.md at the project root.
When confused, check agents/guides/INDEX.md first.
For large tasks (>5 files), create a plan in agents/plans/.
Always document completed work in agents/implemented/.
Update relevant INDEX.md files after creating documents.
```

### CI/CD Integration

Add validation checks:
```bash
# Check that INDEX.md files are updated
scripts/check-indexes.sh

# Verify no uncommitted tmp/ files
test ! -n "$(git status --porcelain agents/tmp/)"

# Ensure guides have proper format
scripts/validate-guides.sh
```

### Team Collaboration

- **Code Reviews**: Reference guides and analyses in PR descriptions
- **Onboarding**: New team members read guides/ for common patterns
- **Knowledge Sharing**: Weekly review of new guides and analyses
- **Retrospectives**: Update AGENTS.md based on team feedback

### Migration from Existing Docs

If you have existing documentation:
1. Keep existing docs where they are
2. Add cross-references in AGENTS.md
3. Gradually migrate reusable patterns to guides/
4. Use analysis/ for comparing old vs new approaches

## 📖 Philosophy

This template is based on lessons learned from managing complex AI-assisted development:

1. **Context is expensive** - Document once, reference many times
2. **Plans save tokens** - Thorough planning in one session enables efficient execution later
3. **Guides prevent repetition** - Solved problems become reusable knowledge
4. **Indexes enable discovery** - Well-organized docs are actually used
5. **Scratch space is essential** - Separate temporary from permanent knowledge

## 🤝 Contributing

To improve this template:
1. Use it in your projects
2. Note what works and what doesn't
3. Submit issues or PRs with improvements
4. Share your customizations

## 📄 License

This template is provided as-is for use in any project. Adapt freely to your needs.

## 🔗 Related Resources

- [Original context-engine implementation](https://github.com/mankinskin/context-engine)
- [Agentic workflows best practices](#) (TODO)
- [AI-assisted development patterns](#) (TODO)

---

**Made with ❤️ for better AI-assisted development**
