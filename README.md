# Duet

A code editor where one model writes code and another reviews it, in a loop, until the review approves.

## Install (Apple Silicon Macs)

```sh
brew install --cask harsha509/duet/duet
```

Update with `brew upgrade --cask duet`. Remove with `brew uninstall --cask duet`.

You can also download the DMG from [Releases](../../releases). Those builds are not notarized by Apple, so macOS will refuse to open the app until you allow it in **System Settings → Privacy & Security**. Installing with Homebrew avoids that step.

## Drive it from another device

From 0.2.0, Duet can be driven over SSH from another device, such as a Cardputer or a phone, with a stock `ssh` client. Turn it on in **Settings → Remote**, pair the device with the 6-digit code, and say what you need in plain words. A model called the operator starts and watches the coder and reviewer for you and reports back; every approval comes to the device for your own key to answer. The device gets no shell and no file access on the Mac. It works on your local network or over Tailscale.

What changed in each version is on the [Releases](../../releases) page.

## Requirements

- macOS 12 or later, Apple Silicon
- An API key for Anthropic or Google Gemini (or an OpenAI-compatible endpoint), entered in Settings

This repository holds releases only.
