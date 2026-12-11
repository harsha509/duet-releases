# Duet

A code editor where one model writes code and another reviews it, in a loop, until the review approves. It can also work on a problem by experiment: the Research view runs scored experiments until a target is reached.

## Install (Apple Silicon Macs)

```sh
brew install --cask harsha509/duet/duet
```

Update with `brew upgrade --cask duet`. Remove with `brew uninstall --cask duet`.

You can also download the DMG from [Releases](../../releases). Those builds are not notarized by Apple, so macOS will refuse to open the app until you allow it in **System Settings → Privacy & Security**. Installing with Homebrew avoids that step.

## Drive it from another device

From 0.2.0, Duet can be driven over SSH from another device, such as a Cardputer or a phone, with a stock `ssh` client. Turn it on in **Settings → Remote**, pair the device with the 6-digit code, and say what you need in plain words. A model called the operator starts and watches the coder and reviewer for you and reports back; every approval comes to the device for your own key to answer. The device gets no shell and no file access on the Mac. It works on your local network or over Tailscale.

## Research

From 0.3.0, Duet can work on a problem by experiment. From 0.3.1, Research is its own tab: press ⌘4 for it in any folder you have open, and ⌘1 to go back to the coder and the reviewer.

1. Press ⌘4 in the folder for the problem, or choose **New research…** to set up a new folder for it.
2. Say what to solve, what good means, a target on a 0 to 100 scale, and limits on experiments, hours and tokens.
3. A model, the investigator, states the problem formally and writes a scorer and a naive baseline. Duet runs the baseline up to 1000 times to learn the run-to-run noise.
4. You approve the scorer and the scale once. After that they cannot change.
5. The investigator runs one experiment after another. Duet runs and scores each one itself, and counts a result as a gain only when it beats the best by more than the noise.

A run stops when the target is reached, a limit is used up, or you stop it. The record is kept in the project folder, under `.duet/research/`, so a run that was stopped or cut off carries on where it left off, and the record can be committed and shared.

While a run works, the investigator edits files and runs commands in that folder without asking, so it can work with nobody watching. The coder and the loop wait until the run stops. Use a folder made for the research when the problem is not about the code in it. A research record that came with a cloned project shows its commands and asks before it runs them.

This is the first version: one model works alone. A second model that challenges each result, paper search and a written report are planned.

What changed in each version is on the [Releases](../../releases) page.

## Requirements

- macOS 12 or later, Apple Silicon
- An API key for Anthropic or Google Gemini (or an OpenAI-compatible endpoint), entered in Settings

This repository holds releases only.
