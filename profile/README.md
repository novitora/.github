<p align="center">
  <a href="https://novitora.com/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=banner">
    <img width="1120" alt="Novitora" src="banner.png" />
  </a>
</p>

Novitora is a REST API for files: send one, say what it should become, and get a link to the new file. It runs on the same conversion engine as the converters on [novitora.com](https://novitora.com).

- **Converts** documents, spreadsheets, presentations, images, vector drawings, audio, video, e-books, 3D models, CAD drawings, fonts and archives.
- **Works on files:** compresses PDFs, images and videos, merges and splits PDFs, makes scans searchable, removes backgrounds, cleans up recordings and saves web pages. [All tools](https://novitora.com/docs/api/tools)

**Free to start with an account and an email you verify, no card.** A test key costs nothing and runs on our sample files. For your own files, a new account has 250 free credits. [Get your API key](https://novitora.com/sign-up?redirect_url=%2Faccount%2Fapi-keys&utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=sign-up)

[Credits](https://novitora.com/docs/api/credits) says what a job costs. A job that fails costs nothing.

## Your first request

Paste your key in place of the placeholder:

```bash
export NOVITORA_API_KEY="paste-your-key-here"

curl "https://api.novitora.com/v1/tools/convert?wait=25" \
  -H "Authorization: Bearer $NOVITORA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "file": "https://novitora.com/samples/invoice.docx", "to": "pdf" }'
```

The answer describes the job. Its `download_url` is the link to the PDF, needs no key and works for 24 hours. The [docs](https://novitora.com/docs/api) do the same in Node.js and Python, and [with a file of your own](https://novitora.com/docs/api/files).

## Official SDKs

| Language | Install | Repository | Package |
|---|---|---|---|
| Node.js / TypeScript | `npm install @novitora/sdk` | [novitora/novitora-node](https://github.com/novitora/novitora-node) | [`@novitora/sdk` on npm](https://www.npmjs.com/package/@novitora/sdk) |
| Python | `pip install novitora` | [novitora/novitora-python](https://github.com/novitora/novitora-python) | [`novitora` on PyPI](https://pypi.org/project/novitora/) |

## Tools

Both run every tool, on one file or a whole folder.

| Tool | Use | Repository | Package |
|---|---|---|---|
| Command line | `npx novitora convert https://novitora.com/samples/invoice.docx --to pdf` | [novitora/novitora-cli](https://github.com/novitora/novitora-cli) | [`novitora` on npm](https://www.npmjs.com/package/novitora) |
| GitHub Action | `uses: novitora/novitora-convert-action@v1` | [novitora/novitora-convert-action](https://github.com/novitora/novitora-convert-action) | [Novitora Convert on GitHub Marketplace](https://github.com/marketplace/actions/novitora-convert) |

## Docs

| Page | What it covers |
|---|---|
| [Start](https://novitora.com/docs/api) | Make a test key and turn your first file into a PDF |
| [All tools](https://novitora.com/docs/api/tools) | What each tool does, which files it takes and what it costs |
| [Formats](https://novitora.com/docs/api/formats) | Every conversion, with the options each one takes |
| [Keys and rights](https://novitora.com/docs/api/authentication) | Make, limit and change keys |
| [Wait, ask or be called](https://novitora.com/docs/api/wait) | Three ways to get a result |
| [Webhooks](https://novitora.com/docs/api/webhooks) | We call a URL of yours when a job ends |
| [Limits](https://novitora.com/docs/api/limits) | File sizes, requests a minute and jobs at once |
| [When a job fails](https://novitora.com/docs/api/errors) | Every error code, and what to do about it |
| [API reference](https://novitora.com/docs/api/reference) | Every call, from the API's own [OpenAPI document](https://api.novitora.com/v1/openapi.json) |
| [How the API changes](https://novitora.com/docs/api/stability) | We try not to break what you build, and tell you at least 12 months before any part of it stops |
| [What changed](https://novitora.com/docs/api/changelog) | Every change to the API, newest first |

## Integrations

AI assistants use the same tools through our [MCP server](https://novitora.com/docs/mcp). Zapier, Make, n8n and more are tracked on [novitora.com/integrations](https://novitora.com/integrations). The API is plain HTTP, so any language can call it directly.

## Your files

Your files are gone when you say so. Most are gone after 24 hours, and none is kept longer than 7 days: [how long files stay](https://novitora.com/docs/api/retention). Encryption, GDPR and subprocessors: [Novitora security](https://novitora.com/security). Service health: [status.novitora.com](https://status.novitora.com). Questions: [support@novitora.com](mailto:support@novitora.com).
