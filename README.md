# Arquivos da skill Análise de Caso

Cópias idênticas dos dois arquivos que a skill [Análise de Caso](https://github.com/etheryscompany-sys/analise-de-caso) baixa na primeira vez. Não é preciso baixar nada daqui à mão: a skill faz isso sozinha.

| Ramos | O que é | Origem | Licença |
|---|---|---|---|
| `modelo-00`, `modelo-01`… (pedaços do `model.bin`) e `textos` | faster-whisper small, o que entende a fala (Whisper, da OpenAI, convertido pela Systran) | https://huggingface.co/Systran/faster-whisper-small, versão `536b0662742c02347bc0e980a01041f333bce120` | MIT (`LICENSE-MIT.txt`) |
| `recorte` | MediaPipe Selfie Multiclass Segmentation, do Google | https://storage.googleapis.com/mediapipe-models/image_segmenter/selfie_multiclass_256x256/float32/1/selfie_multiclass_256x256.tflite | Apache 2.0 (`LICENSE-APACHE.txt`) |

Impressões digitais (sha256): `model.bin` inteiro `3e305921506d8872816023e4c273e75d2419fb89b24da97b4fe7bce14170d671`; `selfie_multiclass_256x256.tflite` `c6748b1253a99067ef71f7e26ca71096cd449baefa8f101900ea23016507e0e0`.
