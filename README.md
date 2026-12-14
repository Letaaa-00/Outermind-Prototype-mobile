# OuterMind · Mobile version

A browser-based iPhone prototype for collecting photos, recordings and screenshots into an OuterMind inbox. The camera, iCloud Drive folder and AssistiveTouch shortcut are simulated.

## Try the prototype

Run `python3 -m http.server 8000 --directory dist` from the repository root and open `http://localhost:8000/`. For static hosting, publish `dist`. The included Vercel configuration uses that directory directly.

1. Open **Camera** on the simulated Home Screen. The scanner recognizes the demo QR code and offers to add the OuterMind folder.
2. Open **Photos** or **Voice Memos** to share a sample file to **OuterMind / Inbox**.
3. Open **Instagram**, **X** or **Safari** and enable screenshot capture. Hold the floating circle while viewing a post or webpage. Open the saved screenshot in **Files → OuterMind → Inbox** to revisit its source.

This standalone preview keeps captures in the current browser. To demo a phone sending captures to a separate computer, start the LAN preview server in the [desktop repository](https://github.com/Letaaa-00/Outermind-Prototype#local-preview) and open the phone invitation from that desktop.
