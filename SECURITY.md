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

Dependabot and `npm audit` have reported high-severity advisories in **tar 7**, which came with the narration voice: `kokoro-js` needs `@huggingface/transformers` 3.x, which pins `onnxruntime-node` 1.21.0, which depends on tar 7.

**This repo is fixed.** Since 1.2.1, `package.json` overrides `onnxruntime-node` to 1.30.0, which doesn't use tar at all (it uses adm-zip 0.6.1, which has no known advisories). The voice works the same, and `npm audit` is clean.

**If you install Bezel Film from npm, you may still see the alert.** npm only applies overrides in the project you run `npm install` in, not in the packages it installs. So until `kokoro-js` moves to transformers 4, your project will still get `onnxruntime-node` 1.21.0 and tar 7. To clear it, add the same override to your own `package.json` and run `npm install` again:

```json
"overrides": {
  "onnxruntime-node": "1.30.0"
}
```

**Why the risk is low anyway.** Bezel Film never uses tar itself. `onnxruntime-node` 1.21.0 uses it in its install script only, and only on Linux x64, to read optional NVIDIA GPU (CUDA) files that it downloads over HTTPS from Microsoft's own package feed. It lists the archive and copies out a few named files itself; it never uses tar's extract function, which most of the advisories are about. To avoid it completely, skip the GPU download, which Bezel Film doesn't use: `ONNXRUNTIME_NODE_INSTALL_CUDA=skip npm install bezel-film`.

**Why not force tar 8?** tar 8 changed `tar.t()` so it no longer returns a stream, which breaks `onnxruntime-node` 1.21.0's install script on every Linux x64 machine.

The full fix is upstream: when `kokoro-js` moves to transformers 4, Dependabot will bring it in for everyone, and this note will go.
