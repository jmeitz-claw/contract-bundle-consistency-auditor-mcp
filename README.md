# Contract Bundle Consistency & Cross-Reference Auditor: agent integration kit

Audit a bundle of related contract documents, for example a master agreement, statements of work, and exhibits, for structural consistency problems before the bundle is shared or signed. The auditor checks defined terms, section and exhibit cross-references, numbering, tables of contents, party names, dates, amounts, leftover redlines, and unfilled placeholders across 1 to 10 documents (`.docx`, text-based `.pdf`, `.md`, or `.txt`). It returns one JSON report with `status` of `pass`, `warn`, or `fail` and the document and location of each issue.

**Structural consistency QA only, not legal advice.** The auditor does not assess legal meaning, enforceability, clause fairness, or jurisdictional compliance, and it does not OCR scanned pages.

- Runs as `contract-bundle` mode of the Actor `balmy_carving/docx-visual-layout-qa-verifier`: https://apify.com/balmy_carving/docx-visual-layout-qa-verifier
- The same Actor also checks single Word `.docx` documents for visual and layout defects in its default `docx-visual-qa` mode.

This repository contains integration instructions and discovery files only. The auditor itself runs on Apify.

## Office QA Suite

| Format | Checker | Store listing | MCP endpoint |
| --- | --- | --- | --- |
| Spreadsheets and PDFs | Spreadsheet & PDF QA Verifier | https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier` |
| PowerPoint (`.pptx`) | PowerPoint Visual & Layout QA Verifier | https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier` |
| Word (`.docx`) | Word Visual & Layout QA Verifier | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |
| Charts (SVG, HTML, PNG) | Chart & SVG Visual Layout QA Checker | https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier` |
| HTML email and newsletters | HTML Email & Newsletter Rendering QA Checker | https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier` |
| Contract bundles | Contract Bundle Consistency & Cross-Reference Auditor (this kit, `contract-bundle` mode of the Word Actor) | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |

## Price per check

Pricing is pay-per-event. Platform usage costs are included.

| Event | Price | When it is charged |
| --- | --- | --- |
| `contract-bundle-checked` | $0.10 | Once per checked bundle, after the report is saved |
| `apify-actor-start` | $0.00005 | When the Actor starts (once for up to 1 GB of memory, then once per GB) |

No `contract-bundle-checked` event is charged when the bundle input is invalid (for example fewer than 1 or more than 10 documents) or a document URL is rejected (including by the private-address guard). These runs fail without writing a report. See the Pricing tab for current prices.

## Issue codes

The report uses 16 issue codes.

| Code | Severity | Meaning |
| --- | --- | --- |
| `CONTRACT_UNREADABLE` | error | A document could not be parsed, for example a corrupt `.docx` (`corrupt_zip`) or a PDF with no extractable text (`scanned_or_no_extractable_text`). |
| `CONTRACT_EMPTY_DOCUMENT` | error | A document is a valid container but has no extractable text. |
| `CONTRACT_TERM_USED_UNDEFINED` | error | A capitalized defined term is used but never defined in the bundle. |
| `CONTRACT_PARTY_NAME_MISMATCH` | error | Party names differ across documents in the bundle. |
| `CONTRACT_PLACEHOLDER_LEFT` | error | Unfilled placeholders such as `[●]`, `[TBD]`, or `{{name}}` remain. |
| `CONTRACT_XREF_SECTION_BROKEN` | error | A reference points to a section that does not exist. |
| `CONTRACT_XREF_EXHIBIT_MISSING` | error | A reference points to an exhibit that is not in the bundle. |
| `CONTRACT_TERM_DEFINED_UNUSED` | warning | A term is defined but never used. |
| `CONTRACT_TERM_DEFINED_TWICE` | warning | A term is defined more than once with different definitions. |
| `CONTRACT_TERM_CIRCULAR` | warning | Definitions refer to each other in a cycle. |
| `CONTRACT_NUMBERING_GAP` | warning | Section or clause numbering skips a number. |
| `CONTRACT_DATE_CONFLICT` | warning | The same labeled date differs across documents. |
| `CONTRACT_AMOUNT_CONFLICT` | warning | The same labeled amount differs across documents. |
| `CONTRACT_REDLINE_MARKUP_LEFT` | warning | Tracked changes or redline markup remain. |
| `CONTRACT_TOC_MISMATCH` | info | A table-of-contents entry does not match the document headings. |
| `CONTRACT_EXHIBIT_UNREFERENCED` | info | An exhibit in the bundle is never referenced. |

## MCP quickstart

Connect to the Apify MCP server scoped to the Actor (Streamable HTTP):

```text
https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier
```

Cursor configuration (`.cursor/mcp.json` or `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "contract-bundle-auditor": {
      "url": "https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Replace `<APIFY_TOKEN>` with your Apify API token, or omit the `headers` object to sign in with Apify OAuth. Do not commit a real token to a repository.

1. Call the tool `balmy_carving--docx-visual-layout-qa-verifier` with `"mode": "contract-bundle"` and a `documents` array.
2. Read the report with `get-dataset-items` using the dataset ID returned by the tool, or read the `OUTPUT` record from the run's key-value store.
3. Check the report's `status` and `issues`.

## REST quickstart

```bash
curl -X POST \
  "https://api.apify.com/v2/actors/balmy_carving~docx-visual-layout-qa-verifier/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "contract-bundle",
    "documents": [
      {"name": "MSA.docx", "contentBase64": "<base64 DOCX bytes>", "role": "msa"},
      {"name": "SOW-1.pdf", "url": "https://example.com/contracts/SOW-1.pdf", "role": "sow"},
      {"name": "Exhibit-A.md", "text": "# Exhibit A\n...", "role": "exhibit"}
    ],
    "bundleOptions": {"checkDefinedTerms": true, "checkCrossReferences": true, "checkPartyDateAmountConsistency": true}
  }'
```

## Input

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | string | `docx-visual-qa` | Set to `contract-bundle`. If omitted, a non-empty `documents` array with no `fileUrl` or `fileBase64` also selects contract bundle mode. |
| `documents` | array | — | 1 to 10 objects, at most 200 pages and 10 MB in total. Each has `name` (required) plus one of `contentBase64`, `text`, or `url` (public HTTPS), and an optional `role`. |
| `bundleOptions` | object | all checks on | Optional booleans `checkDefinedTerms`, `checkCrossReferences`, `checkPartyDateAmountConsistency`, and `language` (only `en`). |

## Output

One report per checked bundle, with `status`, `documents` (name, type, pages, bytes, SHA-256), `definedTerms`, `issues`, `crossDocument` observations, `summary` (including `byCode`), `notChecked`, and a `disclaimer`.

## Security notes

- Document `url` values must be public HTTPS. Private, loopback, and link-local addresses are rejected.
- Do not send documents containing secrets or personal data you are not allowed to share with a third-party service.

## Discovery files

- `server.json`: MCP Registry metadata for `io.github.jmeitz-claw/contract-bundle-consistency-auditor`.
- `.well-known/agent.json` and `.well-known/agent-card.json`: identical Agent Card discovery documents.
- `llms.txt`: short summary for language models.

## License

MIT. See `LICENSE`.
