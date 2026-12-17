# Connectors and Skills — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Configuring Connectors](#configuring-connectors)
- [Configuring Skills](#configuring-skills)
- [Selecting Connectors and Skills](#selecting-connectors-and-skills)
- [Composer Tools](#composer-tools)
- [Remote MCP Servers](#remote-mcp-servers)
- [Custom Connectors](#custom-connectors)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Limitations](#limitations)

---

## Overview

Connectors are groups of tools that the assistant can use, and skills are reusable instructions that users add to a prompt. In the prompt input, users type `@` to pick connectors and `/` to pick skills, and they manage them in the Skills & connectors view. Source: UG page "Connectors and skills in AI AssistView".

## Configuring Connectors

`Connectors` sets the connectors the assistant can use. They appear in the `@` menu and in the Skills & connectors view, where users enable them and set tool permissions. Each connector has an `id`, a `name`, a `description`, a `status` (`connected`, `needs_auth` or `error`), its `tools` and an `enabled` flag. A connector that is a remote MCP server also has a `serverUrl`. When `Connectors` is empty, the connectors of the provider are used.

Each tool has an `id`, a `description`, an `effect`, a `permission` (`allow`, `ask` or `block`) and a `destructive` flag. A connector can set `defaultPermission` for tools that have no permission of their own.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .Connectors(new List<object>
    {
        new
        {
            id = "crm", name = "CRM", description = "Customer records", status = "connected", enabled = true,
            defaultPermission = "ask",
            tools = new object[]
            {
                new { id = "find_customer", description = "Find a customer", effect = "read", permission = "allow", destructive = false }
            }
        }
    })
    .Render()
```

## Configuring Skills

`Skills` sets the skills offered with `/` in the prompt input. Each skill has an `id`, a `name`, a `description` and the `instructions` that are added for the model when the skill is used.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .Skills(new List<object>
    {
        new { id = "summarize", name = "Summarize", description = "Summarize the thread", instructions = "Answer with a five-line summary." }
    })
    .Render()
```

## Selecting Connectors and Skills

Typing `@` opens the list of connectors and typing `/` opens the list of skills. The `MentionSelect` event is raised when a connector or skill is selected; set `cancel` to `true` to stop the selection. The `promptRequest` arguments carry the prompt text in `prompt` and its parts in `segments`; a connector or skill part has the type `mention`. `PromptPlaceholder` sets the text shown in an empty prompt input.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .PromptPlaceholder("Type @ for connectors or / for skills")
    .MentionSelect("onMentionSelect")
    .PromptRequest("onPromptRequest")
    .Render()
```

```javascript
function onPromptRequest(args) {
    var selected = (args.segments || []).filter(function (s) { return s.type === 'mention'; });
    console.log(args.prompt, selected);
}
```

## Composer Tools

`ComposerTools` adds toggles to the + menu of the prompt input. Each tool has an `id`, a `name`, an `icon`, a `description`, `exclusiveWith` (ids of tools that cannot be on together) and `instructions`. The ids of the selected tools are sent with the prompt.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .ComposerTools(new List<object>
    {
        new { id = "web", name = "Web search", icon = "e-icons e-globe", description = "Search the web", exclusiveWith = new string[] { }, instructions = "Cite sources." }
    })
    .Render()
```

## Remote MCP Servers

`McpServers` lists remote MCP servers the model can use. Each server has an `id`, a `name`, a `url`, a `description`, an `authorization` value and `headers`. When it is set, it replaces the `mcpServers` option of the provider. Providers that support MCP servers, such as the OpenAI provider, use it. For a full MCP backend, see [AI Integrations](ai-integrations.md#mcp-server-integration).

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .McpServers(new List<object>
    {
        new { id = "docs", name = "Docs", url = "https://mcp.example.com", description = "Product docs", authorization = "", headers = new { } }
    })
    .Render()
```

## Custom Connectors

When `AllowCustomConnectors` (default `false`) is `true`, users can add their own remote MCP servers in the Skills & connectors view. The provider must support MCP. The `CustomConnectorAdd` event is raised when a user adds a server and the provider has no `connect` method. Its arguments have `connectorName`, `url` and `headers`, and the connector is listed unless the event is canceled.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .AllowCustomConnectors(true)
    .CustomConnectorAdd("onCustomConnectorAdd")
    .Render()
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `Connectors` | Property (collection) | — | Tool groups the assistant can use; empty uses the provider's. |
| `Skills` | Property (collection) | — | Skills offered with `/`. |
| `ComposerTools` | Property (collection) | — | Toggles in the + menu. |
| `McpServers` | Property (collection) | — | Remote MCP servers; replaces the provider `mcpServers`. |
| `AllowCustomConnectors` | Property (`bool`) | `false` | Lets users add remote MCP servers. |
| `PromptPlaceholder` | Property | `Type prompt for assistance...` | Text shown in an empty prompt input. |
| `MentionSelect` | Event | — | Connector or skill selected; `cancel` stops it. |
| `CustomConnectorAdd` | Event | — | Custom server added; `cancel` cancels it. |

## Limitations

- Snippets are HtmlHelper style and were translated from the UG tag-helper samples; they were not run.
- The `McpServers` and `ComposerTools` C# shapes are shown as anonymous objects; check them against the MVC wrapper.
- Names checked against `src/ai-assistview`: `connectors`, `skills`, `composerTools`, `mcpServers`, `allowCustomConnectors`, `customConnectorAdd`, `promptPlaceholder`, `mentionSelect`. The `mention` segment type and `segments` field are declared in `ai-assistview-interfaces.ts`.
