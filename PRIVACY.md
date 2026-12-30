# LuciDMX privacy notice

Applies to the published LuciDMX 0.2.1.3 Beta desktop application for macOS and Windows. Development builds may behave differently.

## Working on a show

You can build and play a show locally without a LuciDMX account. Show files contain the fixture patch, palettes, cues, control assignments, output settings and other show preferences. These may include fixture names, device identifiers and network addresses. The app also keeps preferences, recently opened paths and imported audio on the computer.

The usual local library locations are listed below.

- macOS — `~/Library/Application Support/LuciDMX`
- Windows — `%LOCALAPPDATA%\LuciDMX`

An upgraded installation may still use the previous LumiDMX folder. Files saved elsewhere remain in the location you chose. If you choose a synced folder, your storage provider may copy it to other devices.

## When data leaves the computer

| Action | What is shared |
| --- | --- |
| Connect a lighting output | USB interfaces receive lighting values. Art-Net and sACN send lighting data and protocol identifiers over the configured network. Multicast can reach multiple receivers. |
| Check for updates | LuciDMX contacts GitHub for release information. Viewing notes may load hosted images. Installing an update downloads release files. GitHub receives network requests, including the connecting IP address. |
| Use ChatGPT Help | Signing in connects to OpenAI. Asking a question sends the question, recent conversation context, guidance about the app and the current screen name. Enabling patch sharing also sends fixture models, modes and DMX address ranges. |
| Export a show | The portable ZIP includes the show and its bundled audio. Export creates a local file. Anyone you share it with receives that material. |
| Email support | The support mailbox receives your email address, message and any attachments you choose to send. |

## Choices and retention

- In Settings, turn off both automatic updates and notifications to disable scheduled update checks. You can still check manually.
- The built-in Tutorial works without signing into ChatGPT. Patch sharing is optional. Use Clear chat to clear the current in-app conversation. This does not delete information already sent to a provider.
- Help stores sign-in information locally to maintain the connection. Sign out removes saved session tokens. Account identifiers and the email address may remain in local settings.
- Deleting a show moves it to Recently Deleted. Exported copies, backups and separately stored audio may remain. A show PIN controls actions in the app. Treat the show and its ZIP as private files even when a PIN is set.
- The published version covered here does not include the upcoming camera tracking or browser remote features.

See the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) and [OpenAI privacy policy](https://openai.com/policies/privacy-policy/) for information about those providers.

For privacy questions or requests about information sent to support, contact [lumidmxsupport@gmail.com](mailto:lumidmxsupport@gmail.com). Please do not include credentials or private show material.
