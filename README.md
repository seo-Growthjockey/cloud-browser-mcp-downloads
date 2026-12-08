# Cloud Browser MCP: downloads

Installers for the Cloud Browser MCP desktop app. The app lets Claude, ChatGPT, Cursor or any
MCP client use **your own Chrome** through one private link, while you watch and take over at
any time.

Website and setup guide: https://cloud-browser-mcp.vercel.app

## Download

Get the latest installer from [Releases](../../releases/latest):

| Computer | File |
| --- | --- |
| Mac with Apple silicon (M1 or later) | `Cloud-Browser-MCP-<version>-mac-arm64.dmg` |
| Mac with Intel | `Cloud-Browser-MCP-<version>-mac-x64.dmg` |
| Windows 10 or 11 | `Cloud-Browser-MCP-<version>-win-x64.exe` |
| Linux | `Cloud-Browser-MCP-<version>-linux-x86_64.AppImage` |

## Set up

1. Install and open the app. These beta builds are not signed yet:
   - **Mac:** if macOS blocks the app, open System Settings, then Privacy & Security, and click **Open Anyway**.
   - **Windows:** if SmartScreen appears, click **More info**, then **Run anyway**.
   - **Linux:** make the AppImage executable (`chmod +x`), then run it.
2. In the app, click **Open the Chrome setting** and turn on **Allow remote debugging for this
   browser instance** (Chrome 144 or later; Edge and Brave also work).
3. Click **Allow** when Chrome asks. Chrome asks once each time the app or Chrome starts.
4. Click **Copy** next to your MCP link and add it to your AI as a custom connector.

Keep your link private. If it leaks, click **Make a new link** in the app.
