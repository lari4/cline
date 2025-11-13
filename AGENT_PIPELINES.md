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

