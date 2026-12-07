# Winston AI

Detect AI-generated text, AI-generated images, and plagiarism from a conversation with Claude.

## What it does

- **AI text detection:** Find out whether text was written by a human or AI. You get a confidence score and the sentences that read most like AI. Works on pasted text, public webpages, and PDF, DOC, or DOCX files.
- **AI image detection:** Find out whether an image was AI-generated, using its metadata, watermark detection, and a machine learning model. Works on public JPG, JPEG, PNG, and WEBP images.
- **Plagiarism detection:** Compare text against billions of web pages and see the original sources it matches.

## Use it

1. Add the plugin, then connect Winston AI from the plugin's Connectors tab and sign in with your Winston AI account.
2. Ask Claude in plain language, for example:
   - "Was this written by AI?" followed by the text
   - "Check this for plagiarism:" followed by the text
   - "Is this image AI-generated?" followed by a public image link

Claude picks the right tool, runs the scan, and summarizes the score and details it returns.

## Requirements and credits

You need a Winston AI account. Each scan uses credits from that account: 1 credit per word for AI text detection, 2 credits per word for plagiarism detection, and 300 credits per image. Credits are purchased on [Winston AI's website](https://gowinston.ai), not in the plugin.

AI text detection needs at least 300 characters; results are more reliable above 600. Plagiarism detection needs at least 100 characters.

## Data

When you run a scan, the plugin sends only what you ask it to check to Winston AI's server at `api.gowinston.ai`: the text, the webpage or document link, or the image link. Sign-in uses OAuth with your Winston AI account; the plugin never sees or stores your password. The plugin itself stores nothing. Winston AI handles scan data as described in its [privacy policy](https://gowinston.ai/privacy-policy/).

## Support

- Help center: [help.gowinston.ai](https://help.gowinston.ai/)
- MCP server documentation: [docs.gowinston.ai](https://docs.gowinston.ai/api-reference/mcp-server)
- Terms: [gowinston.ai/terms-conditions](https://gowinston.ai/terms-conditions/)

## License

Apache License 2.0. See [LICENSE](LICENSE).
