# ColorBliss MCP

Make printable coloring pages with [ColorBliss](https://colorbliss.com/) right from your chat.

Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.colorbliss) as `com.colorbliss/colorbliss`.

Ask your assistant to draw a page, find one you’ve saved, or collect images from a chat into a coloring book. ColorBliss hosts the MCP server; there’s nothing to install from this repository.

## Connect

You can list the tool catalog without signing in. **Tool use is in beta** and requires a ColorBliss account with MCP access and an OAuth connection or a scoped API key. The setups below are configuration examples, not a list of tested clients. If your client asks for a transport, choose **Streamable HTTP**.

**Claude Desktop:** Open [Connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), add a custom remote connector named `ColorBliss`, and paste this URL. Choose Connect, sign in to ColorBliss, and review the permissions. Use the connector settings, not the local desktop JSON file.

```text
https://colorbliss.com/api/mcp
```

**ChatGPT:** Where your plan and workspace allow custom apps, open Settings → Apps, enable developer mode in advanced settings if needed, and create an app with these values. Complete the ColorBliss sign-in when prompted.

```text
Name: ColorBliss
MCP server URL: https://colorbliss.com/api/mcp
Authentication: OAuth
```

**Cursor:** For the API-key preview, create a scoped key in ColorBliss Settings → API keys and set `COLORBLISS_API_KEY` in the environment that starts Cursor. Merge this entry into `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "colorbliss": {
      "url": "https://colorbliss.com/api/mcp",
      "headers": { "Authorization": "Bearer ${env:COLORBLISS_API_KEY}" }
    }
  }
}
```

**VS Code:** Merge the following into `.vscode/mcp.json`, start the server, and enter your scoped ColorBliss key at the password prompt. The key itself stays out of the file.

```json
{
  "inputs": [
    { "id": "colorblissKey", "type": "promptString", "description": "ColorBliss API key", "password": true }
  ],
  "servers": {
    "colorbliss": {
      "type": "http",
      "url": "https://colorbliss.com/api/mcp",
      "headers": { "Authorization": "Bearer ${input:colorblissKey}" }
    }
  }
}
```

Select only the permissions you need. For a first connection check, grant `account:read` and ask “How many ColorBliss credits do I have?” This reads your balance without spending credits. Never paste an API key into chat.

## What it does

| Tool | What to give it and what you get back |
| --- | --- |
| `get_account` | No inputs. Check your API access, credit balance, and generation costs. |
| `list_styles` | Browse built-in and personal styles; use `limit` and `cursor` to page through the list. |
| `create_coloring_page` | Give it a `prompt` and a new `request_id` (UUID) to start one page. Optionally choose `style`, `quality`, `aspect_ratio`, and `prompt_improver`. Reuse the same ID if you retry. |
| `get_job` | Pass either `request_id` or `job_id` to check a generation and get its PNG link when ready. |
| `search_pages` | Find your saved pages by optional `query`, with `limit` and `cursor` for pagination. |
| `get_page` | Pass a saved `page_id` to get a fresh five-minute PNG download link. |
| `create_folder` | Give it a `folder_name` to create or reuse a folder, a `folder_id` to select one, or neither to use today’s chat folder. |
| `import_image` | Save a chat image using `image.download_url` and `image.file_id`; optionally choose a destination by `folder_id` or `folder_name`. |
| `get_folder_status` | Pass either `folder_id` or `slug` to check the page count and see whether the book is ready to order. |
| `create_custom_style` | Give it a `name`, a PNG or JPEG reference `image` (up to 4 MB), and a `request_id` to create a reusable style. Requires a plan that includes custom styles. |
| `convert_photo` | Give it one attached `image` and a `request_id` to queue a photo-to-coloring-page conversion. Reuse the same ID if you retry. |
| `get_photo_conversion` | Pass the conversion’s `request_id` to check progress and get a fresh five-minute PNG link when it’s ready. |
| `convert_photos` | Give it up to 50 attached `images` and a `request_id` to queue a batch. Requires a plan that includes bulk photo conversion and uses credits per photo. Reuse the same ID if you retry. |
| `get_photo_batch` | Pass the batch’s `request_id` to see each photo’s progress and saved `page_id`. Use `get_page` with that ID for a download link. |
| `submit_feedback` | Give it a `category` and describe `what_happened` to report a problem to ColorBliss. Limited to three reports per account per day; no credits used. |

## Try it

> Make a coloring page of a young witch riding her bicycle down a village street. Draw it in a whimsical anime style and give me the PNG when it’s ready.

<img src="examples/bicycle-witch.png" width="280" alt="A young witch in a pointed hat rides a bicycle with a wicker basket past village houses.">

Example coloring page from the [ColorBliss homepage](https://colorbliss.com/).

> Save the coloring page I made in this chat to a folder called Village Adventures. How many more pages do I need before I can print the book?

## Limits and pricing

Importing chat images and organizing folders do not spend generation credits. With four or more pages in a folder, you can follow its order link to choose print options and check out on the ColorBliss website.

Generating a page from a prompt or converting a photo uses credits. Paid REST API eligibility is separate from MCP access: prompt generation in MCP uses your account’s credits regardless of plan. Check `get_account` for your balance and prompt-generation costs, or see [ColorBliss pricing](https://colorbliss.com/pricing). Refreshing a saved PNG link does not generate or charge again.

## Support and privacy

Email [help@colorbliss.com](mailto:help@colorbliss.com) for beta access or connection help. Your assistant can access only the ColorBliss account and permissions you authorize. Revoke an OAuth connection in Settings → MCP connections, or revoke an API key in Settings → API keys. See the [ColorBliss privacy policy](https://colorbliss.com/privacy).
