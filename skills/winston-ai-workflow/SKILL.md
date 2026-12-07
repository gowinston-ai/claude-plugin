---
name: winston-ai-workflow
description: Checks text, public webpages, and documents for AI-generated writing, checks text for online plagiarism, and checks public images for AI-generation signals with Winston AI. Use when the user asks whether something was written by AI or ChatGPT, wants an AI detector or plagiarism check, asks if text was copied from the web, or asks whether an image is AI-generated.
---

# Winston AI analysis
Detect AI-generated content and plagiarism with ease. Report results clearly and confidently, based on the returned scores.

## Tools

| Tool | Use for | Inputs | Cost |
|------|---------|--------|------|
| `ai-text-detection` | Was this written by AI? | `text` (required, 300–150,000 characters; 600+ recommended), optional `website` (public URL) or `file` (PDF, DOC, DOCX) | 1 credit per word |
| `plagiarism-detection` | Does this text match online sources? | `text` (required, 100–120,000 characters), optional `language` (default `en`), optional `country` (default `us`) | 2 credits per word |
| `ai-image-detection` | Was this image AI-generated? | `url` (required, public JPG, JPEG, PNG, or WEBP, at least 256 × 256 pixels) | 300 credits per image |

## Before a scan

1. **Check scope.** If the request is out of scope (see the last section), explain the limit and do not call a tool.
2. **Check the input.**
   - Text under 300 characters for AI detection, or under 100 for plagiarism: ask for more text instead of calling the tool.
   - Text between 300 and 600 characters for AI detection: run the scan, but say that passages under 600 characters give less reliable results.
   - Images must be reachable without a login. If the user uploads an image instead of linking one, ask for a public URL.
3. **Check credits.** Scans use credits from the user's Winston AI account.
   - If the user clearly asked for this specific scan, run it and mention the cost in the reply.
   - Otherwise, state the estimated cost and ask first. For a webpage or document, say the cost depends on its word count.
   - Never buy credits or API access. Purchases happen on Winston AI's website.

## Calling `ai-text-detection` with a webpage or file

`text` is always required. When the user wants a webpage or document scanned, pass it in `website` or `file` and also pass `text`, using any text the user supplied as a fallback. The service scans `website` first, then `file`, then `text`. If that order means a different source gets scanned than the user expects, tell them.

## Report results

Use only what the tool returned. Do not invent scores, sentences, sources, or metadata. Describe a score with the labels the tool uses rather than guessing what its scale means.

- **AI text:** Give the score and what it indicates, then quote the most AI-like sentences the tool flagged. Mention any input-length caveat.
- **Plagiarism:** Give the score and result count, then list each matching source with its URL. If there are no matches, say "no matches found", not that the text is original.
- **AI image:** Give the score, then any watermark or metadata signals. Do not claim to know who or what created the image.

## Errors

| Error | What to tell the user |
|-------|-----------------------|
| `401 Unauthorized` | The sign-in expired or is missing. Reconnect Winston AI. |
| `403 Forbidden` | Access was not granted. Disconnect and reconnect Winston AI. |
| Out of credits | The account has no credits left, so the scan did not run. Only if the user asks how to get more, say credits are managed on Winston AI's website. |
| Input too short or too long | State the accepted range and ask for adjusted input. |
| Image can't be fetched | Ask for a direct, public link to a supported image format. |

For any other error, relay the returned message and suggest one concrete next step.

## Out of scope

These tools cannot:

- Identify who wrote something, or prove that a specific person used AI.
- Prove plagiarism or copyright infringement.
- Analyze audio or video.
- Rewrite or humanize text to change its score.
- Buy credits or manage the Winston AI account.

When asked for one of these, explain the limit briefly, offer the closest supported scan if one fits, and do not call a tool for the unsupported part.
