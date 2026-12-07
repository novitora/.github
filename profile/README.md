<p align="center">
  <a href="https://novitora.com/?utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=banner">
    <img width="1120" alt="Novitora" src="banner.png" />
  </a>
</p>

Novitora is a REST API for converting files: send a file and the format you want, and get a download link back. It runs on the same conversion engine as the converters on [novitora.com](https://novitora.com), and it is in beta.

- **Converts** documents, spreadsheets, presentations, images, vector drawings, audio, video, e-books, 3D models, CAD drawings, fonts and archives.
- **Works on files:** compresses PDFs and images, merges and splits PDFs, makes scans searchable and combines images into one PDF.

**Free to start with an account and an email you verify, no card.** [Get your API key](https://novitora.com/sign-up?redirect_url=%2Faccount%2Fapi-keys&utm_source=github&utm_medium=referral&utm_campaign=org-profile&utm_content=sign-up)

[Limits](https://novitora.com/docs/api/limits) shows what a free account can run each month, and [pricing](https://novitora.com/pricing) has the paid plans.

## Your first request

Paste your key in place of the placeholder:

```bash
export NOVITORA_API_KEY="paste-your-key-here"

curl -X POST "https://api.novitora.com/v1/convert/png/jpg" \
  -H "x-api-key: $NOVITORA_API_KEY" \
  -F "file=@photo.png"
```

The response names the converted file and gives a link to download it, valid for one hour. The [quick start](https://novitora.com/docs/api/quick-start) walks through it in cURL, Node.js and Python.

## Docs

| Page | What it covers |
|---|---|
| [Quick start](https://novitora.com/docs/api/quick-start) | Make a key and convert your first file |
| [Authentication](https://novitora.com/docs/api/authentication) | API keys and signed URLs |
| [Formats](https://novitora.com/docs/api/formats) | Every conversion the API runs, with the options each one takes |
| [Operations](https://novitora.com/docs/api/operations) | Compress, merge, split and OCR PDFs, compress images, combine images into one PDF |
| [Jobs](https://novitora.com/docs/api/jobs) | Waiting for a result, checking a longer job, deleting files |
| [Limits](https://novitora.com/docs/api/limits) | File size, requests a minute, jobs at once and calls a month |
| [Errors](https://novitora.com/docs/api/errors) | Status codes, common messages and why a conversion fails |
| [API reference](https://novitora.com/docs/api/reference) | Every endpoint, from the API's own [OpenAPI document](https://api.novitora.com/v1/openapi.json) |
| [Changelog](https://novitora.com/docs/api/changelog) | What changed in the API, newest first, with breaking changes marked |

## Official SDKs, CLI and GitHub Action

| Tool | Install / use | Package |
|---|---|---|
| Node.js / TypeScript SDK | `npm install @novitora/sdk` | [`@novitora/sdk`](https://www.npmjs.com/package/@novitora/sdk) |
| Python SDK | `pip install novitora` | [`novitora`](https://pypi.org/project/novitora/) |
| CLI | `npx novitora convert sample.png --to webp` | [`novitora`](https://www.npmjs.com/package/novitora) |
| GitHub Action | `uses: novitora/novitora-convert-action@v1` | [Novitora on GitHub](https://github.com/novitora) |

The API is also plain HTTP, so any language can call it directly, and the [quick start](https://novitora.com/docs/api/quick-start) has samples in cURL, Node.js and Python. More integrations (Zapier, Make, n8n and others) are tracked on [novitora.com/integrations](https://novitora.com/integrations).

## Your files

Files you send to the API, and their results, are deleted within 24 hours of the upload, or as soon as you ask ([jobs](https://novitora.com/docs/api/jobs#how-long-files-are-kept)). Encryption, GDPR and subprocessors: [Novitora security](https://novitora.com/security). Service health: [status.novitora.com](https://status.novitora.com). Questions: [hello@novitora.com](mailto:hello@novitora.com).
