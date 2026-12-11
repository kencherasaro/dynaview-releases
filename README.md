# DynaView

A native macOS app for browsing and editing Amazon DynamoDB tables.

Connect with any AWS profile, browse tables across several accounts at once, query and filter, edit items in place and commit your changes in one go.

[![Download the latest release](https://img.shields.io/github/v/release/kencherasaro/dynaview-releases?label=download&style=for-the-badge)](https://github.com/kencherasaro/dynaview-releases/releases/latest)

<a href="https://buymeacoffee.com/YOUR_USERNAME"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="40"></a>

---

## Install

1. Download the `.dmg` from the [latest release](https://github.com/kencherasaro/dynaview-releases/releases/latest).
2. Open it and drag **DynaView** into **Applications**.
3. Launch DynaView from Applications.

DynaView is signed and notarized by Apple, so it opens without any "unidentified developer" warning.

### Requirements

- A Mac with Apple Silicon (M1 or later), running macOS 11 Big Sur or later
- AWS profiles in `~/.aws/config` and/or `~/.aws/credentials`
- [AWS CLI v2](https://aws.amazon.com/cli/), if any of your profiles use AWS SSO (DynaView runs `aws sso login` for you)

## Updates

DynaView checks for updates when it launches. You can also choose **DynaView → Check for Updates…** at any time. When a new version is available you can install it right away, be reminded later, or skip that version.

Automatic checks can be turned off in **Settings → Updates**.

## Features

- **Any AWS profile:** SSO, static keys, assume-role, environment variables
- **Several accounts at once:** each connection is color-coded in the sidebar and tabs
- **Scan and query:** by primary key or GSI, with filter expressions and paging
- **Tabbed grid:** sortable, resizable and reorderable columns, with frozen key columns
- **Editing:** a JSON editor with validation or inline cell editing, then commit or discard everything at once
- **Create and delete items:** batched with your other pending changes
- **Import and export:** JSON or CSV, with a preview and type control on import
- **Light, dark or system theme:** with any installed font

## Privacy

DynaView talks only to AWS, using the credentials already on your Mac, and to GitHub to check for updates. It has no analytics or tracking, and your data and credentials never leave your machine except to reach AWS.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/kencherasaro/dynaview-releases/issues).

## Support

DynaView is free. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/YOUR_USERNAME) ☕
