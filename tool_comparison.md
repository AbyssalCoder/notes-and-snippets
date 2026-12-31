## OpenCode — Terminal AI Coding Tool

Open-source terminal-based coding assistant.

### Setup
```bash
go install github.com/opencode-ai/opencode@latest
opencode
```

### Features
- Runs in terminal (TUI interface)
- Supports multiple LLM providers
- File editing with diff preview
- Session history


<!-- updated examples -->

## Gemini CLI — Google's Terminal AI

### Setup
```bash
npm install -g @anthropic-ai/gemini-cli  # placeholder
gemini
```

### Features
- Free with Google account
- 1M token context window
- Can read and edit local files
- Supports extensions (Google Search, etc.)

Huge context window makes it good for analyzing large codebases.

## OpenCommit — AI Commit Messages

Generates meaningful commit messages from your staged changes.

### Setup
```bash
npm install -g opencommit
oco config set OCO_API_KEY=<key>
```

### Usage
```bash
git add .
oco  # generates commit message from diff
```

Follows conventional commit format. Saves time on writing descriptive messages.

## Windsurf — Codeium's IDE

### Features
- Cascade: agentic workflow that reads, plans, and edits
- Flows: tracks your intent across multiple steps
- Fast autocomplete
- Free tier available

### Compared to Cursor
- Cascade is more autonomous than Cursor's Composer
- Windsurf feels more guided, Cursor more manual
- Both are VS Code forks

## Cursor — AI-First Code Editor

Fork of VS Code with deep AI integration.

### Standout features
- Tab completion that understands context
- Cmd+K for inline edits
- Chat with codebase awareness
- Multi-file editing in one prompt

### Tips
- Use `.cursorrules` to set project conventions
- Reference files with `@filename` in chat
- Composer mode for multi-file changes


<!-- indent fix -->

## Aider — AI Pair Programming in Terminal

### Setup
```bash
pip install aider-chat
aider
```

### Features
- Works with GPT-4, Claude, local models
- Auto-commits changes with good messages
- `/add` files to context
- `/diff` to see pending changes
- Understands git history

Good for iterative development — it keeps track of conversation context.

## OpenCode — Terminal AI Coding Tool

Open-source terminal-based coding assistant.

### Setup
```bash
go install github.com/opencode-ai/opencode@latest
opencode
```

### Features
- Runs in terminal (TUI interface)
- Supports multiple LLM providers
- File editing with diff preview
- Session history

## Gemini CLI — Google's Terminal AI

### Setup
```bash
npm install -g @anthropic-ai/gemini-cli  # placeholder
gemini
```

### Features
- Free with Google account
- 1M token context window
- Can read and edit local files
- Supports extensions (Google Search, etc.)

Huge context window makes it good for analyzing large codebases.

## Continue.dev — Open-Source AI Extension

VS Code / JetBrains extension for AI-assisted coding.

### Key features
- Tab autocomplete
- Chat with codebase
- Supports any LLM (OpenAI, Anthropic, Ollama, etc.)
- Fully configurable via `config.json`

### Why use it
- Open source and self-hostable
- Works with local models via Ollama
- No vendor lock-in

## Aider — AI Pair Programming in Terminal

### Setup
```bash
pip install aider-chat
aider
```

### Features
- Works with GPT-4, Claude, local models
- Auto-commits changes with good messages
- `/add` files to context
- `/diff` to see pending changes
- Understands git history

Good for iterative development — it keeps track of conversation context.

## Continue.dev — Open-Source AI Extension

VS Code / JetBrains extension for AI-assisted coding.

### Key features
- Tab autocomplete
- Chat with codebase
- Supports any LLM (OpenAI, Anthropic, Ollama, etc.)
- Fully configurable via `config.json`

### Why use it
- Open source and self-hostable
- Works with local models via Ollama
- No vendor lock-in

## Roo Code — Fork of Cline

Enhanced fork with additional features.

### Differences from Cline
- Multiple modes (Code, Architect, Debug)
- Custom modes with specific instructions
- Better context management
- Community-driven development

### Setup
Install from VS Code marketplace → Search "Roo Code"
