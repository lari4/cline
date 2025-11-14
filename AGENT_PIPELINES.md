# Документация пайплайнов агента Cline

Этот документ описывает все основные схемы работы (pipelines) агента Cline - как данные передаются между компонентами, какие промты используются на каждом этапе, и как принимаются решения.

## Оглавление

1. [Основной пайплайн выполнения задачи](#основной-пайплайн-выполнения-задачи)
2. [Plan Mode Pipeline](#plan-mode-pipeline)
3. [Deep Planning Pipeline](#deep-planning-pipeline)
4. [Context Management Pipeline](#context-management-pipeline)
5. [MCP Integration Pipeline](#mcp-integration-pipeline)
6. [CLI Subagents Pipeline](#cli-subagents-pipeline)
7. [Browser Action Pipeline](#browser-action-pipeline)
8. [Tool Execution Pipeline](#tool-execution-pipeline)

---

## Основной пайплайн выполнения задачи

**Файл:** `/src/core/Task.ts`

**Описание:** Главный цикл выполнения задачи от получения запроса пользователя до завершения.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────────────┐
│                      USER TASK INPUT                                 │
│                   (text, images, files)                              │
└──────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    1. Task.startTask()                               │
│  • Parse user input (text, images, attachments)                     │
│  • Initialize task state                                             │
│  • Set mode (ACT or PLAN)                                           │
└──────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                2. initiateTaskLoop()                                 │
│  • Set up abort handlers                                            │
│  • Initialize message history                                        │
│  • Start recursive request loop                                     │
└──────────────────────────────┬──────────────────────────────────────┘
                                │
                        ┌───────┴───────┐
                        │  MAIN LOOP    │
                        │  while true   │
                        └───────┬───────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│         3. recursivelyMakeClineRequests(userContent)                │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.1 Check Context Overflow                                  │  │
│  │      ├─> tokens > threshold? ───YES──> Trigger Summarize    │  │
│  │      └─> NO ──> Continue                                     │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.2 Build System Prompt                                     │  │
│  │      • PromptRegistry.getVariant(modelId)                    │  │
│  │      • PromptBuilder.build(variant, context)                 │  │
│  │      • Combine 17 components based on variant                │  │
│  │      • Inject: CWD, MCP servers, custom rules                │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.3 Prepare Messages                                        │  │
│  │      • Convert UI messages to API format                     │  │
│  │      • Add environment_details                               │  │
│  │      • Add task_progress if Focus Chain enabled              │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.4 Stream API Response                                     │  │
│  │      • Call LLM API (Anthropic/OpenAI/Gemini/etc)           │  │
│  │      • Handle streaming chunks                               │  │
│  │      • Accumulate:                                           │  │
│  │        - Text content                                        │  │
│  │        - Tool calls (XML or native format)                   │  │
│  │        - Thinking blocks                                     │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.5 Parse Tool Calls                                        │  │
│  │      • Extract tool name and parameters                      │  │
│  │      • Handle partial blocks (stream buffering)              │  │
│  │      • Validate required parameters                          │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.6 Execute Tool via Coordinator                            │  │
│  │      • Lookup tool handler (20+ handlers)                    │  │
│  │      • Validate mode restrictions                            │  │
│  │      • Execute tool logic                                    │  │
│  │      • Format result for next iteration                      │  │
│  │      └─> See "Tool Execution Pipeline" for details          │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.7 Decision: Continue or Exit?                            │  │
│  │      ├─> attempt_completion called? ───YES──> EXIT          │  │
│  │      ├─> ask_followup_question? ───YES──> WAIT USER        │  │
│  │      ├─> tool executed? ───YES──> LOOP (go to 3.1)         │  │
│  │      └─> error/abort? ───YES──> EXIT                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  3.8 Append to History                                       │  │
│  │      • Save assistant message                                │  │
│  │      • Save tool result                                      │  │
│  │      • Update UI                                             │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
└─────────────────────────────┬───────────────────────────────────────┘
                               │
                  ┌────────────┴────────────┐
                  │  Tool called?           │
                  │  YES: LOOP to step 3    │
                  │  NO: Exit loop          │
                  └────────────┬────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    4. Task Completion                                │
│  • attempt_completion tool was called                               │
│  • Display result to user                                           │
│  • Optional: execute showcase command                               │
│  • Clean up resources                                               │
└─────────────────────────────────────────────────────────────────────┘
```

### Промты, используемые на каждом этапе

#### 3.2 Build System Prompt
**Используемые промты:**
- Agent Role component
- Objective component
- Capabilities component
- Rules component
- System Info component
- Tool Use section (formatting, guidelines, tools, examples)
- User Instructions (если есть)
- MCP servers (если подключены)
- CLI Subagents (если включены)
- Task Progress (если Focus Chain включен)
- Feedback component (если Focus Chain включен)
- Act vs Plan Mode component

**Динамические данные:**
- `{{CWD}}` - текущая директория
- `{{os}}`, `{{ide}}`, `{{shell}}` - системная информация
- `{{MCP_SERVERS_LIST}}` - список подключенных MCP серверов
- `{{CUSTOM_INSTRUCTIONS}}` - пользовательские правила

#### 3.3 Prepare Messages
**Добавляемые данные:**
- `environment_details` - структура файлов, активные терминалы
- `task_progress` - чек-лист задач (если Focus Chain)

#### 3.6 Tool Execution
**Промты результатов:**
- `formatResponse.toolResult()` - форматирование успешного результата
- `formatResponse.toolError()` - форматирование ошибки
- `formatResponse.toolDenied()` - когда пользователь отклонил действие

### Ключевые точки принятия решений

1. **Context Overflow Check (3.1):**
   ```
   if (totalTokens > maxTokens * 0.8) {
       trigger summarize_task prompt
   }
   ```

2. **Tool Validation:**
   ```
   if (mode === PLAN && tool not in PLAN_MODE_ALLOWED_TOOLS) {
       block tool execution
       return error to AI
   }
   ```

3. **Loop Continuation:**
   ```
   if (tool === "attempt_completion") {
       exit loop, show result
   } else if (tool === "ask_followup_question") {
       exit loop, wait for user response
   } else {
       continue loop with tool result
   }
   ```

### Файлы, участвующие в пайплайне

- `/src/core/Task.ts` - главный оркестратор
- `/src/core/prompts/system-prompt/registry/PromptBuilder.ts` - построение промта
- `/src/api/*` - API провайдеры (Anthropic, OpenAI, etc.)
- `/src/services/tool-executor/*` - выполнение инструментов
- `/src/services/context/ContextManager.ts` - управление контекстом
- `/src/shared/storage/MessageStateHandler.ts` - хранение сообщений

---

## Plan Mode Pipeline

**Файл:** `/src/core/Task.ts`

**Описание:** Режим планирования, где AI обсуждает подход к задаче перед выполнением.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────┐
│          USER SWITCHES TO PLAN MODE                         │
│          (via UI toggle or /plan command)                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│         1. Mode Change: ACT → PLAN                          │
│  • Update task state: mode = "plan"                         │
│  • Rebuild system prompt with PLAN MODE section            │
│  • Restrict available tools                                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│         2. System Prompt Changes                            │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  PLAN MODE Specific Instructions:                   │  │
│  │  • Goal: gather info and create detailed plan      │  │
│  │  • Available tools:                                 │  │
│  │    - plan_mode_respond (primary)                    │  │
│  │    - read_file                                      │  │
│  │    - list_files                                     │  │
│  │    - search_files                                   │  │
│  │    - list_code_definition_names                     │  │
│  │    - execute_command (read-only)                    │  │
│  │    - ask_followup_question                          │  │
│  │  • Blocked tools:                                   │  │
│  │    - write_to_file                                  │  │
│  │    - replace_in_file                                │  │
│  │    - attempt_completion                             │  │
│  │    - act_mode_respond                               │  │
│  └─────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│         3. Planning Workflow                                │
│                                                             │
│  ┌──────────────────┐                                      │
│  │ Information      │──> read_file, search_files          │
│  │ Gathering        │──> list_code_definition_names       │
│  └────────┬─────────┘                                      │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐                                      │
│  │ Clarification    │──> ask_followup_question            │
│  │ (if needed)      │<── User response                    │
│  └────────┬─────────┘                                      │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐                                      │
│  │ Plan Creation    │──> plan_mode_respond                │
│  │                  │    with detailed steps              │
│  └────────┬─────────┘                                      │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐                                      │
│  │ User Feedback    │<── User reviews plan                │
│  │ & Iteration      │──> Refine plan if needed            │
│  └────────┬─────────┘                                      │
│           │                                                 │
│           ▼                                                 │
│  ┌──────────────────┐                                      │
│  │ Approval         │                                      │
│  │ User switches    │                                      │
│  │ back to ACT MODE │                                      │
│  └──────────────────┘                                      │
└─────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│         4. Mode Change: PLAN → ACT                          │
│  • User switches to ACT MODE                                │
│  • If Focus Chain enabled: create task_progress checklist  │
│  • Rebuild system prompt for ACT MODE                       │
│  • All tools become available                               │
│  • Begin implementation following the plan                  │
└─────────────────────────────────────────────────────────────┘
```

### Промты в PLAN MODE

**Act vs Plan Mode Component:**
```
PLAN MODE: In this special mode, you have access to the plan_mode_respond tool.
- In PLAN MODE, the goal is to gather information and get context to create
  a detailed plan for accomplishing the task, which the user will review and
  approve before they switch you to ACT MODE to implement the solution.
- In PLAN MODE, when you need to converse with the user or present a plan,
  you should use the plan_mode_respond tool to deliver your response directly.
```

**Данные передаваемые между этапами:**
- **3.1 → 3.2:** Контекст из прочитанных файлов
- **3.2 → 3.3:** Вопросы для уточнения
- **3.3 → 3.4:** План в структурированном виде
- **3.4 → ACT MODE:** Чек-лист задач (task_progress)

---

## Deep Planning Pipeline

**Файл:** `/src/core/prompts/commands/deep-planning/`

**Описание:** Специальный режим для детального исследования кодовой базы перед планированием.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────┐
│      USER TRIGGERS /deepplan COMMAND                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    1. Detect Model Family & Load Variant                    │
│  • Check providerInfo.model.id                              │
│  • Select variant:                                          │
│    - Anthropic → anthropic.ts                               │
│    - OpenAI GPT-5 → gpt5.ts                                 │
│    - Google → gemini.ts                                     │
│    - Default → generic.ts                                   │
│  • Load <explicit_instructions type="deep-planning">        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    2. STEP 1: Silent Investigation                          │
│  • No commentary - just execute commands                    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Shell-Specific Commands (auto-detected):           │  │
│  │                                                      │  │
│  │  Bash/Zsh:                                          │  │
│  │  • find . -type f -name "*.py" | head -30          │  │
│  │  • grep -r "class\|def" --include="*.py"           │  │
│  │  • grep -r "import\|from" --include="*.py" | sort  │  │
│  │  • cat requirements.txt package.json Cargo.toml    │  │
│  │  • grep -r "TODO\|FIXME" --include="*.py"          │  │
│  │                                                      │  │
│  │  PowerShell:                                        │  │
│  │  • Get-ChildItem -Recurse -Include "*.py"         │  │
│  │  • Select-String -Pattern "class|def"              │  │
│  │  • Get-ChildItem -Recurse | Select-String import   │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                             │
│  • execute_command for each investigation command          │
│  • read_file for relevant source files                     │
│  • list_code_definition_names for structure                │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    3. STEP 2: Architecture Understanding                    │
│  • Synthesize findings                                      │
│  • Document using plan_mode_respond:                        │
│    - Code structure                                         │
│    - Where new functionality fits                           │
│    - Files to create/modify                                 │
│    - Dependencies & relationships                           │
│    - Potential challenges                                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    4. STEP 3: Implementation Plan                           │
│  • Create detailed step-by-step plan:                       │
│    - File-by-file breakdown                                 │
│    - Order of operations                                    │
│    - Testing strategy                                       │
│    - Edge cases                                             │
│  • Output via plan_mode_respond                             │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    5. STEP 4: User Approval                                 │
│  • Present plan to user                                     │
│  • Wait for approval                                        │
│  • Iterate if needed                                        │
│  • On approval: switch to ACT MODE                          │
│  • Create task_progress checklist from plan                │
└─────────────────────────────────────────────────────────────┘
```

### Промты Deep Planning

**Explicit Instructions:**
```xml
<explicit_instructions type="deep-planning">
Your task is to create a comprehensive implementation plan before writing any code.
This process has four distinct steps that must be completed in order.

Your behavior should be methodical and thorough - take time to understand the
codebase completely before making any recommendations. The quality of your
investigation directly impacts the success of the implementation.

## STEP 1: Silent Investigation
[Perform research without commentary...]

## STEP 2: Architecture Understanding
[Document your understanding...]

## STEP 3: Implementation Plan
[Create detailed plan...]

## STEP 4: User Approval
[Present and wait for approval...]
</explicit_instructions>
```

**Данные на каждом этапе:**
- **Step 1:** Command outputs, file contents, code definitions
- **Step 2:** Synthesized architecture document
- **Step 3:** Structured implementation plan
- **Step 4:** task_progress checklist for ACT MODE

---

## Context Management Pipeline

**Файл:** `/src/services/context/ContextManager.ts`, `/src/core/prompts/contextManagement.ts`

**Описание:** Автоматическое управление размером контекста при приближении к лимиту.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────┐
│         DURING RECURSIVE REQUEST LOOP                       │
│         (before building system prompt)                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    1. Token Usage Check                                     │
│  • ContextManager.calculateTokenUsage()                     │
│  • Count tokens in:                                         │
│    - System prompt                                          │
│    - All messages (user + assistant)                        │
│    - Tool results                                           │
│  • Get model's max token limit                              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
              ┌──────────┴──────────┐
              │ tokens > threshold? │
              └──────────┬──────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                  │
       YES                                NO
        │                                  │
        ▼                                  ▼
┌──────────────────┐              ┌──────────────────┐
│ Trigger          │              │ Continue         │
│ Summarization    │              │ Normal Flow      │
└────────┬─────────┘              └──────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│    2. Prepare for Summarization                             │
│  • Pause current request                                    │
│  • Save current state                                       │
│  • Inject summarize_task explicit_instructions              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    3. Send Summarize Task Prompt                            │
│                                                             │
│  <explicit_instructions type="summarize_task">             │
│    The current conversation is rapidly running out of      │
│    context. Now, your urgent task is to create a          │
│    comprehensive detailed summary...                        │
│                                                             │
│    Your summary should include:                            │
│    1. Primary Request and Intent                           │
│    2. Key Technical Concepts                               │
│    3. Files and Code Sections                              │
│    4. Problem Solving                                      │
│    5. Pending Tasks                                        │
│    6. Task Evolution                                       │
│    7. Current Work                                         │
│    8. Next Step                                            │
│    9. Required Files                                       │
│    10. Most recent user message context                    │
│                                                             │
│    Usage:                                                   │
│    <summarize_task>                                        │
│      <context>Your detailed summary</context>              │
│      <task_progress>checklist</task_progress>              │
│    </summarize_task>                                       │
│  </explicit_instructions>                                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    4. AI Creates Summary                                    │
│  • AI analyzes entire conversation history                  │
│  • Wraps analysis in <thinking> tags                        │
│  • Generates 10-section summary                             │
│  • Includes task_progress if Focus Chain enabled            │
│  • Calls summarize_task tool                                │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    5. Process Summary                                       │
│  • Extract summary content                                  │
│  • Save summary as new first message                        │
│  • Clear old message history                                │
│  • Keep only:                                               │
│    - Original user task                                     │
│    - Summary                                                │
│    - Last few messages (recent context)                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    6. User Confirmation                                     │
│  • Show summary to user                                     │
│  • User can:                                                │
│    - Accept → Send condense response prompt                │
│    - Reject → Keep full history, try different approach    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼ (if accepted)
┌─────────────────────────────────────────────────────────────┐
│    7. Continue with Condensed Context                       │
│  • Send condense response prompt:                           │
│    "It's crucial that you respond by ONLY asking the user  │
│     what you should work on next..."                        │
│  • AI asks user for next step                               │
│  • Resume normal task execution loop                        │
└─────────────────────────────────────────────────────────────┘
```

### Альтернативный путь: Legacy Truncation

```
┌─────────────────────────────────────────────────────────────┐
│    If Summarization Disabled or Failed                     │
│                                                             │
│  1. Keep first user message (original task)                │
│  2. Remove middle conversation history                      │
│  3. Keep last N messages for recent context                │
│  4. Insert context truncation notice:                       │
│     "[NOTE] Some previous conversation history...removed"  │
│  5. Continue with truncated history                         │
└─────────────────────────────────────────────────────────────┘
```

### Данные, сохраняемые в Summary

**Summary Structure:**
```typescript
{
  context: string, // 10-section detailed summary
  task_progress: string, // Markdown checklist (if Focus Chain)
  required_files: string[], // Files needed for next step
}
```

**Section Breakdown:**
1. Primary Request and Intent
2. Key Technical Concepts
3. Files and Code Sections
4. Problem Solving
5. Pending Tasks
6. Task Evolution (Original → Modifications → Current)
7. Current Work
8. Next Step (with verbatim quotes)
9. Required Files (relative paths)
10. Most Recent Message Context

---

## MCP Integration Pipeline

**Файл:** `/src/services/mcp/McpHub.ts`, `/src/core/prompts/system-prompt/components/mcp.ts`

**Описание:** Интеграция с внешними MCP (Model Context Protocol) серверами для расширения возможностей агента.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────┐
│         APPLICATION STARTUP / MCP CONFIG CHANGE             │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    1. McpHub Initialization                                 │
│  • Read MCP configuration from settings                     │
│  • For each configured server:                              │
│    - Parse transport type (stdio/SSE)                       │
│    - Parse command & args                                   │
│    - Create server instance                                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    2. Server Connection (per server)                        │
│                                                             │
│  ┌──────────────────────────────────────────┐              │
│  │  STDIO Transport:                        │              │
│  │  • spawn(command, args)                  │              │
│  │  • Connect stdin/stdout                  │              │
│  │  • Send initialize request               │              │
│  └──────────────────────────────────────────┘              │
│                                                             │
│  ┌──────────────────────────────────────────┐              │
│  │  SSE Transport:                          │              │
│  │  • HTTP GET to endpoint                  │              │
│  │  • Establish EventSource connection      │              │
│  │  • Send initialize handshake             │              │
│  └──────────────────────────────────────────┘              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    3. Discover Capabilities                                 │
│  • Receive server info response:                            │
│    {                                                        │
│      name: "server-name",                                   │
│      version: "1.0.0",                                      │
│      capabilities: {                                        │
│        tools: [...],                                        │
│        resources: [...],                                    │
│        resourceTemplates: [...]                             │
│      }                                                      │
│    }                                                        │
│  • Register server in McpHub registry                       │
│  • Mark status as "connected"                               │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    4. Include in System Prompt                              │
│  • PromptBuilder calls getMcp() component                   │
│  • Format MCP servers list:                                 │
│                                                             │
│    ## server-name (`command args`)                          │
│                                                             │
│    ### Available Tools                                      │
│    - tool_name: description                                 │
│      Input Schema: {json}                                   │
│                                                             │
│    ### Resource Templates                                   │
│    - uri_template (name): description                       │
│                                                             │
│    ### Direct Resources                                     │
│    - uri (name): description                                │
│                                                             │
│  • Inject into system prompt MCP SERVERS section            │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    5. Tool Execution Request                                │
│  • AI calls use_mcp_tool:                                   │
│    <use_mcp_tool>                                           │
│      <server_name>server-name</server_name>                 │
│      <tool_name>tool_name</tool_name>                       │
│      <arguments>{"key": "value"}</arguments>                │
│    </use_mcp_tool>                                          │
│                                                             │
│  • ToolExecutor routes to UseMcpToolHandler                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    6. MCP Tool Execution                                    │
│  • Validate server exists and is connected                  │
│  • Parse arguments JSON                                     │
│  • Send tool call to MCP server via transport:              │
│    {                                                        │
│      jsonrpc: "2.0",                                        │
│      method: "tools/call",                                  │
│      params: {                                              │
│        name: "tool_name",                                   │
│        arguments: {...}                                     │
│      }                                                      │
│    }                                                        │
│  • Set timeout (default 60s)                                │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    7. Receive & Format Result                               │
│  • Receive MCP server response:                             │
│    {                                                        │
│      jsonrpc: "2.0",                                        │
│      result: {                                              │
│        content: [{type: "text", text: "..."}]               │
│      }                                                      │
│    }                                                        │
│  • Extract content                                          │
│  • Format for AI:                                           │
│    "MCP Tool Result from server-name:                       │
│     [tool result content]"                                  │
│  • Return to main loop                                      │
└─────────────────────────────────────────────────────────────┘
```

### MCP Resource Access Flow

```
┌─────────────────────────────────────────────────────────────┐
│    AI calls access_mcp_resource                             │
│    <access_mcp_resource>                                    │
│      <server_name>server-name</server_name>                 │
│      <uri>resource://path/to/resource</uri>                 │
│    </access_mcp_resource>                                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    Send resource read request                               │
│    {                                                        │
│      jsonrpc: "2.0",                                        │
│      method: "resources/read",                              │
│      params: { uri: "resource://..." }                      │
│    }                                                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    Receive resource content                                 │
│    • Parse content (text/binary/json)                       │
│    • Format for AI context                                  │
│    • Return to main loop                                    │
└─────────────────────────────────────────────────────────────┘
```

### Данные в промте

**MCP Component в System Prompt:**
```
MCP SERVERS

The Model Context Protocol (MCP) enables communication between the system and
locally running MCP servers that provide additional tools and resources to
extend your capabilities.

# Connected MCP Servers

When a server is connected, you can use the server's tools via the `use_mcp_tool`
tool, and access the server's resources via the `access_mcp_resource` tool.

{{MCP_SERVERS_LIST}}  ← Динамически генерируется
```

---

## CLI Subagents Pipeline

**Файл:** `/src/services/subagents/SubagentHandler.ts`

**Описание:** Создание подагентов Cline для исследования кодовой базы в отдельных процессах.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────┐
│         AI DECIDES TO USE SUBAGENT                          │
│         (researching large codebase, 10+ files)             │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    1. Check if Subagents Enabled                            │
│  • Verify CLI installed: which cline                        │
│  • Check settings: subagentsEnabled = true                  │
│  • Check not already in subagent (prevent nesting)          │
│  • If all pass → proceed, else → error                      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    2. AI Calls execute_command                              │
│    <execute_command>                                        │
│      <command>cline "find all React components using        │
│               useState hook and list their names"           │
│      </command>                                             │
│    </execute_command>                                       │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    3. Command Transformation                                │
│  • Detect pattern: command starts with "cline"              │
│  • Extract prompt: "find all React components..."           │
│  • Transform command:                                       │
│    cline "prompt" →                                         │
│    cline --subagent                                         │
│          --task="prompt"                                    │
│          --cwd="$CWD"                                       │
│          --api-key="$KEY"                                   │
│          --model="$MODEL"                                   │
│          --max-tokens=4000                                  │
│          --no-interactive                                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    4. Spawn Subagent Process                                │
│  • spawn('cline', [...args])                                │
│  • Set environment variables                                │
│  • Mark as subagent to prevent nesting                      │
│  • Subagent starts own Task.startTask() loop                │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    5. Subagent Execution                                    │
│  • Subagent has own system prompt                           │
│  • BUT: CLI Subagents component is NOT included             │
│    (prevents recursive nesting)                             │
│  • Subagent can:                                            │
│    - read_file                                              │
│    - list_files                                             │
│    - search_files                                           │
│    - list_code_definition_names                             │
│    - execute_command (read-only)                            │
│  • Subagent CANNOT:                                         │
│    - write_to_file                                          │
│    - replace_in_file                                        │
│    - Create more subagents                                  │
│  • Subagent works until attempt_completion                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    6. Collect Subagent Output                               │
│  • Capture stdout/stderr from subagent                      │
│  • Wait for process exit                                    │
│  • Parse final output (attempt_completion result)           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    7. Return to Parent Agent                                │
│  • Format subagent result as command output:                │
│    "Subagent completed:                                     │
│     [subagent's research findings]"                         │
│  • Parent agent receives as execute_command result          │
│  • Parent agent continues with this information             │
└─────────────────────────────────────────────────────────────┘
```

### Промты для Subagent

**CLI Subagents Component (для родителя):**
```
USING THE CLINE CLI TOOL

The Cline CLI tool can be used to assign Cline AI agents with focused tasks.
This can be used to keep you focused by delegating information-gathering and
exploration to separate Cline instances.

Unless you are specifically asked to use this tool, only create agents when
it seems likely you may be exploring across 10 or more files.

Command Syntax:
```bash
cline "your prompt here"
```

Examples:
- cline "find all React components that use the useState hook"
- cline "analyze the authentication flow and provide a summary"
```

**Subagent НЕ получает:** CLI Subagents component (чтобы избежать рекурсии)

**Данные передаваемые:**
- **Parent → Subagent:** Task prompt, CWD, API credentials, model config
- **Subagent → Parent:** Research results, file lists, analysis

---

## Browser Action Pipeline

**Файл:** `/src/services/browser/BrowserManager.ts`

**Описание:** Управление Puppeteer-браузером для тестирования веб-приложений.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────┐
│         AI DECIDES TO USE BROWSER                           │
│         (testing web app, verifying UI)                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    1. Check Browser Support                                 │
│  • Verify supportsBrowserUse = true (from capabilities)     │
│  • Check browser not already running                        │
│  • If not supported → error                                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    2. AI Calls browser_action with "launch"                 │
│    <browser_action>                                         │
│      <action>launch</action>                                │
│      <url>http://localhost:3000</url>                       │
│    </browser_action>                                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    3. User Approval (if required)                           │
│  • Show user: "Allow browser launch?"                       │
│  • User approves → continue                                 │
│  • User denies → return toolDenied response                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    4. Launch Puppeteer Browser                              │
│  • puppeteer.launch({                                       │
│      headless: false,                                       │
│      defaultViewport: { width: 1280, height: 800 }          │
│    })                                                       │
│  • Create new page                                          │
│  • Set up console log capture                               │
│  • Navigate to URL                                          │
│  • Wait for page load                                       │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    5. Take Screenshot                                       │
│  • page.screenshot({ encoding: 'base64' })                  │
│  • Capture console logs                                     │
│  • Format result:                                           │
│    - Screenshot as base64 image                             │
│    - Console output (if any)                                │
│    - Success message                                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    6. Return to AI with Visual Context                      │
│  • AI receives:                                             │
│    - "Browser launched successfully"                        │
│    - Screenshot image                                       │
│    - Console logs                                           │
│  • AI can now see the page and decide next action           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    7. Subsequent Browser Actions                            │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Click Action:                                       │  │
│  │  <browser_action>                                    │  │
│  │    <action>click</action>                            │  │
│  │    <coordinate>500,300</coordinate>                  │  │
│  │  </browser_action>                                   │  │
│  │  → page.mouse.click(500, 300)                        │  │
│  │  → Take new screenshot                               │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Type Action:                                        │  │
│  │  <browser_action>                                    │  │
│  │    <action>type</action>                             │  │
│  │    <text>test@example.com</text>                     │  │
│  │  </browser_action>                                   │  │
│  │  → page.keyboard.type("test@example.com")            │  │
│  │  → Take new screenshot                               │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Navigate Action:                                    │  │
│  │  <browser_action>                                    │  │
│  │    <action>navigate</action>                         │  │
│  │    <url>http://localhost:3000/about</url>            │  │
│  │  </browser_action>                                   │  │
│  │  → page.goto(url)                                    │  │
│  │  → Take new screenshot                               │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Scroll Action:                                      │  │
│  │  <browser_action>                                    │  │
│  │    <action>scroll</action>                           │  │
│  │    <coordinate>0,500</coordinate>                    │  │
│  │  </browser_action>                                   │  │
│  │  → page.evaluate(scrollBy(0, 500))                   │  │
│  │  → Take new screenshot                               │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Close Action:                                       │  │
│  │  <browser_action>                                    │  │
│  │    <action>close</action>                            │  │
│  │  </browser_action>                                   │  │
│  │  → browser.close()                                   │  │
│  │  → Clean up resources                                │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Промты браузера в Rules

**Browser Rules:**
```
- The user may ask generic non-development tasks, such as "what's the latest
  news" or "look up the weather in San Diego", in which case you might use
  the browser_action tool to complete the task if it makes sense to do so.
```

**Browser Wait Rules:**
```
- It is critical you wait for the user's response after each tool use.
  Then if you want to test your work, you might use browser_action to launch
  the site, wait for the user's response confirming the site was launched
  along with a screenshot, then perhaps e.g., click a button to test
  functionality if needed.
```

**Данные на каждом действии:**
- **Every action:** Screenshot (base64), Console logs, Success/error message
- **AI receives:** Visual feedback for decision-making

---

## Tool Execution Pipeline

**Файл:** `/src/services/tool-executor/ToolCoordinator.ts`, `/src/services/tool-executor/handlers/*`

**Описание:** Координация выполнения всех инструментов через паттерн Coordinator.

### ASCII-схема

```
┌─────────────────────────────────────────────────────────────┐
│         AI RESPONSE WITH TOOL CALL                          │
│         (parsed from XML or native format)                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    1. ToolCoordinator.execute()                             │
│  • Receives:                                                │
│    - toolName: string                                       │
│    - parameters: Record<string, any>                        │
│    - context: TaskContext                                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    2. Validation Layer                                      │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Check 1: Tool Exists?                               │  │
│  │  • Lookup in handler registry (20+ handlers)         │  │
│  │  • If not found → return error                       │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Check 2: Mode Restrictions                          │  │
│  │  • If PLAN MODE:                                     │  │
│  │    - Allow: plan_mode_respond, read_file,           │  │
│  │             list_files, search_files,                │  │
│  │             list_code_definition_names               │  │
│  │    - Block: write_to_file, replace_in_file,         │  │
│  │             attempt_completion, act_mode_respond     │  │
│  │  • If ACT MODE: all tools allowed                    │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Check 3: Required Parameters                        │  │
│  │  • Validate all required params present              │  │
│  │  • If missing → return missingToolParameterError     │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Check 4: Too Many Mistakes?                         │  │
│  │  • Track consecutive errors                          │  │
│  │  • If > threshold → inject user feedback            │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    3. Route to Handler                                      │
│  • Dispatch based on toolName:                              │
│                                                             │
│    File Operations:                                         │
│    • read_file → ReadFileHandler                            │
│    • write_to_file → WriteToFileHandler                     │
│    • replace_in_file → ReplaceInFileHandler                 │
│    • list_files → ListFilesHandler                          │
│                                                             │
│    Code Analysis:                                           │
│    • search_files → SearchFilesHandler                      │
│    • list_code_definition_names → ListCodeDefHandler       │
│                                                             │
│    Commands:                                                │
│    • execute_command → ExecuteCommandHandler                │
│                                                             │
│    Completion:                                              │
│    • attempt_completion → AttemptCompletionHandler          │
│    • ask_followup_question → AskFollowupHandler             │
│                                                             │
│    Mode-Specific:                                           │
│    • act_mode_respond → ActModeRespondHandler               │
│    • plan_mode_respond → PlanModeRespondHandler             │
│                                                             │
│    MCP:                                                     │
│    • use_mcp_tool → UseMcpToolHandler                       │
│    • access_mcp_resource → AccessMcpResourceHandler         │
│                                                             │
│    Browser:                                                 │
│    • browser_action → BrowserActionHandler                  │
│                                                             │
│    Special:                                                 │
│    • summarize_task → SummarizeTaskHandler                  │
│    • new_task → NewTaskHandler                              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    4. Handler Execution                                     │
│  • Each handler implements ToolHandler interface:           │
│    interface ToolHandler {                                  │
│      execute(params, context): Promise<ToolResult>          │
│    }                                                        │
│  • Handler performs specific logic                          │
│  • May require user approval (some tools)                   │
│  • May call external services (MCP, browser)                │
│  • May modify filesystem                                    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    5. Format Result                                         │
│  • Handler returns ToolResult:                              │
│    {                                                        │
│      success: boolean,                                      │
│      content: string,                                       │
│      images?: string[],  // Screenshots, charts            │
│      requiresUserResponse?: boolean                         │
│    }                                                        │
│  • Coordinator formats for AI:                              │
│    - Native: Use tool_result content block                  │
│    - XML: Wrap in formatted text                            │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│    6. Return to Main Loop                                   │
│  • Result appended to conversation                          │
│  • If tool = attempt_completion → exit loop                 │
│  • If tool = ask_followup_question → wait for user          │
│  • Otherwise → continue loop with result as context         │
└─────────────────────────────────────────────────────────────┘
```

### Handler Registry (20+ Handlers)

```typescript
const TOOL_HANDLERS = {
  // File Operations
  read_file: ReadFileHandler,
  write_to_file: WriteToFileHandler,
  replace_in_file: ReplaceInFileHandler,
  list_files: ListFilesHandler,

  // Code Analysis
  search_files: SearchFilesHandler,
  list_code_definition_names: ListCodeDefinitionNamesHandler,

  // Execution
  execute_command: ExecuteCommandHandler,

  // Completion
  attempt_completion: AttemptCompletionHandler,
  ask_followup_question: AskFollowupQuestionHandler,

  // Mode-Specific
  act_mode_respond: ActModeRespondHandler,
  plan_mode_respond: PlanModeRespondHandler,

  // MCP
  use_mcp_tool: UseMcpToolHandler,
  access_mcp_resource: AccessMcpResourceHandler,
  load_mcp_documentation: LoadMcpDocumentationHandler,

  // Browser
  browser_action: BrowserActionHandler,

  // Web
  web_fetch: WebFetchHandler,

  // Special
  summarize_task: SummarizeTaskHandler,
  new_task: NewTaskHandler,
}
```

### Данные на каждом этапе

**2. Validation:**
- Input: toolName, parameters, mode, context
- Output: Valid | Error (mode restriction, missing param, etc.)

**4. Handler Execution:**
- Input: Validated parameters, context
- Process: File I/O, command execution, API calls, etc.
- Output: ToolResult with success/failure

**5. Format Result:**
- Input: ToolResult
- Transform: Add images, format text, inject prompts (if error)
- Output: Formatted message for AI

---

## Заключение

Все пайплайны Cline связаны через главный цикл **recursivelyMakeClineRequests**, который:

1. **Строит контекст** - Собирает System Prompt из компонентов
2. **Отправляет запрос** - Стримит ответ от LLM API
3. **Парсит инструменты** - Извлекает tool calls из ответа
4. **Выполняет через Coordinator** - Dispatch к конкретным handlers
5. **Принимает решения** - Continue loop / Exit / Wait user
6. **Управляет контекстом** - Summarize при переполнении

### Ключевые точки интеграции

- **Plan Mode ↔ Deep Planning:** Deep Planning активируется в PLAN MODE
- **Context Management → Summarize:** Автоматически при переполнении
- **MCP → Tool Execution:** MCP tools выполняются через Coordinator
- **CLI Subagents → execute_command:** Специальная обработка `cline "..."` команд
- **Browser → Tool Execution:** browser_action handler управляет Puppeteer
- **All → Main Loop:** Все результаты возвращаются в recursivelyMakeClineRequests

**Всего задокументировано:** 8 основных пайплайнов, 20+ инструментов, 150+ промт-файлов

