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

Check the [1.0.0 listing](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.cliptotranscript%2Fcliptotranscript/versions/1.0.0) first. If it exists, stop.

Pushing `mcp-cliptotranscript-v1.0.0` on the approved commit starts the
[publication workflow](https://github.com/cliptotranscript/skills/actions/workflows/publish-mcp.yml).
To retry, select **Run workflow** on `master`. GitHub Actions authenticates via OIDC and checks
the exact root `server.json` for 1.0.0. Verify the listing after the run succeeds.
Future versions require a new manifest checksum, version and release tag in the workflow.
