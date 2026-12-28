# INVO for your AI tools: the installer

This repository holds only the finished installers. INVO's page always leads to the right one:

- Windows 10 or 11, 64-bit: https://docs.invo.network/download/windows
- Mac, macOS 13.5 or later: https://docs.invo.network/download/mac

The installer adds INVO to Claude Desktop, Claude Code, ChatGPT desktop and Codex, Cursor (now Grok Build), and VS Code.
You choose what you need:

- **For my INVO account:** your AI tool can see what you allow, such as your coins and purchases, and ask you to buy an
  item or to move coins between your own apps. You say yes or no on INVO's page. Only items within an allowance you set
  there are bought without asking again.
- **For building with INVO:** your AI coding tool can search the INVO docs, build and try purchases in test mode, and check
  your webhooks. Live access is separate, and off until the account owner switches it on.

INVO never asks for a password or a key in the installer's window or in an AI chat.

## Check your download

The SHA-256 of both files is on https://docs.invo.network/docs/mcp-install and in each release here.

- Windows, in PowerShell: `Get-FileHash .\invo-setup.exe`
- Mac, in Terminal: `shasum -a 256 invo-setup.dmg`

If it differs, delete the file and write to support@ourinvo.com.

## Licences

INVO's programs: see `LICENSE`. The parts made by others keep their own licences, all in `LICENSES.txt` of each release.

## Help

How everything works, and how to remove it: https://docs.invo.network/docs/mcp-install

Questions, or a security problem: support@ourinvo.com. Please don't write about a security problem in public.
