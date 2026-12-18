# safi-speech-model

Speech model files for test builds of the Safi app. Nothing else lives here.

The files are in the [releases](../../releases): `encoder.onnx`, `decoder_joint.onnx`, `fb.bin`, `vocab.txt`.

## Credit and licence

These files are a conversion of NVIDIA's
[stt_ar_fastconformer_hybrid_large_pcd_v1.0](https://huggingface.co/nvidia/stt_ar_fastconformer_hybrid_large_pcd_v1.0)
(Arabic FastConformer, hybrid transducer / CTC), published by NVIDIA under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Changes made: the model's weights were exported unchanged from NeMo to ONNX, 32-bit
(`encoder.onnx` = the encoder, `decoder_joint.onnx` = the transducer head); `fb.bin` is its mel
filter bank and `vocab.txt` its piece list. No training or fine-tuning was done.

The converted files are shared under the same licence, CC BY 4.0.
