<p align="center">
  <img src="assets/gemini.png" width="114" height="114" alt="Gemini app icon with a four-color star on a blue background">
</p>

<h1 align="center">Gemini for 32bit apple devices</h1>

<p align="center">
  An unofficial native Gemini client for iOS 6(for now)<br>
</p>

Chat, ask questions about photos, or talk to Gemini on your iPod touch. The app connects directly to Google over Wi-Fi using your own Gemini API key. You don’t need a computer running as a server.

## What’s new in 0.7.0

- **Conversation sidebar** — Search titles and messages, resume saved chats, pin favorites, rename conversations, or swipe to delete.
- **Streaming replies** — Read answers as they arrive, stop a request without losing your draft, or regenerate the latest reply.
- **Markdown** — Replies support **bold**, *italics*, lists, inline code, and code blocks. Press and hold a message to copy the original text.
- **New composer** — The message field grows as you type. Tap a photo thumbnail to preview it before sending.
- **Chat feedback** — Animated bubbles, three dots while you wait, a status bar activity indicator, and optional send and receive sounds.
- **Model picker** — Filters out known retired, redirected, and deprecated models.
- **Diagnostics and About** — Check response times, adjust streaming, or view the app icon, version, credits, and GitHub link.

## Getting started

You’ll need a jailbroken iOS 6 device that supports ARMv7 IPAs, Wi-Fi, and your own [Gemini API key](https://aistudio.google.com/apikey). The app was designed for the iPod touch 4th generation.

1. Install `Gemini-0.7.0-iOS6-armv7.ipa` using your preferred sideloading tool.
2. Open **Gemini → ☰ → Settings → API Key**.
3. Paste your key or tap **Scan QR**. To generate a QR code, open `Chiave-QR.html` from the QR package on your computer and paste your key there. Keep the code private and close the page after scanning.
4. Choose whether to enable **Remember key**, then tap **Use key**.
5. Type a message and tap **Send**.

English is the default. Go to **Settings → Language** to choose Italian, Simplified Chinese, Japanese, Russian, German, or Spanish.

## Conversations

Open **☰** to search and resume up to **15 saved chats**. Tap the blue arrow beside a title to **Pin**, **Unpin**, or **Rename** it. Swipe across a row and confirm **Delete** to remove a chat.

You can pin up to 14 conversations. When the list fills up, a new chat replaces the unpinned conversation with the oldest reply. Each chat keeps its last 20 text exchanges.

**Upgrading from 0.6.2?** That version kept chats in memory, so earlier conversations can’t be recovered.

## Controls

| Action | Where to tap |
| --- | --- |
| Start a new chat | **Pencil** in the upper-right corner |
| Take a photo or choose one from the camera roll | **+** beside the message field |
| Preview or remove an attachment | Tap the photo thumbnail to enlarge it, or **×** to remove the attachment |
| Record a voice message of up to 30 seconds | **Microphone** inside the message field, then **Stop → Send** |
| Stop a reply and keep your draft | **Stop** while Gemini is responding |
| Regenerate the latest reply | **↻** above the message field |
| Copy a message | Press and hold its bubble |
| Start a live conversation | **Waveform** with an empty message field, or **☰ → Gemini Live** |
| Hear up to 350 characters of the latest reply | **☰ → Read answer aloud** |
| Choose a model or check prices | **Gemini** in the title bar, or **Settings → Models & Prices** |
| Change the theme or toggle sounds | **Settings → Dark Mode** or **Message sounds** |
| Check the installed version and build | **Settings → Version** |
| View credits and the GitHub link | **Settings → About** |

Regenerating sends a new request and replaces the last reply only if it succeeds. After reopening a chat, attach the original photo or recording again in a new message.

## Streaming and diagnostics

Streaming and timing are enabled by default. The bar above the message field shows how long it took for the first text to appear and for the reply to finish. Open **Settings → Diagnostics** for a breakdown of network, rendering, and save times. If a model doesn’t support streaming, turn it off there.

The app keeps the last two timing reports in memory. They contain no message text or API keys.

## Gemini Live

Tap **Start**, then wait for **Listening…** before speaking. Gemini streams its reply as audio. The microphone continues transmitting during pauses. Tap **Mute** to pause transmission or **End call** to disconnect.

Live uses `gemini-live-1` in a separate conversation. The app sends no text chat history, drafts, or photos into the call. Each session ends after five minutes, when audio is interrupted, or when the app leaves the foreground. Headphones can help reduce echo.

**Experimental feature.** End-to-end voice streaming on the iPod touch 4G still needs verification.

## Privacy and API usage

- **Local history** stores text on your device and is excluded from backups. Photos, recordings, and Live calls aren’t saved in history, but replies may describe attachments. Each chat request can include up to six previous text exchanges and the current attachments.
- **Temporary chat** keeps the conversation out of local history. Enable it before your first message. It also covers the chat when you leave the app. Anyone can tap **Resume** to reveal it. This setting doesn’t change what Google receives.
- **Remember key** tries the iOS Keychain first. If signing restrictions prevent access, you can choose a local file protected by iOS Data Protection and excluded from backups. Privileged software on a jailbroken device may still read it. Choose **Session only** to avoid saving the key, or **Settings → API Key → Remove key** to delete a saved key.
- **Billing** depends on the Google API project associated with your key. The app displays estimates from a bundled price list. Check [Google’s current pricing](https://ai.google.dev/gemini-api/docs/pricing) before using a paid project. Regenerating replies, Live calls, and reading replies aloud also use the API. Stopping a request may still incur charges.
