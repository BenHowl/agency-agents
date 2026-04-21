# ElevenLabs Conversational AI — Steve Glaude Clone

A zero-dependency, static HTML deployment of the **Steve Glaude Clone**
ElevenLabs Conversational AI agent. Open it in a browser, click the floating
widget, and have a voice conversation with the agent.

- **Agent**: Steve Glaude Clone
- **Agent ID**: `agent_2501kbxt34q3fbztwsa7qg704nh8`
- **Transport**: ElevenLabs official `<elevenlabs-convai>` widget (CDN, WebRTC)

## Run Locally

No build step, no package manager. Just serve the folder as static files:

```bash
cd integrations/elevenlabs
python3 -m http.server 8000
# then open http://localhost:8000 in Chrome or Safari
```

You can also open `index.html` directly with `open index.html`, but modern
browsers require HTTPS or `localhost` for microphone access — so a local
server is the reliable path.

## Deploy to the Web

Because it's pure static HTML, drop `index.html` onto any static host:

- **GitHub Pages**: enable Pages on this branch, pointed at
  `integrations/elevenlabs/`.
- **Netlify / Vercel / Cloudflare Pages**: deploy the folder, no build
  command needed.
- **Any web server**: copy `index.html` into your document root.

## Embed in Another Site

The entire integration is two lines. Paste them anywhere on a page:

```html
<elevenlabs-convai agent-id="agent_2501kbxt34q3fbztwsa7qg704nh8"></elevenlabs-convai>
<script src="https://elevenlabs.io/convai-widget/index.js" async></script>
```

## Going Beyond the Widget

The widget is the simplest path. For deeper control — custom UI, client
tools, text transcripts, contextual updates — use one of the official SDKs:

- **React**: [`@elevenlabs/react`](https://www.npmjs.com/package/@elevenlabs/react)
  — `useConversation()` hook with WebRTC/WebSocket.
- **React Native**: [`@elevenlabs/react-native`](https://www.npmjs.com/package/@elevenlabs/react-native)
  — requires Expo development builds.
- **Python**: [`elevenlabs`](https://pypi.org/project/elevenlabs/) —
  `Conversation` class with `DefaultAudioInterface`.
- **Direct WebSocket**:
  `wss://api.elevenlabs.io/v1/convai/conversation?agent_id=agent_2501kbxt34q3fbztwsa7qg704nh8`
- **WebRTC**: mint a conversation token server-side via
  `https://api.elevenlabs.io/v1/convai/conversation/token` and pass it to any
  supported SDK.

Full docs: <https://elevenlabs.io/docs/eleven-agents>

## Troubleshooting

- **Widget button doesn't appear**: check DevTools → Network that
  `elevenlabs.io/convai-widget/index.js` loaded. Some ad blockers strip it.
- **"Permission denied" on microphone**: browsers block mic on `file://` and
  `http://` (non-localhost) origins. Serve over `localhost` or HTTPS.
- **No audio from the agent**: verify your system output device and that the
  tab isn't muted.
