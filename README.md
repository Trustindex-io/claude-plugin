# Trustindex plugin for Claude

Trustindex collects customer reviews from Google, Facebook and other review platforms and displays them
on websites with review widgets. This plugin connects Claude to your own Trustindex account and adds a
skill that puts your existing review widgets on your website.

## What's included

- **Trustindex connector**: the remote MCP server at `https://public.trustindex.io/mcp`. Its tools only
  read data: they list the companies of your account, show the details of a company, list the review
  widgets of a company and return the embed code of a widget. It is the same server that the Trustindex
  connector uses.
- **`embed-trustindex-widget` skill**: finds the widget you choose, gets its embed code and shows you
  where it would go. Once you confirm, it adds the code to the page template or HTML of your site, or
  tells you where to paste it in your site builder.

## Requirements

- An active Trustindex account with at least one company. Accounts with two-step verification turned
  on can't connect yet.
- A review widget created in the Trustindex dashboard. The plugin can't create, change or delete
  companies, widgets or reviews.

## Install

In Claude Code, add this repository as a marketplace, then install the plugin:

```
/plugin marketplace add Trustindex-io/claude-plugin
/plugin install trustindex@trustindex
```

## Use it

When Claude asks, connect Trustindex and sign in with your Trustindex account.

Example prompts:

- "Which review widgets does my company have on Trustindex?"
- "Add my Trustindex review widget to the footer of the home page."
- "Give me the embed code of my Trustindex review widget so I can paste it into my WordPress site."

When it isn't clear which company or widget you mean, Claude asks you to choose.

## Data

- The plugin contains only the skill and the connector. It runs no code on your computer, and the skill
  changes only the files you confirm.
- It connects only to `https://public.trustindex.io/mcp`, over HTTPS. You sign in on the Trustindex
  sign-in page, not in Claude.
- The tools receive only a company or widget id, and return the data of the companies and widgets of the
  signed-in account.
- The embed code added to your site loads the widget from the Trustindex CDN when a visitor opens the
  page.

[Privacy policy](https://www.trustindex.io/privacy-policy/)

[Terms of use](https://www.trustindex.io/terms-of-use/)

## Support

[Documentation and troubleshooting](https://github.com/Trustindex-io/claude-plugin/blob/main/DOCUMENTATION.md)

Email [support@trustindex.io](mailto:support@trustindex.io) or use the
[contact form](https://www.trustindex.io/contact/).
