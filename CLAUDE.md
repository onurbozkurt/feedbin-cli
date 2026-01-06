# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Feedbin CLI is a Ruby command-line interface for the Feedbin RSS reader API. It uses Thor for command parsing and provides interactive entry reading with TTY::Prompt.

## Commands

```bash
# Install dependencies
bundle install

# Run CLI commands
bin/feedbin authenticate EMAIL PASSWORD
bin/feedbin stats
bin/feedbin unread
```

## Architecture

Single-file Ruby CLI (`lib/feedbin_cli.rb`) built with:
- **Thor** - CLI framework for command definitions
- **HTTParty** - HTTP client for Feedbin API v2 (`https://api.feedbin.com/v2`)
- **TTY::Prompt** - Interactive selection menus with vim-style navigation (j/k keys)
- **Nokogiri** - HTML parsing for entry content display

Credentials are stored in `~/.feedbin-cli/config.json` (email/password for basic auth).

## Key Implementation Details

- Entry list limited to 100 most recent unread items for performance
- Entries are fetched in batch via `/entries.json?ids=` endpoint
- Feed titles are merged from subscriptions data into entries
- Interactive menu supports vim keybindings and 'q' to quit
