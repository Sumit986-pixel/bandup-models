# BandUp models

On-device AI model files used by **BandUp: IELTS Speaking practice**. The app
downloads them once and runs them on the phone; nothing the user says is
uploaded.

Files are published as **release assets** (see *Releases → models-v1*), not
in the repository itself.

| File | Model | Purpose |
|---|---|---|
| `whisper_base_30s_i8.tflite`, `tokenizer.json` | OpenAI Whisper Base | Speech-to-text |
| `Gemma3-1B-IT_multi-prefill-seq_q4_ekv4096.litertlm` | Google Gemma 3 1B IT | Feedback |
| `inflect_*.tflite`, `config.json`, `g2p_*`, `dp_g2p_matcha_fp16.tflite` | Inflect-Nano v2 + Matcha-TTS | Examiner voice |

All files are unmodified copies of the pinned Hugging Face versions listed in
`NOTICE.txt` (attached to the release). Releases are never changed after
publishing: new model versions get a new release (`models-v2`, …).

## Licences

- **Gemma** is provided under and subject to the Gemma Terms of Use found at
  [ai.google.dev/gemma/terms](https://ai.google.dev/gemma/terms). Use of Gemma
  is subject to the
  [Gemma Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy).
- **Whisper**: [MIT License](https://github.com/openai/whisper/blob/main/LICENSE) (OpenAI).
- **Inflect-Nano v2** and **Matcha-TTS**: see the licences on their model pages
  ([inflect-nano-v2-litert](https://huggingface.co/sasha-denisov/inflect-nano-v2-litert),
  [Matcha-TTS](https://huggingface.co/litert-community/Matcha-TTS)).

BandUp is an independent app and is not affiliated with or endorsed by Google,
OpenAI or IELTS.
