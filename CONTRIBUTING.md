# Contributing to zenX

Thanks for helping improve zenX. A few ground rules so contributions stay shippable:

## How to contribute

1. Fork the repo for the plugin or template you want to change (each plugin and the template has its own repo).
2. Make one focused change per pull request.
3. Test it on a **clean Zen Cart install** (the version listed in that repo's README) before submitting.
4. Update `INSTRUCTIONS.md` in that repo if your change adds, removes, or changes a setting.
5. Describe what you changed, why, and how you tested it in the pull request.

## What to keep in mind

- **No core-file edits.** zenX plugins and the template are override-based. If a feature seems to need a core change, say so in the issue first.
- **No store-specific data.** Never include a store name, address, phone number, logo, API key, secret, or credential in code, comments, or docs.
- **No paid-service hooks.** Do not add dependencies on paid services unless the plugin already requires that service (for example, Chatra or FreightQuote, where the store owner brings their own account).
- **Keep the `JNS_` / `Jns` prefix.** Configuration keys and class names in these plugins start with `JNS_` / `Jns` (the original internal prefix). It is kept so existing installs keep working. Do not rename it in a pull request.
- **License:** contributions are under the same licence as the repo you contribute to (GPL-2.0 proposed for most repos; GPL-3.0-or-later for FreightQuote).

## Reporting bugs

Open an **Issue** on the repo for that plugin or template. Include:

- Zen Cart version
- Plugin/template version
- The steps to reproduce the problem
- What you expected vs. what happened

Security problems: please report them privately rather than in a public issue (use the contact listed on the repo or the main zenX repo).
