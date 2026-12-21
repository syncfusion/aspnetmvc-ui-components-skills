---
name: syncfusion-aspnetmvc-ai-assistview
description: Implement the Syncfusion ASP.NET MVC AI AssistView component — a conversational AI chat interface with prompt/response rendering, prompt suggestions, connectors and skills in the prompt editor, custom views, toolbar customization, file attachments, speech-to-text, response metrics, AI backend integrations (Azure OpenAI, Gemini, Ollama, LiteLLM), generative UI cards, forms and buttons (`GenerativeUi`, `UiTemplates`), reasoning summaries (`ShowReasoning`, `Reasoning`), text-to-speech audio playback, human-in-the-loop tool approval, permission modes, agent and plan modes, multi-agent activity, checkpoints, conversation history and split view, citations, quoted replies, prompt history recall, answer feedback, budgets and usage, connectors and skills, MCP servers, voice mode, math (KaTeX) and Mermaid diagrams, and file previews. Use this skill when building AI chat UIs, integrating LLM backends, configuring assistant toolbars, customizing templates, rendering dynamic UI components, or handling voice input/output in ASP.NET MVC applications.
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# Syncfusion ASP.NET MVC AI AssistView

A full-featured conversational AI interface component for ASP.NET MVC. Renders prompt/response conversations, supports prompt suggestions, custom views, toolbar customization, file attachments, speech-to-text, and integrates with major AI backends.

## Documentation and Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- NuGet installation and namespace setup
- CDN stylesheet and script references
- ScriptManager registration
- Minimal `AIAssistView` render
- Wiring `PromptRequest` and `addPromptResponse`
- Configuring `PromptSuggestions` with matched responses

### Assist View Configuration
📄 **Read:** [references/assist-view-config.md](references/assist-view-config.md)
- Setting prompt text (`Prompt` property)
- Prompt placeholder text (`PromptPlaceholder`)
- Pre-loading prompt/response pairs (`Prompts` collection)
- Rendering markdown responses
- Prompt suggestions and suggestion headers
- Prompter avatar icon (`PromptIconCss`)
- Assistant icon (`AssistantIcon`) and response avatar (`ShowResponseAvatar`)
- Show/hide clear button (`ShowClearButton`)
- Scroll-to-bottom indicator (`EnableScrollToBottom`)

### Appearance
📄 **Read:** [references/appearance.md](references/appearance.md)
- Setting control width (`Width` property)
- Setting control height (`Height` property)
- Custom CSS class (`CssClass` property)

### Templates
📄 **Read:** [references/templates.md](references/templates.md)
- Banner template (`BannerTemplate`) — welcome notes, branding
- Prompt item template (`PromptItemTemplate`) — custom prompt bubbles
- Response item template (`ResponseItemTemplate`) — custom response bubbles
- Response animation template (`ResponseAnimationTemplate`) — custom loading indicator while response is being generated
- Prompt suggestion item template (`PromptSuggestionItemTemplate`)
- Footer template (`FooterTemplate`) — fully custom input area

### Toolbar Items
📄 **Read:** [references/toolbar-items.md](references/toolbar-items.md)
- Footer toolbar (send, attachment, positioning, custom items, ItemClick)
- Header toolbar items (iconCss, type, text, visible, disabled, tooltip, cssClass, align, tabIndex, template, ItemClicked)
- **Setting alignment** — change toolbar item alignment via `Align` property (`Left`, `Center`, `Right`)
- Built-in prompt toolbar (edit, copy) and response toolbar (copy, like, dislike)
- Custom prompt toolbar items (`PromptToolbarSettings`)
- Custom response toolbar items (`ResponseToolbarSettings`)
- **Regenerate Responses** — enable regenerate button, request alternative AI responses, navigate through multiple responses (`RegeneratedResponses` property)

### Generative UI
📄 **Read:** [references/generative-ui.md](references/generative-ui.md)
- Enable generative UI with `GenerativeUi` (bool)
- Register a template per UI spec type with `UiTemplates` (`{ [type]: string | Function }`)
- Read UI specs (`title`, `body`, `facts`, `fields`, `actions`) from the run stream `ui` events
- Track UI part status: `active`, `submitted`, `cancelled`
- Handle card and form actions with the `UiAction` event
- Configure AI system prompt for structured UI spec responses

### Chain of Thought and Reasoning
📄 **Read:** [references/chain-of-thoughts.md](references/chain-of-thoughts.md)
- Show the model's reasoning summary above answers with `ShowReasoning` (default `true`)
- Make the model think before answering with `Reasoning` (`true` or a token budget)
- Set the effort of reasoning models with `ReasoningEffort` (`minimal`, `low`, `medium`, `high`)
- Pass the summary and duration to `addPromptResponse(response, isFinalUpdate, details)` with `reasoning` and `reasoningDurationMs`
- Reasoning parts are `ReasoningPart` objects (`type: 'reasoning'`, `text`, `done`)

### Custom Views
📄 **Read:** [references/custom-views.md](references/custom-views.md)
- Adding views via `Views` collection
- View type (`Assist` vs `Custom`)
- View name, icon (`IconCss`), and `ViewTemplate`
- Setting active view (`ActiveView`)

### File Attachments
📄 **Read:** [references/file-attachments.md](references/file-attachments.md)
- Enabling attachments (`EnableAttachments`)
- Configuring `AttachmentSettings` (SaveUrl, RemoveUrl)
- Restricting file types (`AllowedFileTypes`)
- File size limit (`MaxFileSize`)
- Maximum attachment count (`MaximumCount`)

### Events
📄 **Read:** [references/events.md](references/events.md)
- `Created` — after control renders
- `PromptRequest` — when user submits a prompt
- `PromptChanged` — when prompt text changes
- Attachment events: `BeforeAttachmentUpload`, `AttachmentUploadSuccess`, `AttachmentUploadFailure`, `AttachmentRemoved`, `AttachmentRemoving`, `AttachmentClick`

### Methods
📄 **Read:** [references/methods.md](references/methods.md)
- `addPromptResponse(string)` — add response to last prompt
- `addPromptResponse(object)` — add new prompt+response pair
- `executePrompt(string)` — programmatically trigger a prompt

### AI Integrations & Speech
📄 **Read:** [references/ai-integrations.md](references/ai-integrations.md)
- Azure OpenAI integration (controller + view wiring)
- Gemini AI integration (`Mscc.GenerativeAI` NuGet)
- Ollama / local LLM integration (`Microsoft.Extensions.AI`)
- LiteLLM proxy integration (OpenAI-compatible API)
- **Speech-to-Text** (`SpeechToTextSettings`: enable, lang, buttonSettings, tooltipSettings, interimResults, events)
- **Text-to-Speech (TTS)** (`TextToSpeechSettings`: language, speechPitch, speechRate, volume, voice; enable via `e-assist-audio` toolbar icon)
- Streaming response pattern (character-by-character with `marked.js`)

### Response Metrics
📄 **Read:** [references/response-metrics.md](references/response-metrics.md)
- Showing the duration button and response details dialog with `ShowResponseMetrics` (default `true`)
- Passing `usage` and `timing` in the `details` argument of `addPromptResponse`
- Default behavior, edge cases and best practices for answer metrics

### Human-in-the-Loop Approval
📄 **Read:** [references/human-in-the-loop-approval.md](references/human-in-the-loop-approval.md)
- Permission mode button (`EnablePermissionMode`) and tool approval (`ToolApproval`)
- Editing tool arguments before approval (`AllowToolArgumentEditing`)
- Clarifying questions (`AskUser`, `QuestionAnswered`)

### Tool Activity Display
📄 **Read:** [references/tool-activity-display.md](references/tool-activity-display.md)
- Showing or hiding tool-call cards (`ShowToolCalls`)
- Running a tool inside a response (`executeTool`)

### Multi-Agent Activity
📄 **Read:** [references/multi-agent-activity.md](references/multi-agent-activity.md)
- Defining agents for multi-agent responses (`Agents`: `id`, `name`, `glyph`, `color`)
- Handing off between agents with `args.responseWriter.setResponseAgent`
- Tracking agent runs with `AgentActivity`

### Agent, Plan and Ask Modes
📄 **Read:** [references/agent-plan-ask-modes.md](references/agent-plan-ask-modes.md)
- Mode button with `AgentModeSettings.Enable` and `SelectedMode` (`Agent`, `Ask`, `Plan`)
- Custom agents (`AgentModeSettings.CustomAgents`)
- Tracking mode changes with `AgentModeChange`

### Plans, Checkpoints and Tool-Call Controls
📄 **Read:** [references/plans-checkpoints-tool-controls.md](references/plans-checkpoints-tool-controls.md)
- Agent plans (`Planning`, `ShowPlanProgress`, `PlanChanged`)
- Checkpoints and restore (`ShowCheckpoints`, `RestoreCheckpoint`, `CheckpointRestore`)
- Reviewing proposed changes with `DiffDecision`

### Auto and Bypass Modes
📄 **Read:** [references/auto-bypass-modes.md](references/auto-bypass-modes.md)
- Permission modes `Manual`, `Auto` and `Bypass` and what each one runs without asking

### Conversation History
📄 **Read:** [references/conversation-history.md](references/conversation-history.md)
- History panel (`ShowConversationHistory`, `ConversationHistory`, `ActiveConversationId`)
- Conversation methods and events (`CreateConversation`, `ConversationChanged`, `ConversationSave`)
- Storage with `ConversationStorage` and `PersistenceAdapter`
- Branching (`ForkConversation`, `GetBranches`) and export (`ExportConversation`)

### Split View
📄 **Read:** [references/split-view.md](references/split-view.md)
- Opening two conversations side by side from the history panel
- Pane limit and view changes (`ViewChange`)

### Sources and Citations
📄 **Read:** [references/sources-and-citations.md](references/sources-and-citations.md)
- Adding sources to a response (`Title`, `Url`, `Domain`, `Index`)
- Citation chips and `ShowCitations`
- External link confirmation (`ConfirmExternalLinks`, `TrustedLinkDomains`)

### Quote Selected Text
📄 **Read:** [references/quote-selected-text.md](references/quote-selected-text.md)
- Quoting text from a response and sending it with the prompt
- Setting the quote from code with `SetQuotedText`

### Prompt History Recall
📄 **Read:** [references/prompt-history-recall.md](references/prompt-history-recall.md)
- Recalling earlier prompts with Up and Down in the prompt input

### Answer Feedback
📄 **Read:** [references/answer-feedback.md](references/answer-feedback.md)
- Like and dislike buttons (`EnableFeedback`)
- Stored feedback fields and the `ResponseFeedback` event

### Smart Auto-Scroll
📄 **Read:** [references/smart-auto-scroll.md](references/smart-auto-scroll.md)
- Following a streaming response and pausing when the user scrolls up
- Scroll-to-bottom button (`EnableScrollToBottom`) and `ScrollToBottom`

### Math Equations
📄 **Read:** [references/math-equations.md](references/math-equations.md)
- LaTeX syntax rendered with KaTeX
- Loader function with `LibraryLoaders.katex`

### Mermaid Diagrams
📄 **Read:** [references/mermaid-diagrams.md](references/mermaid-diagrams.md)
- Mermaid code blocks rendered as diagram cards
- Loader function with `LibraryLoaders.mermaid`

### Agent and Model Settings
📄 **Read:** [references/agent-and-model-settings.md](references/agent-and-model-settings.md)
- Model picker (`Models`, `SelectedModel`, `ModelChange`)
- Context window indicator (`ContextWindowSettings`)
- Model capabilities (`ReasoningEffort`, `ShowReasoning`, `WebSearch`, `MaxTokens`)

### File Preview
📄 **Read:** [references/file-preview.md](references/file-preview.md)
- File cards and the preview pane by file type
- Adding a generated file with `addResponseFile`

### Budgets and Usage
📄 **Read:** [references/budgets-and-usage.md](references/budgets-and-usage.md)
- Token and cost limits (`BudgetSettings`) and `BudgetExceeded`
- Conversation usage (`getConversationUsage`) and response metrics

### Connectors and Skills
📄 **Read:** [references/connectors-and-skills.md](references/connectors-and-skills.md)
- Connectors, skills and composer tools
- Remote MCP servers and custom connectors (`AllowCustomConnectors`)

### Voice Mode
📄 **Read:** [references/voice-mode.md](references/voice-mode.md)
- Live voice conversation with `VoiceSettings` and `StartVoiceMode` / `StopVoiceMode`
- Tracking with `VoiceModeChange`

---

## Quick Start Example

```razor
@using Syncfusion.EJ2.InteractiveChat
@using Newtonsoft.Json

@{
    var suggestions = new List<StarterPrompt>
    {
        new StarterPrompt { Label = "Prioritize tasks", Prompt = "How do I prioritize my tasks?" },
        new StarterPrompt { Label = "Time management", Prompt = "How can I improve my time management skills?" }
    };
    var prompts = new[]
    {
        new { prompt = "How do I prioritize my tasks?",
              response = "Prioritize tasks by urgency and impact: tackle high-impact tasks first, delegate when possible, and break large tasks into smaller steps.",
              suggestions = new List<string>() }
    };
    var promptsJson = Html.Raw(JsonConvert.SerializeObject(prompts));
}

<div style="height: 350px; width: 650px;">
    @Html.EJS().AIAssistView("aiAssistView")
        .PromptSuggestions(suggestions)
        .PromptRequest("onPromptRequest")
        .Created("onCreated")
        .Render()
</div>

<script>
    var assistObj;
    var prompts = @Html.Raw(promptsJson);

    function onCreated() { assistObj = this; }

    function onPromptRequest(args) {
        setTimeout(function () {
            var found = prompts.find(p => p.prompt === args.prompt);
            var defaultResponse = 'Connect to your AI service for real-time responses.';
            assistObj.addPromptResponse(found ? found.response : defaultResponse);
        }, 2000);
    }
</script>
```

---

## Common Patterns

### Pattern: Streaming Response with Markdown
```javascript
// Include marked.js: <script src="https://cdn.jsdelivr.net/npm/marked@latest/marked.min.js"></script>
async function streamResponse(responseText) {
    let current = '';
    let i = 0;
    while (i < responseText.length) {
        current += responseText[i++];
        if (i % 10 === 0 || i === responseText.length) {
            assistObj.addPromptResponse(marked.parse(current), i === responseText.length);
            assistObj.scrollToBottom();
        }
        await new Promise(r => setTimeout(r, 15));
    }
}
```

### Pattern: Server-side AI Proxy (controller)
```csharp
[HttpPost]
public async Task<IActionResult> GetAIResponse([FromBody] PromptRequest request)
{
    if (string.IsNullOrEmpty(request?.Prompt))
        return BadRequest("Prompt cannot be empty.");
    // Call AI provider and return Json(responseText)
}
public class PromptRequest { public string Prompt { get; set; } }
```

### Pattern: Reset conversation on toolbar click
```javascript
function toolbarItemClicked(args) {
    if (args.item.iconCss === 'e-icons e-refresh') {
        assistObj.prompts = [];
        assistObj.promptSuggestions = suggestions;
    }
}
```

---

## Key Properties at a Glance

| Property | Type | Description |
|---|---|---|
| `Prompt` | string | Pre-set prompt text |
| `PromptPlaceholder` | string | Textarea placeholder (default: "Type prompt for assistance...") |
| `Prompts` | collection | Pre-loaded prompt/response data; supports `regeneratedResponses` for alternative responses |
| `PromptSuggestions` | `List<StarterPrompt>` | Suggestion chips shown to user (`Label` = chip text, `Prompt` = text sent) |
| `GenerativeUi` | bool | Lets the model show cards, forms and buttons (default: `null`, uses the provider option) ([Generative UI](references/generative-ui.md)) |
| `UiTemplates` | object | Template per UI spec type, `{ [type]: string \| Function }` ([Generative UI](references/generative-ui.md)) |
| `Reasoning` / `ShowReasoning` | bool or int / bool | Thinking `true` or token budget; shows the reasoning summary (default: `ShowReasoning` `true`) ([Chain of Thought and Reasoning](references/chain-of-thoughts.md)) |
| `PromptSuggestionsHeader` | string | Header above suggestion chips |
| `PromptIconCss` | string | CSS class for prompter avatar |
| `AssistantIcon` | string | Assistant icon: an image URL or icon CSS classes; empty shows the default icon |
| `ShowResponseAvatar` | bool | Shows or hides the avatar next to each response (default: `true`) |
| `ShowClearButton` | bool | Show clear button in textarea (default: false) |
| `EnableScrollToBottom` | bool | Show scroll-to-bottom icon (default: true) |
| `Width` / `Height` | string | Control dimensions (default: 100%) |
| `CssClass` | string | Custom CSS class for theming |
| `ActiveView` | int | Zero-based index of active view (default: 0) |
| `EnableAttachments` | bool | Enable file attachment button (default: false) |
| `ResponseToolbarSettings.Items` | collection | Response toolbar buttons; can include `e-assist-regenerate` (regenerate) and `e-assist-audio` (text-to-speech) |
| `TextToSpeechSettings` | object | Configure TTS behavior: `Language`, `SpeechPitch`, `SpeechRate`, `Volume`, `Voice` |
| `ShowResponseMetrics` | bool | Shows the duration button and response details (usage and timing) under each answer; default `true` ([Response Metrics](references/response-metrics.md)) |
| `AssistantIcon` / `ShowResponseAvatar` | string / bool | Assistant icon (URL or icon CSS classes) and the response avatar toggle ([Configuration](references/assist-view-config.md)) |
| `Models` / `SelectedModel` | collection / string | Model picker options and the selected model id ([Agent and Model Settings](references/agent-and-model-settings.md)) |
| `AgentModeSettings` | object | Mode button (`Enable`), `SelectedMode`, `CustomAgents` ([Agent, Plan and Ask Modes](references/agent-plan-ask-modes.md)) |
| `Agents` | collection | Agents of multi-agent responses ([Multi-Agent Activity](references/multi-agent-activity.md)) |
| `Planning` / `ShowPlanProgress` | object / bool | Agent plans and plan progress ([Plans, Checkpoints and Tool-Call Controls](references/plans-checkpoints-tool-controls.md)) |
| `ShowToolCalls` / `AllowToolArgumentEditing` | bool | Tool-call cards and argument editing ([Tool Activity Display](references/tool-activity-display.md)) |
| `ShowCheckpoints` | bool | Checkpoints and `/rewind` (default: false) ([Plans, Checkpoints and Tool-Call Controls](references/plans-checkpoints-tool-controls.md)) |
| `EnablePermissionMode` | bool | Permission mode button, default `Manual` (default: false) ([Auto and Bypass Modes](references/auto-bypass-modes.md)) |
| `AskUser` | object | Clarifying question support; `null` uses the provider option ([Human-in-the-Loop Approval](references/human-in-the-loop-approval.md)) |
| `BudgetSettings` | object | Token and cost limits: `MaxResponseTokens`, `MaxResponseCost`, `MaxConversationTokens`, `MaxConversationCost`, `WarnAt`, `Currency` ([Budgets and Usage](references/budgets-and-usage.md)) |
| `ShowResponseMetrics` | bool | Duration and token usage under responses (default: true) ([Budgets and Usage](references/budgets-and-usage.md)) |
| `VoiceSettings` | object | Voice mode (`Enable`, `Language`, `SpeechRate`, `SilenceTimeout`, `AllowBargeIn`) ([Voice Mode](references/voice-mode.md)) |
| `ShowConversationHistory` | bool | Conversation history panel (default: false) ([Conversation History](references/conversation-history.md)) |
| `ConversationHistory` / `ActiveConversationId` | collection / string | Earlier conversations and the open conversation id ([Conversation History](references/conversation-history.md)) |
| `ConversationStorage` | enum | `Memory`, `LocalStorage` or `Auto` (default: `Auto`) ([Conversation History](references/conversation-history.md)) |
| `PersistenceAdapter` | object | Own storage for conversations; overrides `ConversationStorage` ([Conversation History](references/conversation-history.md)) |
| `AllowConversationBranching` / `AllowConversationExport` / `AllowTemporaryChat` | bool | Branching, export and temporary chat (default: true) ([Conversation History](references/conversation-history.md)) |
| `ShowCitations` / `ConfirmExternalLinks` / `TrustedLinkDomains` | bool / bool / array | Citation chips and external link confirmation ([Sources and Citations](references/sources-and-citations.md)) |
| `Connectors` / `Skills` / `ComposerTools` / `McpServers` | collection | Connectors, skills, composer toggles and remote MCP servers ([Connectors and Skills](references/connectors-and-skills.md)) |
| `AllowCustomConnectors` | bool | Users add remote MCP servers (default: false) ([Connectors and Skills](references/connectors-and-skills.md)) |
| `EnableFeedback` | bool | Like and dislike buttons on responses (default: true) ([Answer Feedback](references/answer-feedback.md)) |
| `LibraryLoaders` | object | Loaders for `katex` and `mermaid` ([Math Equations](references/math-equations.md), [Mermaid Diagrams](references/mermaid-diagrams.md)) |
| `ReasoningEffort` / `ShowReasoning` / `WebSearch` / `ImageGeneration` / `MaxTokens` / `MaxToolRounds` / `TopK` | mixed | Model capabilities; `null` uses the provider option ([Agent and Model Settings](references/agent-and-model-settings.md)) |
| `ContextWindowSettings` | object | Context window indicator: `Enable`, `DefaultContextWindow`, `WarningThreshold`, `NearFullThreshold` ([Agent and Model Settings](references/agent-and-model-settings.md)) |

## Key Events

| Event | Trigger |
|---|---|
| `Created` | Control fully rendered |
| `PromptRequest` | User submits a prompt |
| `PromptChanged` | Prompt textarea text changes |
| `BeforeAttachmentUpload` | Before file upload begins |
| `AttachmentUploadSuccess` | File uploaded successfully |
| `AttachmentUploadFailure` | File upload failed |
| `AttachmentRemoved` | Attachment removed |
| `AttachmentRemoving` | Attachment is being removed (pre-removal hook) |
| `ToolApproval` | User decides on a tool call ([Human-in-the-Loop Approval](references/human-in-the-loop-approval.md)) |
| `QuestionAnswered` | User answers or skips a clarifying question ([Human-in-the-Loop Approval](references/human-in-the-loop-approval.md)) |
| `AgentModeChange` / `AgentActivity` | Mode selected; agent run or hand-off ([Agent, Plan and Ask Modes](references/agent-plan-ask-modes.md), [Multi-Agent Activity](references/multi-agent-activity.md)) |
| `PlanChanged` | Plan created, updated, approved, edited or rejected ([Plans, Checkpoints and Tool-Call Controls](references/plans-checkpoints-tool-controls.md)) |
| `CheckpointRestore` / `DiffDecision` | Checkpoint restore (cancelable); diff accepted or rejected ([Plans, Checkpoints and Tool-Call Controls](references/plans-checkpoints-tool-controls.md)) |
| `BudgetExceeded` | Token or cost limit reached ([Budgets and Usage](references/budgets-and-usage.md)) |
| `ModelChange` | Model changed ([Agent and Model Settings](references/agent-and-model-settings.md)) |
| `ViewChange` / `ConversationChanged` / `ConversationSave` / `ConversationsCleared` / `ConversationForked` | Conversation and view changes ([Conversation History](references/conversation-history.md)) |
| `MentionSelect` | Connector or skill selected ([Connectors and Skills](references/connectors-and-skills.md)) |
| `CustomConnectorAdd` | User adds a custom MCP connector ([Connectors and Skills](references/connectors-and-skills.md)) |
| `ResponseFeedback` | User rates a response ([Answer Feedback](references/answer-feedback.md)) |
| `VoiceModeChange` | Voice mode starts or ends ([Voice Mode](references/voice-mode.md)) |
| `AssistEvent` | Every runtime event, including `renderError` for KaTeX and Mermaid ([Math Equations](references/math-equations.md)) |
| `SteerRequest` | Message sent to a running response, when handled ([Assist View Configuration](references/assist-view-config.md)) |

## Key Methods

| Method | Description |
|---|---|
| `assistObj.addPromptResponse('text')` | Add string response to last prompt |
| `assistObj.addPromptResponse({prompt, response})` | Add new prompt+response pair |
| `assistObj.executePrompt('text')` | Programmatically submit a prompt |
| `assistObj.scrollToBottom()` | Scroll conversation to bottom |
| `assistObj.restoreCheckpoint(id)` | Restore a checkpoint of the open conversation |
| `assistObj.executeTool(...)` | Run a tool from `Tools` inside the running response |
| `assistObj.setQuotedText(text, sourceMessageId)` | Set the quote in the prompt (`null` clears) ([Quote Selected Text](references/quote-selected-text.md)) |
| `assistObj.addResponseFile({name, size, mimeType, url})` | Add a file card to the running response ([File Preview](references/file-preview.md)) |
| `assistObj.getConversationUsage()` | Usage of the open conversation ([Budgets and Usage](references/budgets-and-usage.md)) |
| `assistObj.startVoiceMode()` / `stopVoiceMode()` | Start or end a voice conversation ([Voice Mode](references/voice-mode.md)) |
| `assistObj.createConversation()` / `selectConversation(id)` / `deleteConversation(id)` / `deleteAllConversations()` | Conversation management ([Conversation History](references/conversation-history.md)) |
| `assistObj.forkConversation()` / `getBranches()` / `openBranchList()` / `exportConversation()` | Branching and export ([Conversation History](references/conversation-history.md)) |
| `assistObj.clearQueue()` | Remove queued messages of the open conversation ([Assist View Configuration](references/assist-view-config.md)) |
