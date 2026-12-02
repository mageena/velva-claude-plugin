# Velva for Claude

Work with your Velva account from Claude: your projects and boards, your Library, 3D previz takes, character rigs, jobs in the apps on your computer, and posts to the social accounts you connected in Velva. Every price is quoted before anything is charged.

This plugin holds one skill and one connection to Velva's hosted MCP server for Claude, `https://velva.ai/mcp/claude`.

## What this connection does not do

It does not generate pictures, clips, sounds or 3D models, and it cannot run a board. Those are made in Velva itself at [velva.ai](https://velva.ai). The server's list of tools for this address is fixed, and none of them calls a generative image, video or audio model. The consent page says the same before you allow the connection.

## What it does

| Area | Tools |
|---|---|
| Your account | `whoami`, `credit_balance`, `credit_history`, `spending_summary`, `storage_usage`, `my_plan` |
| Projects and boards, read and filed, never run | `list_projects`, `get_project`, `create_project`, `rename_project`, `save_version`, `list_versions`, `list_trash`, `restore_project`, `list_boards`, `get_board`, `list_templates`, `clone_template` |
| Your Library | `list_library`, `view_media`, `bring_in_file`, `search_stock` |
| A 3D previz take | `quote_directed_take`, `start_directed_take`, `get_directed_take`, `stop_directed_take` |
| A rig for a 3D character | `rig_character`, `get_rig` |
| Jobs in the apps on your computer | `list_desktop_apps`, `start_app_job`, `list_app_jobs`, `get_app_job`, `list_frames`, `answer_checkpoint`, `note_app_job`, `pause_app_job`, `resume_app_job`, `stop_app_job` |
| Social accounts and ad results | `list_social_accounts`, `post_to_social`, `cancel_social_post`, `ad_results` |

A 3D previz take is a planning aid, not a finished film: plain grey figures on a house set with the cameras, the blocking and the timing. A language model writes the shot plan from your brief, and Blender builds and renders it in Velva's cloud. The quote names the model that directs it.

A job in Blender, After Effects, Houdini or DaVinci Resolve runs on your own computer through the Velva Companion, in a file you choose. The app job tools are listed only when Velva offers them to your account.

Nothing is deleted through this connection. A project you remove in Velva can be restored from its Recently Deleted.

## Install from source

In Claude Code, add the marketplace from the source checkout. Run these commands from the folder that holds `.claude-plugin/marketplace.json` and `velva/`:

```sh
claude plugin marketplace add ./
claude plugin install velva@velva
```

For a temporary development session with just the plugin folder, run `claude --plugin-dir ./velva` from its parent folder. The included skill is available as `/velva:velva`.

## Connect your account

Install the plugin, enable its Velva MCP server, and complete the OAuth sign-in when Claude asks. Use your normal Velva account, and read the permissions on Velva's consent page before you allow access. The plugin contains no API key, password, local executable or background worker. Claude manages the connection's credentials; do not paste credentials into a conversation.

A Velva account is required. Paid work uses that account's Velva credits. Installing the plugin does not buy credits or subscribe to a plan.

## Examples

- “List my Velva projects and open the latest lighting study.”
- “What did I spend in Velva this week, and on what?”
- “Bring this picture into my Velva Library and file it in the campaign project.”
- “Quote a six second 3D previz take: a slow push in on a lighthouse keeper at the door. Show me the price first.”
- “Rig the character in my 3D Scene project for no more than the quoted credits.”
- “Post the approved clip from my Library to LinkedIn tomorrow at nine.”

## Working rules

The assistant reads the tools the connected server declares and uses only those. Paid work is quoted first: a 3D previz take, a rig and an app job each state their price, and none runs above the most the assistant names. A price of 100 credits or more is answered with the price alone until you say yes. A started job is followed by its id until it finishes or fails; a submitted job is not a finished result. Posting to a social account happens only on your explicit instruction.

The connector and the plugin are separate directory submissions. Installing from source does not mean either has passed directory review.

## Data and service behavior

The bundle contains one skill and one remote MCP connection to `https://velva.ai/mcp/claude`. It installs no dependencies and runs no local scripts, hooks, executables or background workers. It has no analytics or storage of its own.

When Claude calls a Velva tool, it sends that request's arguments and the inputs it names to Velva. Depending on the tool and the permissions you granted, Velva returns account information, project details, Library media, live quotes, job status or links. The connection does not receive the whole conversation or Claude's memory. Requests can contain personal data, including names, media that shows people, and information in a connected account.

Velva passes the inputs a task needs to the services that carry it out: its storage, the stock search, the language model that directs a 3D previz take or an app job, the rigging service, and the social or ad accounts you connected. Posting, scheduling and other outside changes need your explicit instruction and a declared tool for that change. Files, projects, connection records and billing records are kept by the hosted service as the [privacy policy](https://velva.ai/privacy) explains. The plugin sets no retention period of its own.

Use of Velva and of any file in it stays subject to the [service terms](https://velva.ai/terms).

## Help and account access

- [Support](https://velva.ai/support)
- [Privacy](https://velva.ai/privacy)
- [Terms](https://velva.ai/terms)

Manage or revoke the assistant's connection in your Velva account settings. If a permission was not granted, the assistant explains the missing permission; it never asks for a password or switches to another person's account.

The MIT license covers this plugin bundle only. Velva's hosted service, your account, credits and files, and third-party assets remain governed by their own terms.
