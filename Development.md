# Development

## Commands

```bash
npm install        # install pinned dependencies
npm run dev        # Watch mode — rebuilds dist/ on every save
npm run build      # Production build (Vite → dist/)
npm run type-check # TypeScript check (no emit)
npm test           # vitest (137) + node --test spec-conformance checks (52)
npx playwright test# e2e suite (tests/e2e) — loads dist/ as an unpacked MV3 extension
```

After any build, **reload the extension** in `chrome://extensions` (click the ↻ icon on the extension card).

## Repository conventions

- **`dist/` is committed** and must rebuild byte-identically — run `npm run build` after source changes and include the regenerated `dist/` in the PR, or the CI dist-sync guard fails.
- **Line endings matter:** HTML files are forced to LF via `.gitattributes` (`*.html eol=lf`) because Vite preserves source line endings — Windows autocrlf must never smudge CRLF into the committed artifact. Other files keep their existing per-file line endings (check CRLF per file before editing).
- **CI gates every PR:** `npm test` (137 vitest + 52 node), the full Playwright e2e suite (9 specs, under xvfb), the dist-sync guard, and the CRLF-in-dist check.
- **Unit-test style:** modules with I/O use injected seams (e.g. `FetchFn` in `webResearch.ts`/`models.ts`/`agentrouter.ts`, injected storage in `journal.ts`) so tests exercise the real function with in-memory fakes — a fake fetch that rejects unexpected URLs loudly, and the real abort/timeout paths.

## Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feat/your-feature`
3. Make your changes and rebuild: `npm run build`
4. Open a Pull Request

Good first contributions:
- Adding a new provider (add a preset in `src/lib/openai-compat.ts`)
- UI improvements to the side panel
- Improving the accessibility tree parser

Good first issues are labeled [`good first issue`](https://github.com/staimoorulhassan/Claude-Free-Extension/issues?q=label%3A%22good+first+issue%22).
