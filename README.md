# DocketDrafter for Claude

DocketDrafter is your firm's drafting workspace in Claude: draft and revise filings, letters and forms in your
firm's format, and get back a finished Word document or PDF to review. The `docketdrafter` plugin connects Claude to
your firm's workspace and, only if you ask for it, keeps a private record of the work behind each filing. It needs
a DocketDrafter account.

## Install

**Claude Cowork:** open **Customize**, select **Plugins**, select **Add marketplace**, and enter
`DocketDrafter/DocketDrafter`. Select DocketDrafter, then **Install**, and turn on **Sync automatically** for the
marketplace. Start a new conversation afterward.

**Claude Code:**

```
/plugin install docketdrafter --marketplace DocketDrafter/DocketDrafter
```

Then turn on updates, which Claude Code leaves off for this marketplace: run `/plugin`, open Marketplaces, select
DocketDrafter, and turn on auto-update.

See the [work record guide](https://docs.docketdrafter.com/mcp/work-record) for what the plugin records and how to
turn it on or off.

## Source

This repository is published from DocketDrafter's own source at every release, so a change made here directly is
overwritten. Report a problem to support@docketdrafter.com.
