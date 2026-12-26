# ClipToTranscript skills

Choose a workflow for your assistant. Installation and discovery are free without a ClipToTranscript account.
The skills are optional: they add no tools or permissions. Add [ClipToTranscript MCP](https://cliptotranscript.com/mcp)
as a remote server and approve access through OAuth. Every tool call requires a current paid subscription.

## Install from GitHub

Run the command for the workflow you want:

```sh
npx skills add cliptotranscript/skills --skill video-transcription
npx skills add cliptotranscript/skills --skill youtube-summarizer
npx skills add cliptotranscript/skills --skill video-to-flashcards
npx skills add cliptotranscript/skills --skill video-to-quiz
npx skills add cliptotranscript/skills --skill lecture-to-study-guide
npx skills add cliptotranscript/skills --skill video-repurposing
```

## Check a local checkout

Run `node --test` for offline mock MCP traces and `npx skills add . --list` to inspect the six workflows.
The JSON examples describe calls in order. Only `args` are tool inputs. `$` names are placeholders,
including `$poll_after_seconds` for the delay before repeating a pending poll. `show` uses fields from that step’s response.

## Publish to the MCP Registry (maintainers)

Check the [registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=cliptotranscript) first.
Only bump `server.json` for changed metadata. Use the official `mcp-publisher` CLI and an
[organization owner's token](https://modelcontextprotocol.io/registry/authentication) for `cliptotranscript`
with Members read access. Run in Bash from the repository root, then verify the version in the registry.

```bash
(
  set -e
  mcp-publisher validate
  read -rsp 'GitHub token: ' pat
  echo
  mcp-publisher login github --token "$pat"
  unset pat
  mcp-publisher publish --skip-existing
)
```
