<p align="center">
  <img src="assets/gemini.png" width="114" height="114" alt="Gemini app icon with a four-color star on a blue background">
</p>

<h1 align="center">Gemini for iOS 6</h1>

<p align="center">
  A native Gemini client for IOS6.<br>
</p>

Chat, ask questions about photos, or talk to Gemini on any iOS 6 device. The app connects directly to your google studio api key over Wi-Fi.

## Getting started

You’ll need a jailbroken iOS 6 device that can install an IPA, a Wi-Fi connection, and your own [Gemini API key](https://aistudio.google.com/apikey).

1. Install `Gemini-X.X.X-iOS6-armv7.ipa` using your preferred sideloading tool.
2. Open **Gemini → ☰ → Settings → API Key**.
3. Paste your key 
4. Choose whether to enable **Remember key**, then tap **Use key**.
5. Type a message and tap **Send**.

English is the default language. Choose **Settings → Language** to switch to other languages.

## Controls

| What you want to do | Where to tap |
| --- | --- |
| Take a photo or choose one from the camera roll | **+** beside the message field |
| Record a voice message of up to 30 seconds | **Microphone** inside the message field, then **Stop → Send** |
| Start a live conversation | **Waveform** with an empty message field, or **☰ → Gemini Live** |
| Hear the latest reply | **☰ → Read answer aloud** |
| Choose a model or check prices | **Gemini** in the title bar, or **Settings → Models & Prices** |
| Start a new chat | **Pencil** in the upper-right corner |
| Check the installed version and build | **Settings → Version** |

### Gemini Live

Tap **Start** to confirm, then wait for **Listening…** before speaking. Gemini streams its reply as audio. Use **Mute** to pause microphone transmission and **End call** to disconnect.

Live uses `gemini-live-1` in a separate conversation. The app sends no text chat history, drafts, or photos into the call. Each session ends after five minutes or when the app leaves the foreground. Headphones can help reduce echo.

**Experimental feature.** End-to-end voice streaming on the iPod touch 4G still needs verification. Version 0.6.1 has been compiled and packaged for ARMv7, but has yet to be tested on the device.

## Privacy and API usage

- **Chat history** stays in memory. Each request can include up to six previous text exchanges and the current attachments.
- **Temporary chat** covers the conversation when you leave the app. Anyone can tap **Resume** to reveal it. This setting does not change what Google receives.
- **Remember key** tries the iOS Keychain first. If signing restrictions prevent access, you can choose a local file protected by iOS Data Protection and excluded from backups. On a jailbroken device, privileged software may still read it. Choose **Session only** to avoid saving the key.
- **Billing** depends on the Google API project associated with your key. The app shows estimated prices from a bundled list. Check [Google’s current pricing](https://ai.google.dev/gemini-api/docs/pricing) before using a paid project. Live calls and reading replies aloud also use the API.
