# Voice Mode — Syncfusion ASP.NET MVC AI AssistView

## Table of Contents
- [Overview](#overview)
- [Enabling Voice Mode](#enabling-voice-mode)
- [Speech Settings](#speech-settings)
- [Starting and Stopping](#starting-and-stopping)
- [Tracking Voice Mode](#tracking-voice-mode)
- [Properties, Events and Methods](#properties-events-and-methods)
- [Limitations](#limitations)

---

## Overview

Voice mode is a live voice conversation. The assistant listens, sends what the user said when they pause, answers aloud, and then listens again. It uses speech recognition and speech synthesis, and is started from a voice button in the prompt input. For speech recognition and speech synthesis on their own, see [AI Integrations & Speech](ai-integrations.md#speech-to-text). Source: UG page "Voice Mode in AI AssistView".

## Enabling Voice Mode

`VoiceSettings` configures voice mode. Its `Enable` option shows the voice mode button in the prompt input. It is `false` by default.

```razor
@Html.EJS().AIAssistView("aiAssistView")
    .VoiceSettings(new AIAssistViewVoiceSettings
    {
        Enable = true,
        Language = "en-US",
        SpeechRate = 1,
        SpeechPitch = 1,
        SilenceTimeout = 1200,
        AllowBargeIn = false
    })
    .VoiceModeChange("onVoiceModeChange")
    .Render()
```

## Speech Settings

| Option | Default | Description |
|---|---|---|
| `language` | `''` | Language of recognition and speech, as a BCP 47 code. An empty value uses the browser language. |
| `speechRate` | `1` | Speech rate, from 0.1 to 10. |
| `speechPitch` | `1` | Speech pitch, from 0 to 2. |
| `voiceName` | `''` | Name of the `speechSynthesis` voice. An empty value uses the default voice of the language. |
| `silenceTimeout` | `1200` | Pause in milliseconds after which what the user said is sent. |
| `allowBargeIn` | `false` | Whether speaking while the assistant talks interrupts it. Use with headphones. |
| `adapter` | `null` | A custom speech adapter, for example for a realtime speech service. When it is `null`, the browser's Web Speech API is used. |

## Starting and Stopping

The `startVoiceMode` method starts a voice conversation, and the `stopVoiceMode` method ends it. Users can also start and stop it from the voice button.

```javascript
assistObj.startVoiceMode();
assistObj.stopVoiceMode();
```

## Tracking Voice Mode

The `VoiceModeChange` event fires when voice mode starts or ends. Its `args.payload.active` flag tells whether voice mode is active.

```javascript
function onVoiceModeChange(args) {
    console.log(args.payload.active);
}
```

## Properties, Events and Methods

| Name | Kind | Default | Description |
|---|---|---|---|
| `VoiceSettings` | Property (object) | `Enable` `false` | Voice mode configuration. |
| `startVoiceMode` | Method | — | Starts a voice conversation. |
| `stopVoiceMode` | Method | — | Ends a voice conversation. |
| `VoiceModeChange` | Event | — | Voice mode started or ended; `payload.active`. |

## Limitations

- The speech settings table is taken from the UG; the C# property names (`SpeechRate`, `SilenceTimeout`, and so on) follow the MVC pattern and were not checked against the MVC wrapper.
- Names checked against `src/ai-assistview`: `voiceSettings`, `startVoiceMode`, `stopVoiceMode`, `voiceModeChange`.
