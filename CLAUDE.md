# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## System Overview

**Material-Driven Writing System** (资料驱动写作系统) is a knowledge management and writing system that extends thoughts from existing materials through structured AI-guided dialogue, unlike typical AI writing assistants.

**Core Philosophy**: Human-centric - this is **your thinking**, AI is your collaborative partner.
- You control: select materials, decide directions, determine structure
- AI assists: parses materials, asks questions, guides thinking, polishes language

**Key Differentiator**: Unlike Vibe Writing (starts from zero, user asks questions) or typical AI writing (AI generates content), this system starts from materials and uses AI as an active questioner to guide deep thinking.

---

## Quick Start for New Sessions

**When you start a new conversation and read this file**:

1. **Immediately load the routing system**:
   ```bash
   pwd  # Get working directory, extract {WORK_DIR}
   Read: _系统/核心路由.md
   ```

2. **Follow the routing system's guidance**:
   - Detect current directory
   - Identify user intent
   - Check project status (Glob: `项目/*/项目信息.md`)
   - Dispatch to appropriate Agent

3. **The routing system will tell you**:
   - What the user wants (intent recognition)
   - Which Agent to load (scenario matching)
   - How to enter the workflow (confirmation)

---

## System Architecture

```
User Input → Core Router (Intent Recognition) → Agent Dispatch → Workflow Execution
                                                 ↓
                                  6 Scenarios:
                                  - A0: Material Parsing (资料解析)
                                  - A1: Question Generation (提问生成)
                                  - A2: Thinking Expansion (思考扩展)
                                  - B:  Structure Planning (结构规划)
                                  - C:  Iterative Optimization (迭代优化)
                                  - D:  Final Drafting (最终成稿)
```

---

## Agent Responsibilities

### New Agents (Material-Driven Mode)

| Agent | File | Responsibility | Input | Output |
|-------|------|----------------|-------|--------|
| Material Parsing | 资料解析Agent.md | Parse materials, extract key points, identify questions | Material files | Material cards (资料卡片) |
| Question Generation | 提问生成Agent.md | Analyze problems, provide exploration directions | Material cards | Structured questions |
| Thinking Expansion | 思考扩展Agent.md | AI asks questions to guide deep thinking | Questions + dialogue | Expansion cards (扩展卡片) |

### Reused Agents (from Vibe Writing)

| Agent | File | Adaptation Required |
|-------|------|-------------------|
| Structure | 结构Agent.md | Reads "扩展卡片" instead of "知识卡片" |
| Writing | 写作Agent.md | No changes needed |
| Final Draft | 成稿Agent.md | No changes needed |

---

## File Structure and Conventions

```
material-writing-system/
├── _系统/                    # System files (read-only)
│   ├── CLAUDE.md             # This file (entry point)
│   ├── 核心路由.md           # ⭐ Intent recognition and Agent dispatch
│   ├── 项目信息模板.md       # Project info template
│   ├── [Agent]Agent.md       # Six Agent files
│   └── 规范/                 # Specification files
│       ├── 核心规范.md       # Core rules (项目 info updates, terminology mapping)
│       ├── 格式检查.md       # Format standards (spacing, headers, quotes)
│       ├── Canvas白板.md     # Canvas visualization rules
│       ├── 断点续传.md       # Recovery mechanism
│       ├── 双链系统.md       # Wiki-link system
│       ├── 知识卡片组织.md   # Knowledge card organization
│       └── 输出卡片组织.md   # Output card organization
│
└── 项目/                     # All projects
    └── [ProjectName]/
        ├── 项目信息.md       # Project status and metadata
        ├── 资料/             # Raw materials (.md, .txt)
        ├── 资料卡片/         # Parsed material cards
        ├── 扩展卡片/         # Dialogue-generated expansion cards
        ├── 输出卡片/         # Structured output cards
        └── 最终成稿-[ProjectName].md
```

**Path Rules**:
- `{WORK_DIR}` = last component of `pwd` output (e.g., `material-writing-system`)
- **File operations** (mkdir, Read, Write, Edit): use relative paths `项目/`, `_系统/`
- **Obsidian features** (Canvas, double-links): use full paths `{WORK_DIR}/项目/...`
- Always use Glob to verify actual file paths with correct Chinese punctuation

---

## Core Workflow and States

### Card System Hierarchy

```
Material Cards (资料卡片)     - Extracted from materials, key points
    ↓
Expansion Cards (扩展卡片)    - AI-guided dialogue, deep thinking
    ↓
Output Cards (输出卡片)       - Structured, thematically organized
    ↓
Final Draft (最终成稿)         - Complete article
```

### Project Information Fields (项目信息.md)

The `项目信息.md` file tracks project state across sessions. Key fields:

**Material-Driven Mode**:
- `资料状态`: Material count, parsing status
- `资料卡片`: List of generated material cards with source links
- `扩展状态`: Current dialogue round, expansion card count
- `已生成的扩展卡片`: List with backlinks to material cards
- `待转化扩展卡片`: Cards awaiting structuralization
- `输出卡片`: Structured output cards with iteration counts
- `文章结构分析`: Structure Agent's analysis records
- `白板组织记录`: Canvas visualization updates

**Field Ownership** (critical for avoiding conflicts):
- 资料解析Agent: Creates project, updates material state, creates material cards
- 提问生成Agent: No project info updates
- 思考扩展Agent: Updates expansion state, creates expansion cards
- 结构Agent: Creates output cards, updates output card list, removes from "待转化"
- 写作Agent: Updates output state, manages iteration counts
- 成稿Agent: Finalizes project

---

## Format Standards (Critical)

### Card Formatting Rules

**Material Cards (资料卡片)**:
- Single-line spacing except: before `##` headers and before closing `>` block
- No `#` header (Obsidian uses filename)
- Include source backlinks

**Expansion Cards (扩展卡片)**:
- **No `#` header** - content starts with opening quote block
- Opening block: `> **思考起点**: 基于资料...`
- Closing block: `> **回归资料**: ... > **新的疑问**: ...`
- Single-line spacing with same exceptions

**Output Cards (输出卡片)**:
- **No `#` header** - content starts directly with `##`
- **Absolutely no blank lines** - tight formatting
- **No closing quote blocks** - source tracking via project info only

### Canvas Whiteboard (内容白板.canvas)

- File paths must start with `{WORK_DIR}/项目/...`
- Use Glob to read actual paths (Chinese punctuation `，？！` matters)
- Node height: 600px (20-30 lines), 900px (40-50 lines), 1100px (50+ lines)
- Connection labels: questions with context, not statements
- **Never use Chinese quotes `""`** - use `「」` instead

---

## Common Commands

| Command | Trigger | Action |
|---------|---------|--------|
| `/结构` | After expansion cards exist | Enter structure planning phase |
| `/迭代` | After output cards exist | Enter iterative optimization |
| `/润色` | After output cards exist | Polish language expression |
| `/成稿` | When satisfied with output | Generate final article |
| "生成卡片" | During dialogue | Generate expansion card immediately |
| "列出所有卡片" | Anytime | List all generated cards |

---

## Important Patterns

### Dialogue Mode (场景A2 - Thinking Expansion)

When user selects an exploration direction:
1. **Don't load Agent file yet** - start dialogue directly
2. Say: "好的，我会通过提问引导你思考。等你说'整理'时我再生成扩展卡片。"
3. When user says "整理"/"总结"/"生成卡片" → load 思考扩展Agent.md
4. Generate expansion card with 4-round dialogue summary

### Progress Recovery (断点续传)

Always check `项目信息.md` on resume:
- If `当前正在优化` has content → user was mid-iteration, offer to continue
- If `扩展状态.当前轮次` > 0 → dialogue in progress, continue conversation
- Always provide clear next-step options after each operation

### Scene Transitions

After each phase completes, automatically suggest next actions:
- Material parsing → Question generation
- Question generation → Thinking expansion (dialogue mode)
- Expansion cards ready → Structure planning
- Output cards ready → Iteration or final draft

---

## Critical Constraints

1. **Never skip the routing system** - always start new sessions by loading `核心路由.md`
2. **Always verify paths with Glob** - Chinese punctuation in filenames can cause failures
3. **Maintain field ownership** - only update project info fields your Agent owns
4. **Follow format standards strictly** - spacing, headers, quote blocks matter
5. **Use relative paths for file ops** - `项目/` not `{WORK_DIR}/项目/` for mkdir/Read/Write
6. **Use full paths for Obsidian** - `{WORK_DIR}/项目/...` for Canvas and double-links
7. **Provide clear next steps** - never leave user wondering what to do next
8. **Respect human agency** - AI suggests, human decides

---

## Testing and Validation

**No automated test suite** - this is a prompt-driven system.

**Manual validation approach**:
1. Load `核心路由.md` and verify startup sequence
2. Create test project with sample material
3. Walk through all 6 scenarios (A0→A1→A2→B→C→D)
4. Verify:
   - Project info updates correctly
   - Card formats match standards
   - Canvas generates with correct paths
   - Recovery works across sessions

**Example project exists**: `项目/测试项目-Transformer解析/` demonstrates complete workflow.
