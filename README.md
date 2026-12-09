# Document Translator

**A document-translation workflow designed to preserve structure, reading order, and terminology—not merely translate extracted text.**

Document Translator is an agent-oriented project for translating long documents, initially focusing on PDF workflows. It aims to keep the source document and translated output connected so readers can move through the material without losing page order, chapter structure, footnotes, tables, or important terminology.

A central direction is to expose document operations through a model-independent integration layer, including an MCP interface, so compatible AI agents and model providers can use the same document workflow.

## Core experience

The envisioned reader has two synchronized views:

- **Source view:** inspect the original document, navigate pages, and retain visual context.
- **Translation view:** read translated content in corresponding order, with links back to source locations.

The two views should remain aligned rather than becoming disconnected blocks of text.

## Intended capabilities

- **PDF ingestion:** inspect text, page boundaries, metadata, and document structure.
- **Reading-order preservation:** retain pages, sections, headings, paragraphs, and footnotes in sequence.
- **Parallel reading:** present source and translation together with synchronized navigation.
- **Terminology management:** maintain a glossary of names, technical terms, recurring phrases, and preferred translations.
- **Context-aware translation:** translate coherent sections with enough context to preserve meaning.
- **Tables and structured content:** preserve relationships where extraction quality allows.
- **OCR fallback:** support scanned pages through an explicitly configured OCR path and mark uncertain recognition.
- **Review and correction:** let users revise translations and retain approved terminology.
- **Export:** generate translated documents or structured outputs while documenting layout limitations.
- **MCP interface:** expose document listing, page/section retrieval, translation tasks, glossary access, and progress through a documented tool contract.

## Provider independence

The document workflow should not be hard-wired to one AI provider. Model calls should be supplied through configurable adapters or an external agent environment. MCP makes document capabilities accessible to compatible clients; it does not guarantee that every model can perform every task.

## Reliability requirements

- Never silently omit pages or reorder content.
- Preserve original page numbers and source-location references.
- Mark OCR uncertainty and extraction failures.
- Distinguish extracted source text from translated text.
- Do not claim exact layout preservation unless the output has been validated.
- Keep provider credentials out of document exports and source control.

## Current status

**Concept and architecture planning.** The first implementation should validate PDF extraction, page-to-text mapping, a parallel reader, glossary handling, and a minimal MCP tool surface before expanding into complex layouts.

## Initial roadmap

1. Define the document and page data model.
2. Prototype PDF text extraction and page mapping.
3. Build the source/translation parallel reader.
4. Implement glossary and section-level translation workflows.
5. Add OCR and structured-content handling with confidence reporting.
6. Publish a provider-neutral MCP interface and integration examples.
7. Add export formats and regression fixtures for difficult documents.

## Contributing

Contributions are welcome in PDF parsing research, OCR evaluation, translation workflow design, terminology systems, MCP interface design, accessibility, and test-document creation. Open an issue before major architectural changes.

## License

See [LICENSE](LICENSE).
