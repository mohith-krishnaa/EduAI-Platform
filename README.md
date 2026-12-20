# EduAI Platform

An AI-assisted web platform for finding, retrieving, and summarizing information from policies, regulations, and government schemes.

**Live Demo:** https://mohith-krishnaa.github.io/EduAI-Platform/

## Purpose

Government information is often distributed across different portals and documents. EduAI is designed to make that information easier to search and understand through a natural-language interface.

## Core idea

```text
User query
   ↓
Search / retrieval
   ↓
Relevant source documents
   ↓
AI-assisted summarization
   ↓
Readable answer + source context
```

## Features

- AI-oriented natural-language search interface
- Retrieval/search-oriented workflow
- Policy and scheme information presentation
- Document-oriented information discovery
- Source-aware answer design
- Interactive browser UI

## Important design principle

For policy and regulatory information, generated text should not be treated as the source of truth. Important answers should be verified against the underlying authoritative documents.

## Tech stack

The implementation is browser-based and the current UI is contained in the repository's web source. See the source files for the current implementation details.

## Live usage

Open the live demo above to evaluate the interface directly. The repository remains the source for the implementation and documentation.

## Disclaimer

EduAI is an information-retrieval and summarization project. Users should verify important policy, legal, eligibility, and regulatory decisions against the relevant official source documents.

## Demo authentication note

Authentication in this demo is simulated entirely in the browser. There are no built-in accounts: use **Register** to create a local demo account, which is stored only in your own browser (`localStorage`). Do not enter a real password, and do not reuse this pattern for production data — a real deployment needs server-side authentication.

## License

MIT — see `LICENSE`.

## Author

**Mohith Krishnaa** — [@mohith-krishnaa](https://github.com/mohith-krishnaa)
