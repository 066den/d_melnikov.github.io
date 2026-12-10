# d-melnikov.github.io
My web site

## CV editor

Open `/md-cv/` on the website or through a local HTTP server. The editor loads
`md-cv/product-engineer.md` and `md-cv/senior-frontend-developer.md` using fetch;
opening `index.html` directly with a `file://` URL is not supported.

Use **CV version** to switch between Product Engineer and Senior Frontend
Developer. Each version keeps its own edits while the page remains open.
Reloading the page restores the Markdown files. **Print** exports the currently
selected draft through the browser's print dialog (including Save as PDF).
