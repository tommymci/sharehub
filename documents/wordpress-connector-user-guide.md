---
title: "WordPress connector: user guide"
date: 2026-12-23
---

# WordPress connector: user guide

*Updated 23 December 2026 · for the marketing team*

The WordPress connector lets Claude read and update **masterconcept.ai** for you. You ask in plain words; Claude finds the page, shows you the change, and makes it after you say yes.

## Getting started

1. **Get access.** Ask Tommy to add your company Google account to the connector.
2. **Add it in Claude.** Settings → Connectors → Add custom connector → `https://mcp.mcai.dev/wp`, then sign in with your company Google account.
3. **Start a new chat.** Claude loads the tool list when a chat starts. After the connector is updated, open a new chat to get the new tools.
4. **Check it works.** Ask *"List your WordPress tools."* You should see 22.

## What you can ask

| You want to… | Try asking |
|---|---|
| See how a language site is set up | "Show me how the Australian (en-au) site is set up: header, footer, home and menus." |
| Fix a typo or a date on a page or post | "On the AI Governance page, change '2025' to '2026'." |
| Publish a new news post | "Write a news post for the AU site about …, save it as a draft, and show me." |
| Change a menu link | "In the AU footer menu, rename 'News' to 'Latest News'." |
| Change footer text | "In the AU footer, change the office address to …" |
| File a post properly | "Put post 88248 in News with the region Australia." |
| Add a new region or category | "Create the region 'Australia' for en-au." |
| Set the author | "Set the author of post 88248 to Homing." |
| Update SEO | "Give the AU About page a better SEO title and description." |
| Copy a page to another language | "Copy the English Partners page to en-au as a draft." |
| Hide or unpublish a page | "Make the old preview page private." |

## The 22 tools

You don't need to name tools: Claude picks them. This list shows what's possible.

**Find and check**

| Tool | What it does |
|---|---|
| `wp_find_page` | Finds pages and posts by title or address |
| `wp_site_map` | Shows how each language's header, footer, home page, popup and menus fit together |
| `wp_menus` | Lists the menus, or every link in one menu |
| `wp_list_terms` | Lists categories, tags and regions |
| `wp_template_read` | Reads the text inside a footer, home, popup or archive template |
| `wp_brand_guide` | Master Concept colours, fonts and layout rules |

**Create pages and posts**

| Tool | What it does |
|---|---|
| `wp_prepare` | Turns a design, document or web page into a page ready to upload |
| `wp_inspect` | Checks it before anything is written to the site |
| `wp_push` | Uploads it as a **draft** |
| `wp_publish` | Publishes a draft. Always a separate step |
| `google_form_fields` | Reads a Google Form so a page can include it |

**Edit**

| Tool | What it does |
|---|---|
| `wp_quick_edit` | Small text change to a page or post |
| `wp_template_edit` | Changes text in a footer, home, popup or archive template |
| `wp_menu_edit` | Adds, renames, moves or removes menu links |
| `wp_seo` | Reads or sets the SEO title and description |
| `wp_set_visibility` | Draft, private, published or password-protected |
| `wp_set_author` | Sets who a post is shown as written by |

**Organise**

| Tool | What it does |
|---|---|
| `wp_terms` | Sets a post's categories, tags and regions |
| `wp_term_create` | Creates a new category, tag or region in a language |

**Languages**

| Tool | What it does |
|---|---|
| `wp_copy_to_language` | Copies a page, post or template into another language as its own version |
| `wp_menu_copy_to_language` | Copies a whole menu into another language |

**Housekeeping**

| Tool | What it does |
|---|---|
| `wp_purge_cache` | Clears the site cache so visitors see the change |

## Good to know

- **Draft or live.** New pages and posts start as drafts. Menus, templates and edits to published posts go live straight away, so Claude shows the change and waits for your yes.
- **Languages.** The site has English, Taiwan (zh-hant), Hong Kong (zh-hk), Simplified Chinese (zh-cn) and Australia (en-au).
- **Post lists follow the page language.** Lists on the home pages show the page's own language first, then top up from the main language: English for Australia, Taiwan Chinese for Hong Kong and China.
- **Footer and home templates belong to Tommy's build.** You can edit them; tell Tommy afterwards so the change is copied into the build. A deploy stops rather than overwrite your edit.
- **The live home page is Karin's new design.** Check with Karin before changing it.
- **The header's look is site code.** Claude can change its links through the header menu, not its design.
- **Author.** Posts created through Claude show "mcp" as the author. Ask Claude to set the real writer.
- **Cache.** Claude clears the cache after a change. If a page still looks old, refresh or open it in a private window.
- **New regions.** A new region also needs its own tab on the archive page (News, Blog, …). Ask Tommy.

## What it can't do

- Change the header design, theme settings, plugins or WordPress settings
- Create new templates from scratch, or manage users
- Delete pages or posts permanently

**Connector link:** [https://mcp.mcai.dev/wp](https://mcp.mcai.dev/wp)
