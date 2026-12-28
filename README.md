# RTZR API

Official API definitions for RTZR services.

## Streaming STT

- [Protocol Buffer definition](protos/rtzr-stt.proto)
- [Overview](https://developers.rtzr.ai/docs/stt-streaming/)
- [gRPC guide](https://developers.rtzr.ai/docs/stt-streaming/grpc/)
- [WebSocket guide](https://developers.rtzr.ai/docs/stt-streaming/websocket/)

### Select one input channel

Set `audio_channel_count` and `audio_channel_number` in the initial gRPC
`streaming_config` or the WebSocket query. For example, send four interleaved
LINEAR16 channels with `audio_channel_count=4` and `audio_channel_number=2`
to recognize only the second channel in transmission order. At 16 kHz per
channel, 100 ms is 12,800 bytes of signed little-endian 16-bit PCM.

Selection requires 1–8 channels and a number from 1 through the channel count.
It applies for the entire stream, including after `FINALIZE`. Omit both
fields to keep the existing mono behavior.
