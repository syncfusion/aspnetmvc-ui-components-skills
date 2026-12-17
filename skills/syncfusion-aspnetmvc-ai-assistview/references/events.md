# Events — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [created](#created)
- [promptRequest](#promptrequest)
- [promptChanged](#promptchanged)
- [Attachment Events](#attachment-events)
  - [beforeAttachmentUpload](#beforeattachmentupload)
  - [attachmentUploadSuccess](#attachmentuploadsuccess)
  - [attachmentUploadFailure](#attachmentuploadfailure)
  - [attachmentRemoved](#attachmentremoved)
  - [attachmentRemoving](#attachmentremoving)
  - [attachmentClick](#attachmentclick)
- [Events of the New Features](#events-of-the-new-features)
  - [budgetExceeded](#budgetexceeded)
  - [voiceModeChange](#voicemodechange)
  - [customConnectorAdd](#customconnectoradd)
  - [assistEvent](#assistevent)
  - [steerRequest](#steerrequest)
  - [Feature events](#feature-events)

---

## created

Fires when the AI AssistView control has finished rendering. Use this event to store the control reference (`this`) for later programmatic access.

```razor
@using Syncfusion.EJ2.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    @Html.EJS().AIAssistView("aiAssistView")
        .PromptRequest("onPromptRequest")
        .Created("onCreated")
        .Render()
</div>

<script>
    var assistObj;

    function onCreated() {
        assistObj = this; // 'this' refers to the AIAssistView instance
        // Safe to call assistObj methods here
    }

    function onPromptRequest(args) {
        setTimeout(function () {
            assistObj.addPromptResponse('Connect to your AI service for real-time responses.');
        }, 2000);
    }
</script>
```

> **Best practice:** Always store `this` in `onCreated` — it's the only reliable way to get the control reference for calling methods like `addPromptResponse()` and `executePrompt()`.

---

## promptRequest

Fires when the user submits a prompt (via the send button, pressing Enter, or `executePrompt()`). The event argument `args.prompt` contains the submitted text.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

```javascript
function onPromptRequest(args) {
    // args.prompt — the submitted prompt string
    setTimeout(function () {
        var defaultResponse = 'Connect to your AI service for real-time responses.';
        assistObj.addPromptResponse(defaultResponse);
    }, 2000);
}
```

**Typical pattern — call server AI endpoint:**

```javascript
function onPromptRequest(args) {
    fetch('/Home/GetAIResponse', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ prompt: args.prompt })
    })
    .then(r => r.json())
    .then(responseText => {
        assistObj.addPromptResponse(responseText.trim() || 'No response received.');
    })
    .catch(() => {
        assistObj.addPromptResponse('⚠️ Error connecting to AI service.');
    });
}
```

---

## promptChanged

Fires whenever the text in the prompt textarea changes (on each keystroke). Use this for real-time validation, character counts, or dynamic suggestion updates.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .PromptChanged("onPromptChanged")
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

```javascript
function onCreated() { assistObj = this; }

function onPromptChanged(args) {
    // args contains updated prompt text
    // e.g., live character counter, enable/disable send button
}

function onPromptRequest(args) {
    setTimeout(function () {
        assistObj.addPromptResponse('Connect to your AI service for real-time responses.');
    }, 2000);
}
```

---

## Attachment Events

All attachment events require `EnableAttachments(true)` and `AttachmentSettings` with `SaveUrl` and `RemoveUrl`.

### beforeAttachmentUpload

Fires before a file upload begins. Use to validate, cancel, or modify the upload request.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnableAttachments(true)
    .BeforeAttachmentUpload("beforeAttachmentUpload")
    .AttachmentSettings(new AIAssistViewAttachmentSettings()
    {
        SaveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Save"),
        RemoveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Remove")
    })
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

```javascript
function beforeAttachmentUpload(args) {
    // args.fileData — file details (name, size, type)
    // Set args.cancel = true to prevent upload
}
```

---

### attachmentUploadSuccess

Fires when a file has been successfully uploaded to the server.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnableAttachments(true)
    .AttachmentUploadSuccess("attachmentUploadSuccess")
    .AttachmentSettings(new AIAssistViewAttachmentSettings()
    {
        SaveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Save"),
        RemoveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Remove")
    })
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

```javascript
function attachmentUploadSuccess(args) {
    // args.file — uploaded file details
    // args.response — server response
}
```

---

### attachmentUploadFailure

Fires when a file upload fails (network error, server rejection, size exceeded, etc.).

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnableAttachments(true)
    .AttachmentUploadFailure("attachmentUploadFailure")
    .AttachmentSettings(new AIAssistViewAttachmentSettings()
    {
        SaveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Save"),
        RemoveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Remove")
    })
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

```javascript
function attachmentUploadFailure(args) {
    // args.file — file that failed
    // args.e — error details
    console.error('Upload failed for:', args.file.name);
}
```

---

### attachmentRemoved

Fires when the user removes an attached file from the pending list.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnableAttachments(true)
    .AttachmentRemoved("attachmentRemoved")
    .AttachmentSettings(new AIAssistViewAttachmentSettings()
    {
        SaveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Save"),
        RemoveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Remove")
    })
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

```javascript
function attachmentRemoved(args) {
    // args.file — removed file details
}
```

---

### attachmentRemoving

Fires when an attached file is being removed (before the removal completes). Use this to run a confirmation, validation, or cleanup step before the file is detached from the AI AssistView. It is the cancellable counterpart to `attachmentRemoved` — you can intercept and act on the removal in progress.

```razor
@using Syncfusion.EJ2.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    @Html.EJS().AIAssistView("aiAssistView")
        .EnableAttachments(true)
        .AttachmentRemoving("attachmentRemoving")
        .PromptRequest("onPromptRequest")
        .Created("onCreated")
        .AttachmentSettings(new AIAssistViewAttachmentSettings()
        {
            SaveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Save"),
            RemoveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Remove")
        })
        .Render()
</div>

<script>
    var assistObj;

    function onCreated() {
        assistObj = this;
    }

    function attachmentRemoving() {
        // your required action here..
    }

    function onPromptRequest() {
        setTimeout(function () {
            var defaultResponse = 'For real-time prompt processing, connect the AI AssistView control to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.';
            assistObj.addPromptResponse(defaultResponse);
        }, 2000);
    }
</script>
```

**Event Arguments**

The following table describes the event arguments available on the `AttachmentRemoving` event.

| Argument | Type | Description |
|---|---|---|
| `cancel` | `boolean` | Defines whether the current action can be prevented. |
| `attachment` | Attachment | Returns the attachment selected for removal. |
| `customHeaders` | `{ [key: string]: string }[]` | Defines the additional request headers that are sent with the remove action. |
| `customFormData` | `{ [key: string]: Object }[]` | Defines the additional data with key and value pair format that will be submitted to the remove action. |
| `event` | `MouseEvent \| TouchEvent \| KeyboardEventArgs` | Returns the original event arguments. |
| `filesData` | `FileInfo[]` | Returns the list of files' details that will be removed. |
| `postRawFile` | `boolean` | Defines whether the selected raw file is sent to the server remove action. Set to `true` to send the raw file; set to `false` to send the file name only. |

**Controller:**

```csharp
public ActionResult AttachmentRemoving()
{
    return View();
}
```

> **Tip:** Use `attachmentRemoving` for pre-removal hooks (validation, confirmation, async cleanup). Use `attachmentRemoved` for post-removal notification (UI updates, logging). The same `SaveUrl` / `RemoveUrl` configuration applies to both.

---

### attachmentClick

Fires when the user clicks on an already-attached file preview. Wire it via `AttachmentSettings.AttachmentClick`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .EnableAttachments(true)
    .AttachmentSettings(new AIAssistViewAttachmentSettings()
    {
        SaveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Save"),
        RemoveUrl = @Url.Content("https://services.syncfusion.com/aspnet/production/api/FileUploader/Remove"),
        AttachmentClick = "attachmentClick"
    })
    .PromptRequest("onPromptRequest")
    .Created("onCreated")
    .Render()
```

```javascript
function attachmentClick(args) {
    // Use to preview, open, or download the clicked file
    // args.file — file details
}
```

---

## Events of the New Features

### budgetExceeded

Fires when a token or cost limit is reached. `args.payload` carries `scope` (`response` or `conversation`), `kind`, `used` and `limit`. Set through `BudgetExceeded`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .BudgetExceeded("onBudgetExceeded")
    .Render()
```

```javascript
function onBudgetExceeded(args) {
    console.log(args.payload.scope, args.payload.used, args.payload.limit);
}
```

### voiceModeChange

Fires when voice mode starts or ends. `args.payload.active` tells whether voice mode is active. Set through `VoiceModeChange`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .VoiceModeChange("onVoiceModeChange")
    .Render()
```

### customConnectorAdd

Fires when the user adds a remote MCP server (`AllowCustomConnectors`) and the provider has no `connect` method. `args.connectorName` and `args.url` hold what the user entered; `args.status` sets the listed status and `args.cancel` cancels the addition. Set through `CustomConnectorAdd`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AllowCustomConnectors(true)
    .CustomConnectorAdd("onCustomConnectorAdd")
    .Render()
```

### assistEvent

Fires for every runtime event. `args.eventName` is the runtime event name and `args.payload` carries its details. Set through `AssistEvent`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AssistEvent("onAssistEvent")
    .Render()
```

### steerRequest

Fires when the user sends a message to the running response, only when a handler is set; otherwise the message is queued. `args.text` is the message and `args.messageId` the running assistant message. Set through `SteerRequest`.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .SteerRequest("onSteerRequest")
    .Render()
```

### Feature events

The following events belong to other features and are described on their reference pages:

- `viewChange`, `conversationForked`, `conversationChanged`, `conversationSave`, `conversationsCleared`: [Conversation history](conversation-history.md)
- `agentModeChange`, `agentActivity`, `planChanged`: [Agent and model settings](agent-and-model-settings.md) and [Multi-agent activity](multi-agent-activity.md)
- `checkpointRestore`, `diffDecision`: [Plans, checkpoints and tool-call controls](plans-checkpoints-tool-controls.md)
- `toolApproval`, `questionAnswered`: [Human-in-the-loop approval](human-in-the-loop-approval.md)
- `responseFeedback`: [Answer feedback](answer-feedback.md)
- `mentionSelect`: [Connectors and skills](connectors-and-skills.md)
