# Pepper updates

Signed updates for the Pepper robot at ARC Industries and the **Talk to Pepper** phone app.
Made by Envision Yourself Empowered, LLC.

The phone looks at the [latest release](../../releases/latest) at about 5 a.m. on weekdays, or when staff tap **Check for updates**.

Each release has four files:

| File | What it is |
|---|---|
| `update.json` | Version numbers, sizes and checksums |
| `update.sig` | Signature for `update.json` |
| `pepper_hub.pkg` | ARC Hub, Pepper's app |
| `TalkToPepper.apk` | The phone app |

**Safety:** the phone and Pepper both check the signature, and refuse anything that isn't signed or isn't newer. If a new version of ARC Hub doesn't start, Pepper goes back to the one she had.

**Privacy:** the phone only downloads from here. It doesn't upload anything, and nothing about the people who use Pepper is stored here.
