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
