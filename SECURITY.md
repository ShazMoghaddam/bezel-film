# Security

## Supported versions

Bezel Film is in early development. Security fixes go into the latest release only.

## Reporting a problem

Please don't open a public issue for security problems. Report them privately through [GitHub's private vulnerability reporting](https://github.com/ShazMoghaddam/bezel-film/security/advisories/new) instead.

Include what you found, how to reproduce it and what impact you think it has. You should hear back within a week.

## Things to know

- Bezel Film runs locally. The only network use is the one-time download of the voice model and headless browser, plus, when installing on Linux x64, the GPU files described below. While rendering, the browser is blocked from opening any connection.
- Text from a film file is escaped before it's drawn, and chart data is passed as data, so a film file can't run code (except `custom` scenes, once they exist).
- `custom` scenes run your own code in a headless browser. Only render film files you trust, just as you would only run scripts you trust.
- Optional paid voice services, when added, will read keys from environment variables only. Never put keys in a film file.

## Known alerts

### tar, through the narration voice (high, install time only)

`npm audit` and Dependabot report high-severity advisories in **tar 7**, which comes with the narration voice: `kokoro-js` needs `@huggingface/transformers` 3.x, which pins `onnxruntime-node` 1.21.0, which depends on tar 7.

**Why the risk is low.** Bezel Film never uses tar itself. `onnxruntime-node` uses it in its install script only, and only on Linux x64, to read optional NVIDIA GPU (CUDA) files that it downloads over HTTPS from Microsoft's own package feed. It lists the archive and copies out a few named files itself; it never uses tar's extract function, which most of the advisories are about. Taking advantage of it would need Microsoft's feed to serve a crafted archive.

**To avoid it completely**, skip the GPU download, which Bezel Film doesn't use: install with `ONNXRUNTIME_NODE_INSTALL_CUDA=skip npm install bezel-film`. Then tar is never given anything to read.

**Why it isn't fixed yet.** The fixes we tested made things worse:

- Forcing tar 8 breaks the install on every Linux x64 machine, because tar 8 changed the call the install script makes.
- `onnxruntime-node` 1.22 to 1.30 drop tar but use adm-zip 0.5, which has high-severity advisories of its own.
- `onnxruntime-node` 1.31 is clean, but it's ten versions newer than the transformers release the voice was built and tested with.

The real fix is upstream: transformers 4.x already uses a fixed `onnxruntime-node`. When `kokoro-js` moves to transformers 4, Dependabot will bring the fix in, and this note will go.
