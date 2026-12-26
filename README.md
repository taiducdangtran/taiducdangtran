# Trần Đăng Đức Tài

I am the founder of [DeerWP](https://www.deerwp.com/en), a self-hosted ecommerce platform built in Vietnam. I also maintain MCP servers that let AI assistants such as Claude work inside video editing software.

## DeerWP

DeerWP combines a storefront, a drag-and-drop page builder and an admin in one system that runs on the store owner's server. Its MCP server lets Claude, ChatGPT and Cursor work in the store admin under the signed-in user's own role. The core is proprietary and sold as a one-time purchase; the repositories below are public.

| Repository | What it is |
| --- | --- |
| [DeerWP/docs](https://github.com/DeerWP/docs) | Features, pricing, MCP, webhooks and Store API, in English and Vietnamese |
| [DeerWP/storefront-starter](https://github.com/DeerWP/storefront-starter) | A small Next.js app that reads products from a DeerWP store |
| [DeerWP/webhook-receiver](https://github.com/DeerWP/webhook-receiver) | A Node.js receiver that verifies DeerWP webhook signatures |
| [DeerWP/mcp-examples](https://github.com/DeerWP/mcp-examples) | Client configuration, prompts and scripts for managing a store from Claude, ChatGPT and Cursor |
| [DeerWP/store-api-examples](https://github.com/DeerWP/store-api-examples) | Reading products, prices and ratings in JavaScript, Python and PHP |
| [DeerWP/migrate-from-wordpress](https://github.com/DeerWP/migrate-from-wordpress) | Guide and scripts for moving a WordPress or WooCommerce site |

Website: [deerwp.com](https://www.deerwp.com/en) · [Demo](https://demo.deerwp.com) · [Pricing](https://www.deerwp.com/en/pricing) · [Contact](https://www.deerwp.com/en/contact)

## MCP servers for video editing

| Repository | What it controls | Built on |
| --- | --- | --- |
| [after-effects-mcp](https://github.com/taiducdangtran/after-effects-mcp) | Adobe After Effects | Fork of [ishu86/after-effects-mcp](https://github.com/ishu86/after-effects-mcp), substantially rewritten |
| [premiere-pro-mcp](https://github.com/taiducdangtran/premiere-pro-mcp) | Adobe Premiere Pro | Fork of [leancoderkavy/premiere-pro-mcp](https://github.com/leancoderkavy/premiere-pro-mcp) with local fixes |
| [capcut-mcp](https://github.com/taiducdangtran/capcut-mcp) | CapCut on macOS, by editing draft files | Uses [capcut-cli](https://github.com/renezander030/capcut-cli) |
| [davinci-resolve-mcp-pro](https://github.com/taiducdangtran/davinci-resolve-mcp-pro) | DaVinci Resolve | Fork of [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) with added tools |

## Other tools

| Repository | What it is |
| --- | --- |
| [telegram-jira-bot](https://github.com/taiducdangtran/telegram-jira-bot) | A Telegram bot on Cloudflare Workers that turns Vietnamese messages into Jira issues and sends reminders |
| [notebooklm-mcp-setup](https://github.com/taiducdangtran/notebooklm-mcp-setup) | Setup guide, in Vietnamese, for connecting Claude Code to Google NotebookLM through the `notebooklm-mcp` package |

## Tiếng Việt

Tôi là Trần Đăng Đức Tài, người sáng lập [DeerWP](https://www.deerwp.com), nền tảng website bán hàng cài trên máy chủ của chủ shop, gồm trang bán hàng, Page Builder kéo-thả và admin trong một hệ thống. Cổng MCP cho phép Claude, ChatGPT, Cursor làm việc trong admin bằng đúng role của người đăng nhập.

Tôi cũng duy trì các MCP server để trợ lý AI điều khiển After Effects, Premiere Pro, CapCut và DaVinci Resolve; nguồn gốc từng dự án ghi ở bảng trên. Ngoài ra có bot Telegram ghi việc vào Jira bằng tiếng Việt và hướng dẫn kết nối Claude Code với NotebookLM.

[Tài liệu DeerWP tiếng Việt](https://github.com/DeerWP/docs/blob/main/vi/tong-quan.md) · [Bảng giá](https://www.deerwp.com/pricing) · [Liên hệ](https://www.deerwp.com/contact)
