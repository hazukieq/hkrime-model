# hkrime-model

Official public language & handwriting model repository for [hkrime](https://github.com/hazukieq/hkrime), [hkrime-ibus](https://github.com/hazukieq/hkrime-ibus), and [hkrime-win](https://github.com/hazukieq/hkrime-win).

All models published in Releases are trained exclusively on **public corpora** and contain no private user data or personal weights.

## Models (`releases/latest/download/`)

| File | Description | Size |
|---|---|---|
| `hakka.klm` | Hakka KenLM n-gram language model (public) | ~1.1 MB |
| `zh-hans.klm` | Simplified Chinese KenLM n-gram language model (public) | ~13.5 MB |
| `zh-hans_tlm.bin` | Simplified Chinese quantized Transformer language model (public) | ~7.6 MB |
| `hkhw.bin` | Offline handwriting recognition model (public) | ~6.1 MB |

## Usage

Desktop frontends (`hkrime-ibus` / `hkrime-win`) download models automatically from:

```
https://github.com/hazukieq/hkrime-model/releases/latest/download/<filename>
```
