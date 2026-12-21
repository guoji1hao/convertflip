# ConvertFlip

Convert a Word report to PDF, extract a table from a PDF, or combine photos into one PDF from Claude Code, Codex or OpenClaw. The skill uses [ConvertFlip](https://fileconvert.page) in the cloud. Your agent asks before sending documents. The first conversion needs no account, payment or API key.

## Install

Use Python 3.9 or later, a private OS account and HTTPS access to `fileconvert.page`. The Python script uses only the standard library. Choose one installation method. If a personal ConvertFlip skill already occupies the destination, keep it in place and install this version in a separate private workspace. Do not merge the two folders, copy private access files or overwrite the old installation.

For Claude Code or Codex, run the [skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) with Node.js available. Select your agent when prompted.

```sh
npx skills add guoji1hao/convertflip@v1.0.0 --skill convertflip
```

For OpenClaw, use its [Git installer](https://docs.openclaw.ai/tools/skills).

```sh
openclaw skills install git:guoji1hao/convertflip@v1.0.0
```

Alternatively, copy this release into a new `convertflip` directory under `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code. Start a fresh agent session. On a remote gateway, Python, file access and network access must be available where the agent runs. If its sandbox blocks access, use a trusted environment with those permissions.

## Try a report

> Use ConvertFlip to turn report.docx into a PDF. Save it beside the original.

1. Your agent checks the file and your allowance. Confirm the upload only if you are allowed to share the report with ConvertFlip.
2. The script uploads the document over HTTPS and saves a verified PDF. If a PDF with that name already exists, it chooses a numbered name.
3. Keep the batch ID to recover a result. You can ask the agent to download it again or delete the cloud files early. Download links expire within ten minutes. Your device can request fresh links while the files are retained.

For three reports, one result uses one conversion. As a guest you can choose one first. If you want to continue, open [Connect a device](https://fileconvert.page/skill/connect), sign in with Google, check the client and execution environment, and enter the code shown by your own agent. Ask the same skill to process the remaining two reports. A new free account then has three conversions left that month.

## Twelve tools

| Task | Inputs and results |
| --- | --- |
| Office to PDF | Word DOCX, Excel XLSX and PowerPoint PPTX each have their own PDF converter. |
| PDF to Office | Export DOCX, XLSX or PPTX. Each PPTX slide contains a page image. Scans may need OCR for editable text. |
| PDF to images | Export JPG or PNG pages. Multiple pages can arrive in a ZIP file. |
| PDF to Markdown | Extract text and structure. Complex page layouts may change. |
| Merge images | Combine up to 16 JPEG, PNG or WebP images into one PDF in your chosen order. |
| Convert images | Convert between JPEG, PNG and WebP. |
| OCR | Extract English and Simplified Chinese text from a PDF, JPEG or PNG. Check critical numbers against the original. |

Guests and free accounts can submit up to 20 MiB per file and 32 MiB per task. A batch accepts at most 100 input files. Each result can be up to 48 MiB. Page, pixel and processing limits also apply.

## Allowance and cost

The client is free to install. A guest has one successful conversion across all tools. A registered free account has five cloud conversions per UTC calendar month shared with the website and every connected client. One successful independent conversion uses one unit. Six photos combined into one PDF use one unit. Failed tasks, cancellations before completion and repeat downloads use none.

You can wait for the next free reset or review [PayPal membership and current prices](https://fileconvert.page/app#/billing). The monthly plan costs US$3, with a US$1 first month for eligible accounts. Annual membership costs US$28.80. Either plan includes 500 conversions each month with no rollover. The script never takes payment.

## Privacy and recovery

- Keep sensitive documents offline unless their owner permits cloud processing. Before confirmation, planning checks the service allowance and reads selected files locally. It sends no document bytes, paths or names. After confirmation, the service receives the selected bytes, generic filenames, tool options and task metadata. Documents can contain embedded personal information.
- Guest originals and results expire 24 hours after upload. Free accounts default to 24 hours. Members can select one hour to seven days on the website. You can request earlier deletion. Access ends immediately on deletion or expiry, and storage cleanup runs separately. [Read the processing policy](https://fileconvert.page/en/privacy-processing).
- The client identifies its host application and installation source when known, and acknowledges verified downloads. To opt out of optional analytics, ask your agent to include `"analytics":false` in every command. A suspicious request can require a separate browser check before upload.
- A random guest credential, connection state and recent batch references stay outside the skill folder in Windows Credential Manager or private `~/.convertflip` files on Unix. Keep the OS profile private. Reinstalling the skill preserves access. Losing the original profile or resetting an ephemeral sandbox can prevent guest recovery. Signing in keeps your previous guest files separate.
- When a transfer fails, ask the agent to check the original batch, then retry the download into a writable directory. Include the guest identity if you signed in later. If a file changed before upload, confirm a new plan. Never share private download links or credentials.
- To disconnect, [revoke the device](https://fileconvert.page/app#/integrations) using its eight-character suffix and ask the skill to sign out locally. Local sign-out alone leaves the remote device authorization intact.

See [the skill instructions](SKILL.md) for the JSON interface. The client is distributed under [MIT-0](LICENSE).
