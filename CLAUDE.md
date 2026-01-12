# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Feedbin CLI is a Ruby command-line interface for the Feedbin RSS reader API. It uses Thor for command parsing and provides interactive entry reading with TTY::Prompt.

## Commands

```bash
# Install dependencies
bundle install

# Run CLI commands
bin/feedbin authenticate EMAIL PASSWORD  # Store credentials
bin/feedbin stats                         # Show unread/starred/subscription counts
bin/feedbin unread                        # Interactive entry browser
```

## Project Structure

```
feedbin-cli/
├── bin/feedbin           # CLI executable entry point
├── lib/feedbin_cli.rb    # Main CLI implementation (single file)
├── Gemfile               # Ruby dependencies
└── CLAUDE.md
```

## Architecture

Single-file Ruby CLI (`lib/feedbin_cli.rb`) built with:
- **Thor** - CLI framework for command definitions
- **HTTParty** - HTTP client for Feedbin API v2 (`https://api.feedbin.com/v2`)
- **TTY::Prompt** - Interactive selection menus with vim-style navigation (j/k keys)
- **Nokogiri** - HTML parsing for entry content display
- **Terminal::Table** - Table formatting (imported but not currently used)

Credentials are stored in `~/.feedbin-cli/config.json` (email/password for basic auth).

## Key Implementation Details

- Entry list limited to 100 most recent unread items for performance
- Entries are fetched in batch via `/entries.json?ids=` endpoint
- Feed titles are merged from subscriptions data into entries
- Interactive menu supports vim keybindings (j/k) and 'q' to quit
- Mark-as-read uses POST to `/unread_entries/delete.json`

## API Endpoints Used

- `GET /authentication.json` - Validate credentials
- `GET /unread_entries.json` - List unread entry IDs
- `GET /starred_entries.json` - List starred entry IDs
- `GET /subscriptions.json` - List feed subscriptions
- `GET /entries.json?ids=` - Fetch entries by ID
- `POST /unread_entries/delete.json` - Mark entries as read
