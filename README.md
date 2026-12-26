# StarPanel

A touch cockpit for Star Citizen on the Corsair XENEON EDGE. StarPanel shows live data from your own game and sends a command when you tap a key.

![StarPanel in flight view](images/starpanel.png)

This page provides the free helper app for Windows. The iCUE widget connects to it.

**[Download StarPanel.exe](https://github.com/Luxorix156/StarPanel/releases/latest)**

### "Windows protected your PC"?

Windows may show a blue warning when you first start the app. It appears because StarPanel is new and not signed. To start it:

1. Click **More info**.
2. Click **Run anyway**.

Only do this if you downloaded `StarPanel.exe` from this page. To check your file, compare its SHA-256 with the one in the [release notes](https://github.com/Luxorix156/StarPanel/releases/latest).

> This is an early test version. Not every key has been checked in the real game. Try keys such as POWER and DOORS while landed in a safe place first.

## Requirements

- Windows PC with Star Citizen Alpha 5.0 or later and your own RSI account (18+)
- Corsair XENEON EDGE and iCUE 5.47 or later
- [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0)

## Setup

1. In Star Citizen, open Options > Comms, FOIP, VR & Head Tracking. Turn on telemetry and actions, then copy the Game Telemetry Passphrase.
2. Start `StarPanel.exe`. If Windows shows a blue warning, click **More info**, then **Run anyway**.
3. Read and accept the terms, then paste the passphrase.
4. Click "Save and install widget in iCUE" and allow access to localhost. Then place the StarPanel widget on the display in size Extra Large.
5. If you got the widget from the Elgato Marketplace instead, it shows a four-digit number. Confirm the same number in the StarPanel settings. You only do this once.

The app has a built-in guide. Open it from the settings or from the menu of the icon next to the clock.

## Good to know

- One tap sends one command. Nothing is triggered automatically.
- EJECT and SELF DESTRUCT only work after holding the key for two seconds.
- The game has no official action for some missile and target keys. They stay locked unless you allow keyboard shortcuts in the settings. RSI's terms do not cover this explicitly, so a risk for your account remains.

## Privacy

All data stays on your PC. StarPanel talks only to your own game and to the widget, and sends nothing to the internet. It stores your settings, the passphrase encrypted by Windows, and top speed and cooldown per ship in `%LOCALAPPDATA%\StarPanel`. Delete that folder to remove everything.

## Support and privacy contact

Open an [issue](https://github.com/Luxorix156/StarPanel/issues). Issues are public, so never post your passphrase or other personal data.

## Legal

StarPanel is a free, unofficial fan project. It is not endorsed or supported by Cloud Imperium Games, Roberts Space Industries, Corsair or Elgato. It uses the Star Citizen telemetry interface under the Star Citizen Developer Terms and Licence. All licence texts are in [LICENSES.txt](LICENSES.txt).


