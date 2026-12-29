# Mokuya Lab Voices

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

Text-to-speech voice models for Mandarin Chinese (Taiwan), made by Mokuya Lab for reading novels aloud.
Every voice is synthetic: it was designed with a text prompt and does not imitate any real person.

## Voices

| ID | Name | Description | Version | Files |
|---|---|---|---|---|
| `b9` | 眠月 (female) | 輕柔慢語的女聲，適合睡前聽 | 1 | 128 MB (acoustic model, its own vocoder and tokens) |
| `b8` | 星鈴 (female) | 清亮靈動的少女聲 | 1 | 128 MB (acoustic model, its own vocoder and tokens) |
| `c2` | 青嵐 (male) | 清爽的少年聲 | 1 | 128 MB (acoustic model, its own vocoder and tokens) |
| `d6` | 沉川 (male) | 低沉有磁性的男聲 | 1 | 128 MB (acoustic model, its own vocoder and tokens) |
| `ruoxi` | 若汐 (female) | 溫柔的年輕女聲 | 2 | 129 MB (acoustic model, its own vocoder and tokens) |

`voices.json` lists every file with its download URL, size and SHA-256. Each voice is a
[Matcha-TTS](https://github.com/shivammehta25/Matcha-TTS) acoustic model plus a
[Vocos](https://github.com/gemelo-ai/vocos) vocoder, both exported to ONNX for
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (`OfflineTtsMatchaModelConfig`), 24 kHz mono.
The models take the token sequence listed in `tokens.txt` (Zhuyin-based phonemes with tones);
the text front end that turns Chinese text into these tokens is not included here.

## License

Copyright © 2026 Mokuya Lab. The voice models (`matcha.onnx`, `vocos.onnx`), their `tokens.txt`
files and `voices.json` are licensed under the
**[Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/)**
(CC BY-NC-ND 4.0). The full legal text is in [LICENSE](LICENSE); if anything below differs from it,
the legal text applies.

**You may**

- Download, use and run the models for personal, non-commercial purposes, such as listening to
  books for yourself, study, or non-commercial research.
- Share the unmodified files with others for non-commercial purposes, with attribution.

**You may not**

- **Use them commercially.** This includes selling or licensing the models, using them in a paid
  or ad-supported product or service, and selling or otherwise using audio generated with them for
  commercial purposes.
- **Share modified versions.** Do not distribute or publish anything derived from the models, for
  example a fine-tuned, retrained, distilled, merged, pruned, quantized or format-converted model,
  or a new voice trained from these models or from their output.
- Remove or change the attribution and license notice.

**Attribution.** When you share the models, credit them like this:

> 眠月 voice model by Mokuya Lab, licensed under CC BY-NC-ND 4.0 —
> https://github.com/mokuya-lab/voices

**Commercial use.** For a commercial license or any use the license above does not allow,
contact mokuyalab@gmail.com.

**Mokuya Lab's own apps** use these models as the copyright holder; the CC license sets the terms
for everyone else and does not limit the copyright holder.

### 中文摘要

本 repo 的聲音模型與相關檔案著作權屬於 Mokuya Lab（© 2026），以
[CC BY-NC-ND 4.0（姓名標示—非商業性—禁止改作 4.0 國際）](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.zh-hant)
授權，完整條款見 [LICENSE](LICENSE)，以條款原文為準。

- **可以**：個人、非商業用途的下載、使用和朗讀；在非商業用途下原封不動地轉發，並標示出處。
- **不可以商用**：包括販售或授權模型、用在付費或有廣告的產品或服務、拿產生的音檔去賺錢。
- **不可以發佈改作**：微調、重新訓練、蒸餾、合併、剪枝、量化或轉檔後的模型，以及用這些模型或它們產生的聲音練出的新聲音，都不能散布或公開。
- **標示方式**：「眠月 聲音模型由 Mokuya Lab 製作，以 CC BY-NC-ND 4.0 授權 — https://github.com/mokuya-lab/voices」
- **商業授權**：請來信 mokuyalab@gmail.com。
- Mokuya Lab 自己的 App 以著作權人身分使用這些模型，不受上述限制。

## Third-party notices

The models were built with the following projects. The vocoder was fine-tuned from Charactr's
`vocos-mel-24khz` weights and the acoustic model follows the Matcha-TTS architecture, so their MIT
notices are kept in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); they apply to those original
parts. No code or weights of Qwen3-TTS are included.

| Used for | Project | License |
|---|---|---|
| Acoustic model architecture and training code | [Matcha-TTS](https://github.com/shivammehta25/Matcha-TTS) | MIT |
| Vocoder architecture, code and starting weights | [Vocos](https://github.com/gemelo-ai/vocos), [charactr/vocos-mel-24khz](https://huggingface.co/charactr/vocos-mel-24khz) | MIT |
| Matcha training recipe and ONNX export | [icefall](https://github.com/k2-fsa/icefall) | Apache-2.0 |
| Teacher voice that generated the synthetic training speech | [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | Apache-2.0 |
| Part of the training sentences | [Mozilla Common Voice](https://commonvoice.mozilla.org/) (zh-TW sentences) | CC0-1.0 |

The rest of the training text was written for this project.

## Responsible use

Do not use these voices to impersonate a real person, to deceive people about who is speaking,
or for fraud, harassment or anything illegal. Make it clear that speech made with them is synthetic
where that matters.

## Disclaimer

The models are provided "as is", without warranties of any kind, as set out in Section 5 of the
license. Mokuya Lab is not liable for any use of the models or of the audio they produce.
Pronunciation may be wrong for some words, names and rare characters.
