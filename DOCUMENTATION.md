# Trustindex connector for Claude

## What the connector does

Trustindex collects customer reviews from Google, Facebook and other review platforms and displays them
on websites with review widgets. With the Trustindex connector, Claude can work with your own Trustindex
account:

- list the companies of your account,
- show the details of a company: website, description, review count and average rating,
- list the review widgets of a company with their type,
- get the HTML embed code of an existing widget and add it to your website.

The connector is read-only. It cannot create, change or delete companies, widgets or reviews; manage
them in the Trustindex dashboard.

## Requirements

- An active Trustindex account with at least one company.
- Two-step verification turned off on the account; accounts with two-step verification turned on can't
  connect yet.
- To embed a widget, a widget created in the Trustindex dashboard.

## Connect Trustindex to Claude

In Claude, find **Trustindex** under **Customize → Connectors** and connect it. Sign in with your
Trustindex account, review the access Claude asks for and allow it. Access covers all of your companies,
including ones you create later.

On Team and Enterprise plans, an Owner may need to add the connector for the organization first.

The Trustindex plugin in the directory contains this connector and a skill that adds an existing review
widget to your website. With the plugin, Claude asks you to connect Trustindex the first time you use it;
you don't need to add the connector separately.

## Example prompts

- "Which companies do I have in my Trustindex account?"
- "What is the average rating and the review count of my company on Trustindex?"
- "Which review widgets does my company have on Trustindex?"
- "Give me the embed code of my Trustindex review widget so I can add it to my website."
- In Claude Code: "Add my Trustindex review widget to the footer of the home page."

When it isn't clear which company or widget you mean, Claude asks you to choose.

## Tools

| Tool | What it does |
| --- | --- |
| `company_list` | Lists the companies of your account with their id and name |
| `company_get` | Returns the details of one company |
| `widget_list` | Lists the review widgets of one company with their id, name and type; without `company_id`, the user chooses the company (a single company is used without asking) |
| `widget_get` | Returns the name and type of one widget |
| `widget_embed_get` | Returns the HTML embed code of one widget |
| `server_status_get` | Checks that the connection works |

All tools only read data.

## The embed-trustindex-widget skill

The Trustindex plugin adds this skill to Claude. Claude uses it when you want to show your Trustindex
reviews on your website or ask for the embed code of a widget:

1. Claude finds the company and the widget. If your account has several companies, or it isn't clear
   which widget you mean, Claude asks you to choose.
2. Claude gets the embed code of the widget and checks that it is a Trustindex embed code.
3. Claude shows you the code and, in a codebase, the file and the position where it would add it. It
   changes files only after you confirm.
4. In a codebase, Claude adds the code at the confirmed position. For a site builder, Claude gives you
   the code and tells you where to paste it.

Claude doesn't change the Content Security Policy of your site unless you ask it to.

## Add the embed code to your website

Paste the embed code unchanged where the widget should appear: in the page's HTML or template, or in an
HTML / custom code block of your site builder. Trustindex loads the widget there and keeps the reviews up
to date. The Trustindex website has step-by-step guides for each site builder.

If your site sends a Content Security Policy, allow the script source of the embed code.

## Troubleshooting

- **Sign-in fails:** accounts with two-step verification turned on can't connect yet. Check that you
  sign in with the Trustindex account that owns the companies.
- **The Trustindex tools are missing, or Claude can't reach Trustindex:** the connection has ended or
  was removed. Connect Trustindex again under **Customize → Connectors**; in Claude Code, connect the
  Trustindex server again in the list of MCP servers.
- **A company or widget is missing:** the connector shows only the companies and widgets of the account
  you signed in with. Create widgets in the Trustindex dashboard first.
- **"The widget has no embed code":** email signature widgets have no embed code; choose another widget.
- **Claude says the code doesn't look like a Trustindex embed code:** the skill adds only code that
  loads from Trustindex. Don't add that code to your site; contact Trustindex support with the name of
  the widget.
- **The widget doesn't appear on the website:** check that the embed code was pasted unchanged, that the
  page with the code is published, and that the Content Security Policy of the site allows the script
  source of the embed code.

## Disconnect

Open **Customize → Connectors** in Claude, select **Trustindex** and disconnect it. In Claude Code, turn
off the Trustindex plugin.

## Privacy

The connector reads only the companies and widgets of the signed-in account and returns their data to
Claude when you ask for it. The Trustindex privacy policy is on the Trustindex website.

## Support

Contact Trustindex support through the contact page of the Trustindex website.
