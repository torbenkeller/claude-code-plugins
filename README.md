# Claude Code Plugins by Torben Keller

A plugin marketplace for [Claude Code](https://claude.ai/claude-code).

## Available Plugins

### Flutter Agent Connect

Enables AI agents to run, test, and interact with Flutter apps on iOS simulators and Android emulators via [FAC (Flutter Agent Connect)](https://github.com/torbenkeller/flutter-agent-connect).

**What it does:**
- Start, hot-reload, and manage Flutter apps
- Take screenshots and read them visually
- Tap buttons, type text, swipe — all by semantic label
- Manage simulator/emulator sessions
- Auto-installs the FAC binary on first use

## Installation

```bash
# Step 1: Add this marketplace (only needed once)
/plugin marketplace add torbenkeller/claude-code-plugins

# Step 2: Install the Flutter Agent Connect plugin
/plugin install flutter-agent-connect@torbenkeller-plugins

# Step 3: Reload plugins to activate
/reload-plugins
```

## Prerequisites

- [FAC server](https://github.com/torbenkeller/flutter-agent-connect) running on your Mac (`fac serve`)
- iOS Simulator or Android Emulator available on the host
- Flutter SDK installed on the host
