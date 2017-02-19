The [StreamEncoder][1] is just a [stream.Transform][2] object that transforms interleaved PCM data into FLAC data. If you didn't already read about [stream.Transform][2], you must do it now before continue reading this guide.

First, you must create the encoder with the options you want. An example of that:

```javascript
let enc = new flac.StreamEncoder({
    channels: 2,
    bitsPerSample: 24,
    samplerate: 48000,
    totalSamplesEstimate: 1234567890, //Realise that is just an example :)
});
```

[**What is _interleaved PCM audio_?**][4]

You can call `write()` method (from [stream.Writable][3]) to write PCM data:

```javascript
enc.write(pcmData);
```

Or you can pipe a [stream.Readable][5] object to the encoder:

```javascript
aReadablePcmStream.pipe(enc);
```

To read the FLAC data, you can use the the method `read()` from [stream.Readable][5]:

```javascript
let buffer = enc.read();
```

Also you can use the `data` event (from [stream.Readable][5]) to read the data:

```javascript
enc.on('data', (buffer) => {
    ...
});
```

Or, you can pipe the output of the encoder to a [stream.Writable][3] object:

```javascript
enc.pipe(aWritableObject);
```

**Remember** to close the [StreamEncoder][1] to flush all data an delete the encoder. If you piped the input, the close is usually done automatically.

  [1]: https://github.com/melchor629/node-flac-bindings/wiki/streamencoder
  [2]: https://nodejs.org/api/stream.html#stream_duplex_and_transform_streams
  [3]: https://nodejs.org/api/stream.html#stream_class_stream_writable
  [4]: https://github.com/melchor629/node-flac-bindings/wiki/Interleaved-PCM-Audio
  [5]: https://nodejs.org/api/stream.html#stream_class_stream_readable