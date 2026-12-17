# AI Assist in the ASP.NET MVC Modern Rich Text Editor

AI Assist adds an AI Chat panel in the editor sidebar and an AI quick actions menu (improve, summarize, translate, change tone, ...). Responses can be inserted at the cursor or replace the selection. The chat UI comes from `@syncfusion/ej2-interactive-chat` (exposed in the browser as `ej.interactivechat`); you supply the AI provider (transport) that talks to YOUR server.

## Table of Contents
- [Setup: extension, toolbar items, provider](#setup-extension-toolbar-items-provider)
- [AiAssistSettings reference](#aiassistsettings-reference)
- [Connect a backend securely (proxy pattern)](#connect-a-backend-securely-proxy-pattern)
- [Quick actions](#quick-actions)
- [Models, skills, connectors and prompt suggestions](#models-skills-connectors-and-prompt-suggestions)
- [Chat history and persistence](#chat-history-and-persistence)
- [Attachments](#attachments)
- [Send prompts programmatically: executeAIPrompt](#send-prompts-programmatically-executeaiprompt)
- [Events](#events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Setup: extension, toolbar items, provider

- **Extension:** `EditorExtension.AiAssist`. It is included in `EditorExtension.Standard`; with `EditorExtension.Basic` (or a custom list) add it explicitly. Listing it twice next to `EditorExtension.Standard` is harmless.
- **Toolbar items** (not in the default toolbar; add them yourself):

| Toolbar item | Action |
|---|---|
| `AIAssist` | Opens/closes the AI Chat panel in the sidebar |
| `AIQuickActions` | Opens the AI quick actions dropdown (localized label "AI Commands") |

- **Provider:** `AiAssistSettings.Provider` is required. Without it every prompt fails with error code `no_provider` (raised through `AiResponseError`). The provider is a client-side object, so assign it in the `Created` event handler and call `editor.dataBind()`.
- **Scripts:** the provider classes (`OpenAIProvider`, `CallbackTransport`, `LocalPersistence`) come from the Syncfusion interactive chat script, available on the page as `ej.interactivechat`. Load it with the editor script in `_Layout.cshtml`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.toolbarSettingsItems = new string[] {
        "AIQuickActions", "AIAssist", "|", "Undo", "Redo", "|", "Bold", "Italic", "Underline"
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.AiAssist })
    .AiAssistSettings(e => e.SelectedModel("gpt-4o"))
    .ToolbarSettings(e => e.Items(ViewBag.toolbarSettingsItems))
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        // The URL is YOUR server endpoint. It adds the API key; the browser never sees it.
        editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/responses' });
        editor.dataBind();
    }
</script>
```

Theme CSS (in the `<head>` of `_Layout.cshtml`): use the theme stylesheet of the Modern Rich Text Editor, as in the getting started guide.

## AiAssistSettings reference

Configured with a lambda: `.AiAssistSettings(e => { e.SelectedModel("gpt-4o"); e.EnableHistory(true); })`.

| Property | Type | Default | Description |
|---|---|---|---|
| `Provider` | transport object (client side) | `null` | AI provider that answers prompts, e.g. `new ej.interactivechat.OpenAIProvider({ url })` or a `CallbackTransport`. Required |
| `Models` | array of model objects | `[]` | Models in the model picker of the prompt input. Empty hides the picker |
| `SelectedModel` | string | `''` | Id of the model selected by default; empty uses the provider default |
| `Skills` | array of skill objects | `[]` | Skills in the prompt `+` menu and the Skills & connectors view |
| `Connectors` | array of connector objects | `[]` | Connectors (tool groups) in the prompt `+` menu and the Skills & connectors view |
| `AllowCustomConnectors` | boolean | `false` | Lets users add their own remote MCP servers in Skills & connectors |
| `PromptSuggestions` | string array | `null` | Suggestions in an empty conversation. `null` = built-in (Summarize, Translate, Analyze, Create a task tracker); empty array = none |
| `PromptPlaceholder` | string | `''` | Prompt input placeholder; empty = localized default ("Ask AI about this document") |
| `EnableHistory` | boolean | `true` | Shows the History button and view |
| `PersistenceAdapter` | persistence object (client side) | `null` | Storage for conversations, drafts and preferences. `null` = browser storage |
| `EnableSpeechToText` | boolean | `false` | Dictation button in the prompt input |
| `DisclaimerContent` | string | `''` | Text under the prompt input; empty = localized default ("AI can make mistakes. Review before inserting.") |
| `QuickActions` | array of quick action objects | `null` | Items of the `AIQuickActions` dropdown. `null` = built-in list; empty array = empty dropdown |
| `AttachmentSettings` | object | see below | Files attached to prompts |

`AttachmentSettings`:

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | boolean | `true` | Shows "Add photos & files" in the `+` menu and allows paste/drop of files |
| `allowedFileTypes` | string | `''` | Comma-separated extensions (`.pdf,.png`), MIME types or patterns (`image/*`). Empty = built-in list |
| `maxFileSize` | number | `20971520` (20 MB) | Largest file in bytes |
| `maximumCount` | number | `5` | Most files per prompt |

Component-level members related to AI Assist (on the editor, not inside `AiAssistSettings`): `BeforeAIPromptSend` (event), `AiResponseError` (event), `BeforeCommandExecute` with command `'insertAIContent'` (event), and the client method `executeAIPrompt(prompt, context?)`.

Note: transport, model, skill, connector and persistence classes are defined in `@syncfusion/ej2-interactive-chat`. The shapes used below are the ones the product's own demo and tests use.

## Connect a backend securely (proxy pattern)

**Never put an OpenAI / Azure OpenAI / any provider API key in a view, script or `localStorage`.** Everything sent to the browser is public. Point the provider at your own MVC action; the action authenticates the user, adds the key, and calls the AI service.

```
Browser (RichTextEditorUI) --> /api/ai/... (your MVC/Web API action: auth, rate limit, key) --> OpenAI / Azure OpenAI / other
```

### Option A: OpenAIProvider pointed at your proxy

The built-in provider sends OpenAI-style requests to `url`; your server forwards them with the key.

```javascript
var provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/responses', defaultModel: 'gpt-4.1-mini' });
```

Note: `url` is confirmed by the user guide; `defaultModel` and the endpoint name `/api/ai/responses` come from the product demo, which suggests the provider speaks the OpenAI Responses API format. The exact request/stream format is defined by `@syncfusion/ej2-interactive-chat`; confirm it in that package's documentation before writing a pass-through proxy. When you cannot confirm it, use Option B, where you own the wire format.

Pass-through proxy sketch (ASP.NET MVC controller, `[Authorize]` protects it, key read from server configuration):

```csharp
using System.Configuration;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using System.Web.Mvc;

[Authorize]
public class AiController : Controller
{
    private static readonly HttpClient Client = new HttpClient();

    [HttpPost]
    [ValidateInput(false)]
    public async Task<ActionResult> Responses()
    {
        string body;
        using (var reader = new System.IO.StreamReader(Request.InputStream))
        {
            body = await reader.ReadToEndAsync();
        }
        // Optionally enforce a model allow-list and size limits on body here.
        var request = new HttpRequestMessage(HttpMethod.Post, "https://api.openai.com/v1/responses");
        request.Headers.Add("Authorization", "Bearer " + ConfigurationManager.AppSettings["OpenAIApiKey"]); // key stays on the server
        request.Content = new StringContent(body, Encoding.UTF8, "application/json");
        var upstream = await Client.SendAsync(request, HttpCompletionOption.ResponseHeadersRead);
        Response.StatusCode = (int)upstream.StatusCode;
        return new FileStreamResult(await upstream.Content.ReadAsStreamAsync(),
            upstream.Content.Headers.ContentType?.ToString() ?? "application/json");
    }
}
```

Store `OpenAIApiKey` outside source control (user secrets file referenced from `Web.config`, environment-backed configuration or a secret store).

### Option B: CallbackTransport with your own API contract (OpenAI, Azure OpenAI, anything)

Create a `CallbackTransport` and stream the reply into the run sink. You define the request JSON your server accepts, so the same client works with OpenAI, Azure OpenAI, a local model or an internal service.

Run sink members used by the product demo/tests: `started(id)`, `text(chunk)`, `error(message, code)`, `finish('complete' | 'stopped' | 'error')`, `cancelled` (boolean), `onCancel(callback)`. `request.history` is the conversation: items with `role` (`'user'`, ...) and `content`. When the prompt has editor context, the editor prepends it to the last user turn as `Document:\n"""\n<content>\n"""\n\n<prompt>`.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .AiAssistSettings(e => e.PromptSuggestions(new string[] { "Summarize this document", "Suggest a title", "List the action items" }))
    .ToolbarSettings(e => e.Items(new string[] { "AIQuickActions", "AIAssist", "|", "Bold", "Italic" }))
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.aiAssistSettings.provider = new ej.interactivechat.CallbackTransport(function (req, sink) {
            var controller = new AbortController();
            sink.onCancel(function () { controller.abort(); });
            sink.started('proxy');

            fetch('/Ai/Chat', {
                method: 'POST',
                credentials: 'same-origin',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    messages: (req.history || []).map(function (h) { return { role: h.role, content: h.content }; })
                }),
                signal: controller.signal
            }).then(function (response) {
                if (!response.ok || !response.body) {
                    sink.error('AI request failed (' + response.status + ')', response.status === 429 ? 'rate_limited' : 'http_' + response.status);
                    sink.finish('error');
                    return;
                }
                // Server streams plain text chunks.
                var reader = response.body.getReader();
                var decoder = new TextDecoder();
                function pump() {
                    return reader.read().then(function (result) {
                        if (result.done || sink.cancelled) {
                            sink.finish(sink.cancelled ? 'stopped' : 'complete');
                            return;
                        }
                        sink.text(decoder.decode(result.value, { stream: true }));
                        return pump();
                    });
                }
                return pump();
            }).catch(function (err) {
                if (sink.cancelled) {
                    sink.finish('stopped');
                } else {
                    sink.error(err.message, 'network_error');
                    sink.finish('error');
                }
            });
        });
        editor.dataBind();
    }
</script>
```

Server for Option B (ASP.NET MVC). It turns `{ messages }` into a chat completion and writes the text back. Choose OpenAI or Azure OpenAI through server configuration; keys never leave the server. This sketch returns the completed text in one response (the client appends it as one chunk); stream from the upstream if you need token-by-token output.

```csharp
using System.Collections.Generic;
using System.Configuration;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using System.Web.Mvc;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

[Authorize]
public class AiController : Controller
{
    private static readonly HttpClient Client = new HttpClient();

    public class ChatMessage { public string role { get; set; } public string content { get; set; } }
    public class ChatRequest { public List<ChatMessage> messages { get; set; } }

    [HttpPost]
    public async Task<ActionResult> Chat(ChatRequest model)
    {
        var messages = new List<ChatMessage> {
            new ChatMessage { role = "system", content = "You help edit documents. Answer in Markdown." }
        };
        if (model?.messages != null) { messages.AddRange(model.messages); }

        string endpoint = ConfigurationManager.AppSettings["AzureOpenAIEndpoint"];
        var request = new HttpRequestMessage(HttpMethod.Post, string.IsNullOrEmpty(endpoint)
            ? "https://api.openai.com/v1/chat/completions"
            : endpoint + "/openai/deployments/" + ConfigurationManager.AppSettings["AzureOpenAIDeployment"] +
              "/chat/completions?api-version=" + ConfigurationManager.AppSettings["AzureOpenAIApiVersion"]);
        if (string.IsNullOrEmpty(endpoint))
        {
            request.Headers.Add("Authorization", "Bearer " + ConfigurationManager.AppSettings["OpenAIApiKey"]);
        }
        else
        {
            request.Headers.Add("api-key", ConfigurationManager.AppSettings["AzureOpenAIApiKey"]);
        }
        request.Content = new StringContent(
            JsonConvert.SerializeObject(new { model = "gpt-4o-mini", messages }), Encoding.UTF8, "application/json");

        var upstream = await Client.SendAsync(request);
        if (!upstream.IsSuccessStatusCode)
        {
            return new HttpStatusCodeResult((int)upstream.StatusCode);
        }
        var json = JObject.Parse(await upstream.Content.ReadAsStringAsync());
        return Content((string)json["choices"][0]["message"]["content"], "text/plain");
    }
}
```

Responses are treated as Markdown and converted to HTML before insertion, so ask the model for Markdown.

## Quick actions

`QuickActions` replaces the built-in `AIQuickActions` menu. Each quick action object has:

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique id; reported as `quickAction` in `BeforeAIPromptSend` |
| `text` | string | Menu text |
| `iconCss` | string | Icon classes |
| `prompt` | string | Prompt sent. An item with neither `prompt` nor `items` opens AI Chat with the prompt input focused. Ignored when `items` is set |
| `context` | `'Auto'`, `'Selection'`, `'Document'` or `'None'` | Editor content sent. `'Selection'` items are disabled when nothing is selected |
| `skill` | string | Id of a skill from `AiAssistSettings.Skills` applied to the prompt |
| `items` | array of quick actions | Submenu |
| `separator` | boolean | Renders a separator line |

Built-in menu (when `QuickActions` is `null`): Ask AI; Chat commands (Summarize, Explain, Find action items, Suggest a title); Improve writing; Continue writing; Fix grammar & spelling; Adjust length (Make shorter, Make longer); Change tone (Professional, Casual, Friendly, Confident); Translate (English, French, German, Spanish, Hindi, Japanese). All built-ins use `context: 'Auto'`.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.quickActions = new object[] {
        new { id = "ask", text = "Ask AI", iconCss = "e-icons e-ai-chat" },
        new { id = "summarize", text = "Summarize", prompt = "Summarize the text", context = "Selection" },
        new {
            id = "tone",
            text = "Change tone",
            items = new object[] {
                new { id = "formal", text = "Formal", prompt = "Rewrite the text in a formal tone", context = "Selection" },
                new { id = "friendly", text = "Friendly", prompt = "Rewrite the text in a friendly tone", context = "Selection" }
            }
        },
        new { separator = true },
        new { id = "title", text = "Suggest a title", prompt = "Suggest a title for this document", context = "Document" },
        new { id = "legal", text = "Legal review", prompt = "Review this for legal risks", context = "Document", skill = "legal-review" }
    };
    ViewBag.skills = new object[] {
        new { id = "legal-review", name = "Legal review", description = "Flags risky clauses", sample = "Review this contract" }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.AiAssist })
    .AiAssistSettings(e => { e.QuickActions(ViewBag.quickActions); e.Skills(ViewBag.skills); })
    .ToolbarSettings(e => e.Items(new string[] { "AIQuickActions", "AIAssist" }))
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/responses' });
        editor.dataBind();
    }
</script>
```

## Models, skills, connectors and prompt suggestions

The AI Chat panel has three views: Chat, History and Skills & connectors.

**View (Index.cshtml)**

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@{
    ViewBag.models = new object[] {
        new { id = "gpt-4o", name = "GPT-4o" },
        new { id = "gpt-4o-mini", name = "GPT-4o mini" }
    };
    ViewBag.skills = new object[] {
        new { id = "proofread", name = "Proofread", description = "Fix spelling and grammar", sample = "Proofread the selection" },
        new { id = "outline", name = "Outline", description = "Turn notes into an outline", sample = "Outline this document" }
    };
    ViewBag.connectors = new object[] {
        new { id = "web", name = "Web search", description = "Search the public web", tools = new object[] { new { id = "search" } } }
    };
}

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .AiAssistSettings(e => {
        e.Models(ViewBag.models);
        e.SelectedModel("gpt-4o-mini");
        e.Skills(ViewBag.skills);
        e.Connectors(ViewBag.connectors);
        e.AllowCustomConnectors(false);
        e.PromptSuggestions(new string[] { "Summarize this document", "List the action items" });
        e.PromptPlaceholder("Ask about this contract");
        e.DisclaimerContent("AI output may be inaccurate. Review before inserting.");
        e.EnableSpeechToText(true);
    })
    .ToolbarSettings(e => e.Items(new string[] { "AIQuickActions", "AIAssist", "|", "Bold", "Italic" }))
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/responses' });
        editor.dataBind();
    }
</script>
```

Notes:
- Model, skill and connector field names above (`id`, `name`, `description`, `sample`, `tools`, and for remote connectors `serverUrl`, `status`) are taken from the product demo; they are defined by `@syncfusion/ej2-interactive-chat`.
- Skills and connectors are offered to the provider; whether a model actually uses tools depends on your provider and backend. The editor sends no requests of its own for them.
- `AllowCustomConnectors(true)` lets end users register arbitrary remote MCP servers; enable it only if your backend/provider is designed for it.

## Chat history and persistence

- `EnableHistory` (default `true`) shows the History view (search, rename, delete, clear all).
- By default conversations, drafts and preferences are kept in browser storage (keyed by the editor). Set `PersistenceAdapter` to change that, e.g. `new ej.interactivechat.LocalPersistence('my-app-ai-chats')` (as in the product demo), or your own persistence implementation that stores conversations on your server.
- Turn history off for privacy-sensitive apps with `EnableHistory(false)` (conversations may still be kept in the adapter; supply a non-persisting adapter if nothing may be stored).

```javascript
function onCreated() {
    var editor = document.getElementById('editor').ej2_instances[0];
    editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/responses' });
    editor.aiAssistSettings.persistenceAdapter = new ej.interactivechat.LocalPersistence('my-app-ai-chats');
    editor.dataBind();
}
```

## Attachments

The editor does not upload files. Attachments go to the `Provider` (its `upload` / `removeUpload`); the built-in providers keep the file in the browser and send it with the prompt. A custom provider can override both to store files on your server. `AttachmentSettings` only sets the limits the prompt input checks.

```cshtml
@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .AiAssistSettings(e => e.AttachmentSettings(new {
        enable = true,
        allowedFileTypes = ".pdf,.docx,image/*",
        maxFileSize = 5 * 1024 * 1024,   // 5 MB
        maximumCount = 3
    }))
    .Created("onCreated")
    .Render()
```

Disable attachments entirely with `new { enable = false }`.

## Send prompts programmatically: executeAIPrompt

`editor.executeAIPrompt(prompt, context)` opens AI Chat and sends the prompt. It requires the AI Assist extension to be loaded. `context` is optional and defaults to `'Auto'`.

| Context | Content sent |
|---|---|
| `'Auto'` | The selection when text is selected, otherwise the document |
| `'Selection'` | The selected text (plain text) |
| `'Document'` | The whole document: Markdown when `EditorExtension.Markdown` is loaded, otherwise plain text |
| `'None'` | No editor content |

AI is driven through `executeAIPrompt`; the `commands()` builder is for editing commands.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

<button id="summarize" type="button">Summarize</button>
<button id="fixSelection" type="button">Fix selection</button>

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(new string[] { "AIAssist", "|", "Bold", "Italic" }))
    .Created("onCreated")
    .Render()

<script>
    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/responses' });
        editor.dataBind();
    }

    document.getElementById('summarize').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].executeAIPrompt('Summarize this document', 'Document');
    });
    document.getElementById('fixSelection').addEventListener('click', function () {
        document.getElementById('editor').ej2_instances[0].executeAIPrompt('Fix grammar and spelling', 'Selection');
    });
</script>
```

## Events

All are bound on the component (not inside `AiAssistSettings`) by JS function name.

| Event | Raised | Arguments |
|---|---|---|
| `BeforeAIPromptSend` | Before a prompt is sent (from AI Chat, a quick action or `executeAIPrompt`). Cancelable | `prompt`, `context` (`type`: `'Selection'`, `'Document'` or `'None'`; `content`), `skill` (id or `''`), `connectors` (ids), `quickAction` (id or `''` when typed), `cancel` |
| `AiResponseError` | A response failed | `messageId`, `prompt`, `error` (message), `code` (e.g. `rate_limited`, `no_provider`) |
| `BeforeCommandExecute` with `command === 'insertAIContent'` | Before a response is inserted (Insert / Replace buttons). Cancelable; `value` may be changed | `value`: `content` (HTML), `mode` (`'Insert'` or `'Replace'`), `messageId`; plus `cancel`, `source`, `isInteracted` |
| `CommandExecuted` with `command === 'insertAIContent'` | After insertion | `status`, `documentChanged`, `value` |

`args.context.content` can be edited in `BeforeAIPromptSend` (redact data, trim size), and setting `args.context.type = 'None'` sends no editor content.

```cshtml
@using Syncfusion.EJ2.RichTextEditorUI

@Html.EJS().RichTextEditorUI("editor")
    .Extensions(new EditorExtension[] { EditorExtension.Standard })
    .ToolbarSettings(e => e.Items(new string[] { "AIQuickActions", "AIAssist" }))
    .BeforeAIPromptSend("onBeforeAIPromptSend")
    .AiResponseError("onAiResponseError")
    .BeforeCommandExecute("onBeforeCommandExecute")
    .Created("onCreated")
    .Render()

<script>
    var EMAIL = /[A-Z0-9._%+-]+@@[A-Z0-9.-]+\.[A-Z]{2,}/gi;

    function onBeforeAIPromptSend(args) {
        if (args.context.content.length > 20000) {
            args.cancel = true;                       // too large: refuse
            return;
        }
        args.context.content = args.context.content.replace(EMAIL, '[email]');   // redact PII
    }

    function onAiResponseError(args) {
        if (args.code === 'rate_limited') {
            alert('The AI service is busy. Try again in a minute.');
        } else {
            console.error('AI error', args.code, args.error);
        }
    }

    function onBeforeCommandExecute(args) {
        if (args.command === 'insertAIContent') {
            // Strip scripts/iframes as defense in depth.
            args.value.content = args.value.content.replace(/<(script|iframe)[\s\S]*?<\/\1>/gi, '');
            console.log('Inserting AI response in ' + args.value.mode + ' mode');
        }
    }

    function onCreated() {
        var editor = document.getElementById('editor').ej2_instances[0];
        editor.aiAssistSettings.provider = new ej.interactivechat.OpenAIProvider({ url: '/api/ai/responses' });
        editor.dataBind();
    }
</script>
```

N> In a Razor view, write a literal `@` inside a `<script>` block as `@@` (as in the `EMAIL` pattern above).

## Common use cases

| Requirement | How |
|---|---|
| AI with your own OpenAI/Azure key | Proxy pattern: provider points at your MVC action; key in server configuration only |
| Only "Improve writing" and "Fix grammar" in the menu | `QuickActions` with objects `{ id, text, prompt, context = "Selection" }` |
| Hide the quick actions menu but keep chat | Omit `AIQuickActions` from the toolbar items; keep `AIAssist` |
| A "Summarize" button outside the editor | `editor.executeAIPrompt('Summarize this document', 'Document')` |
| Never send the document to the AI | `BeforeAIPromptSend`: `args.context.type = 'None'` (or `args.context.content = ''`) |
| Redact PII / limit size before sending | Edit `args.context.content` or set `args.cancel = true` in `BeforeAIPromptSend` |
| Audit who inserted AI text | `CommandExecuted` with `command === 'insertAIContent'` (`value.messageId`, `value.mode`) |
| Block AI insertion in some sections / for some users | `BeforeCommandExecute`: `insertAIContent` → `args.cancel = true` |
| Friendly message on quota errors | `AiResponseError`: check `args.code` |
| Model picker | `Models` objects `{ id, name }`, `SelectedModel` |
| No chat history stored | `EnableHistory(false)` and a non-persisting `PersistenceAdapter` |
| Only images up to 2 MB as attachments | `AttachmentSettings`: `new { allowedFileTypes = "image/*", maxFileSize = 2097152 }` |
| No attachments | `AttachmentSettings`: `new { enable = false }` |
| AI available without other standard features | `.Extensions(new EditorExtension[] { EditorExtension.Basic, EditorExtension.AiAssist })` |

## Pitfalls and troubleshooting

| Problem | Cause and fix |
|---|---|
| Every prompt fails, `AiResponseError` code `no_provider` | The provider is not assigned. Set `editor.aiAssistSettings.provider` in the `Created` handler and call `editor.dataBind()` |
| `AIAssist` / `AIQuickActions` button missing | Not in the toolbar items, or AI Assist not loaded (`EditorExtension.Basic` alone does not include it) |
| `executeAIPrompt` does nothing | AI Assist extension not loaded |
| A quick action is disabled | It uses `context: 'Selection'` and nothing is selected |
| Insert / Replace does nothing | Editor is read-only or disabled, or `BeforeCommandExecute` cancelled `insertAIContent` |
| Response formatting looks odd | Responses are rendered as Markdown and converted to HTML; ask the model for Markdown |
| API key visible in DevTools / page source | Key was put in a view or script. Move it to the server proxy and rotate the key |
| CORS errors calling the AI service | The browser should call only your own origin (`/Ai/...`); the server calls the AI service |
| `ej.interactivechat` is undefined | The interactive chat script is not loaded on the page; add it next to `ej2.min.js` in `_Layout.cshtml` |
| Razor error in a script containing `@` | Write `@@` for a literal `@` in the view |
