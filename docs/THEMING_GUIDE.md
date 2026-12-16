# statusline-kit - Theming & Configuration Guide

## Overview
TypeScript CLI that renders a fast, themeable status line for Claude Code, Codex CLI, and tmux.

## Supported Integrations
| Environment | Integration Mode | Purpose |
|-------------|-----------------|---------|
| Claude Code | Status command hook | Live model, context & cost display |
| Codex CLI | Shell / wrapper pipe | Compact session telemetry |
| tmux | `status-right` command | Persistent terminal status bar |

## Quick Start
```bash
git clone https://github.com/NHTanvir/statusline-kit.git
cd statusline-kit
npm install
npm run build
```