# hkrime-model

Official public language, grammar, handwriting, and optional schema-pack repository for [hkrime](https://github.com/hazukieq/hkrime), [hkrime-ibus](https://github.com/hazukieq/hkrime-ibus), and [hkrime-win](https://github.com/hazukieq/hkrime-win).

All models published in Releases are trained exclusively on **public corpora** and contain no private user data or personal weights.

## Models & Packs (`releases/latest/download/`)

| File | Description | Size |
|---|---|---|
| `zh-hans.klm` | Simplified Chinese KenLM n-gram language model (public) | ~18.2 MB |
| `zh-hans_tlm.bin` | Simplified Chinese quantized Transformer language model (public) | ~7.6 MB |
| `hkhw.bin` | Offline handwriting recognition model (public) | ~6.1 MB |
| `ja_conn.hkconn` | Japanese Mozc POS connection matrix (`models/ja_conn.hkconn`, public) | ~12.8 MB |
| `ja-schema-pack.zip` | Complete Japanese schema pack (`japanese.toml` + Romaji/Kana tables + Mozc lexicon + `ja_conn.hkconn`) | ~20.1 MB |
| `SHA256SUMS.txt` | SHA-256 verification checksums for all release assets | — |

## Usage

Frontends (`hkrime` / `hkrime-ibus` / `hkrime-win`) download models and optional packs automatically from:

```
https://github.com/hazukieq/hkrime-model/releases/latest/download/<filename>
```
