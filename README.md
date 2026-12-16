# Pocket TTS English checkpoints

15 original English model weights from Kyutai. Download individual files from the [checkpoints directory](checkpoints/) or clone the whole repository with Git LFS:

```bash
git clone https://github.com/kiennkt05/pocket-tts-english-checkpoints.git
cd pocket-tts-english-checkpoints
git lfs pull
sha256sum -c SHA256SUMS
``` These files match the pinned revisions used by the [English benchmark](https://github.com/kiennkt05/pocket-tts/tree/main/benchmarks/english18).

Kyutai publishes these weights under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: Kyutai, *Pocket TTS*. The weights are unmodified; only the asset filenames identify their checkpoints. See the [Kyutai model card](https://huggingface.co/kyutai/pocket-tts) for the authors, license and usage terms.

To run a checkpoint, use its matching YAML config from [`pocket_tts/config`](https://github.com/kiennkt05/pocket-tts/tree/main/pocket_tts/config) and tokenizer referenced there.

| Checkpoint | Size | SHA-256 | Original weight |
| --- | ---: | --- | --- |
| `english_18m_2026-10.safetensors` | 111,728,528 bytes | `0232b521bda3a94068855bc0d8d8b5c93f9058fbdfb2778678f08dda1009ce76` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/db04f0e653473e5c7333c69686ac92b7460b0c1d/languages/english_18m_2026-10/model.safetensors) |
| `english_18m_refl_2026-10.safetensors` | 111,728,528 bytes | `c99f4a179cffa070cdeb3ffc1ae950ebf16038c762c84dd79997868ac0a806c8` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/db04f0e653473e5c7333c69686ac92b7460b0c1d/languages/english_18m_refl_2026-10/model.safetensors) |
| `english_2026-01.safetensors` | 235,738,732 bytes | `a4246e239af0f35a1c495b6d180961a6f10b379dc24dd537f64c695c08e4e216` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/39592ff23c9ef80098bb74895d104c26275fe2c9/languages/english_2026-01/model.safetensors) |
| `english_2026-04.safetensors` | 219,029,196 bytes | `473f47d99560bd50eb8b4509d3cacfe7f316ab20bdca86505403a2e6a936a6e9` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/19f95fe2df36e79fbd9f10008595cc4c977a0fcc/languages/english_2026-04/model.safetensors) |
| `english_2026-04_24l.safetensors` | 1,304,206,614 bytes | `8fecefe7206ccfb02fe61a1bd1496d3238f534056f19e5dc0421049cbfbfa4df` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/492522650173a0653b7575cdc25ae09810e5d741/languages/english_2026-04_24l/model.safetensors) |
| `english_2026-09.safetensors` | 219,029,196 bytes | `fb0dc01b0d4d2e1c905b7a3e0676e3d9c96d5ae460e24e3ab94981805babf997` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/983151f13aaeab1b13c1e5e3c2c383d49a9edf3f/languages/english_2026-09/model.safetensors) |
| `english_2026-09_2.safetensors` | 219,029,196 bytes | `7767ce79b1b8db523d867e70855a00627aacfe44aaa5c1fd7ebe135fba71fff9` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/7f364c05d1be3faf2b234cdbe4cbb68a026d4218/languages/english_2026-09_2/model.safetensors) |
| `english_2026-09_24l.safetensors` | 1,304,206,614 bytes | `778b53dbb241068107362d9fc73e53751f5f1176ac4b690a7f96b4ad7d8b9f9a` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/983151f13aaeab1b13c1e5e3c2c383d49a9edf3f/languages/english_2026-09_24l/model.safetensors) |
| `english_2026-10.safetensors` | 219,029,196 bytes | `bc96b82436c5ec00d3118ef3b01bc3358423e1766ecae3dca0aeea84789e7d74` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/db04f0e653473e5c7333c69686ac92b7460b0c1d/languages/english_2026-10/model.safetensors) |
| `english_2026-10_wer_rl.safetensors` | 219,029,196 bytes | `6ab9e0744a4f466f8600269cd5c079efc59f4f4d7eaf937af92515c687c64c50` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/64d365c78d353ddeadadf12dd2a2baaeeb7ae602/languages/english_2026-10_wer_rl/model.safetensors) |
| `english_2m_2026-10.safetensors` | 46,713,080 bytes | `8a184aeced40cc5ccc897381e0b3d70337d6f45dc3ee413870a302f6aec71959` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/db04f0e653473e5c7333c69686ac92b7460b0c1d/languages/english_2m_2026-10/model.safetensors) |
| `english_2m_refl_2026-10.safetensors` | 46,713,080 bytes | `07d89d52393a1540c3b05d8f9c310a722ceeb7b192ea0cb30db5b5785b749186` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/db04f0e653473e5c7333c69686ac92b7460b0c1d/languages/english_2m_refl_2026-10/model.safetensors) |
| `english_7m_2026-10.safetensors` | 66,482,920 bytes | `1200a5d97d82b95804e76e3042ce88787773486a0d95e00737650667c2bee844` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/db04f0e653473e5c7333c69686ac92b7460b0c1d/languages/english_7m_2026-10/model.safetensors) |
| `english_7m_refl_2026-10.safetensors` | 66,482,920 bytes | `5c55bae685e505553f02f7c856fda55f0ba3a09f149338d87c0f8d21192b40bc` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/db04f0e653473e5c7333c69686ac92b7460b0c1d/languages/english_7m_refl_2026-10/model.safetensors) |
| `english_drifting_26-09.safetensors` | 217,448,348 bytes | `fcbf6fd2ead417875d7700671f1b593b7e5c26962515635c3bdcc108c5261f2e` | [Kyutai](https://huggingface.co/kyutai/pocket-tts/blob/75cfe24e3142233bb81887fed3482e9652bb4a6e/languages/english_drifting_26-09/model.safetensors) |

The model card prohibits unauthorized voice impersonation or cloning, deception and other harmful or unlawful uses. [Kyutai Pocket TTS](https://huggingface.co/kyutai/pocket-tts).

## Phonon checkpoints

These are the original Gradium Phonon release files used by the [English benchmark](https://github.com/kiennkt05/pocket-tts/tree/main/benchmarks/english18). Each folder contains the original model files. The 4.5M model has nine built-in voices. Model files are unchanged. Use `lang=en` for the English benchmark.

| Model | Weights and tokenizer license | Original release | Pinned revision |
| --- | --- | --- | --- |
| [phonon-4.5m-en-9voices](phonon/phonon-4.5m-en-9voices/) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [Gradium](https://huggingface.co/gradium/phonon-4.5m-en-9voices/tree/36894c6cb669fb9ee6cd6c733a019f0263dd7962) | `36894c6cb669fb9ee6cd6c733a019f0263dd7962` |
| [phonon-6.8m-en](phonon/phonon-6.8m-en/) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [Gradium](https://huggingface.co/gradium/phonon-6.8m-en/tree/eaeeb489e98d5e6f22cff7cfd5c6d47ca3589b7f) | `eaeeb489e98d5e6f22cff7cfd5c6d47ca3589b7f` |
| [phonon-13.3m-en](phonon/phonon-13.3m-en/) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [Gradium](https://huggingface.co/gradium/phonon-13.3m-en/tree/69ad221909af44d07c33103d381fa853b632d3d7) | `69ad221909af44d07c33103d381fa853b632d3d7` |
| [phonon-31m-en](phonon/phonon-31m-en/) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | [Gradium](https://huggingface.co/gradium/phonon-31m-en/tree/0a1604157a6c659480e779361a61f809451d0d49) | `0a1604157a6c659480e779361a61f809451d0d49` |
| [phonon-40m-en](phonon/phonon-40m-en/) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [Gradium](https://huggingface.co/gradium/phonon-40m-en/tree/7f272ab628805f627d4551034d9b7be3555723e9) | `7f272ab628805f627d4551034d9b7be3555723e9` |
| [phonon-40m-multilingual](phonon/phonon-40m-multilingual/) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [Gradium](https://huggingface.co/gradium/phonon-40m-multilingual/tree/6cd789ef4d045ecaaf164e8c49483f90f7346c48) | `6cd789ef4d045ecaaf164e8c49483f90f7346c48` |

The CC BY-NC 4.0 models are for noncommercial use. Gradium also asks users to avoid impersonation or deception. Follow the original model cards for terms and usage details.
