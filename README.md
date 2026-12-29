# nebula-genre-encoder

An ONNX, int8-quantized copy of the Audio Spectrogram Transformer (AST) encoder. It turns about 10 s of audio, as a spectrogram, into a 768-number embedding.

**This is not an original model.** The weights are from [MIT/ast-finetuned-audioset-10-10-0.4593](https://huggingface.co/MIT/ast-finetuned-audioset-10-10-0.4593) (revision `f826b80`), by Yuan Gong and co-authors: [paper](https://arxiv.org/abs/2104.01778), [original code](https://github.com/YuanGongND/ast). This project is not affiliated with or endorsed by them.

## What was changed

- The AudioSet classification layer was left out; the output is the pooled embedding.
- Exported to ONNX (opset 17), then the MatMul and Gemm weights were quantized to int8 per channel with onnxruntime.

## Download

`ast_int8.onnx` is on the [releases page](https://github.com/TML-HPE/nebula-genre-encoder/releases), with its licence.

- Size: 90,719,116 bytes
- SHA-256: `9314f59c03e4766a19d224af7ee6c96ec9cc62aa838ebe172b41aac468b44ace`
- Input `x`: float32, (n, 1024, 128), the log-mel features of the original AST feature extractor
- Output `e`: float32, (n, 768)

## Licence

BSD 3-Clause, Copyright (c) 2021, Yuan Gong. See [LICENSE](LICENSE).
