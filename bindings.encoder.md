Contains all the functions and objects for [FLAC/stream_encoder][1] interface. Don't think this documentation is a full replacement of the FLAC's one. Only tells all available functions, and the relation to the FLAC API, with a short description.

# Functions
### Buffer? new()
[FLAC__stream_encoder_new()][2]

Creates an instance of a FLAC encoder. If return `null`, then an error has occurred, probably with memory.

### delete(Buffer dec)
[FLAC__stream_decoder_delete()][3]

Deletes an instance of a FLAC decoder freeing all the native resources.

### Number init_stream(Buffer dec,  Callback? writeCbk, Callback? seekCbk, Callback? tellCbk, Callback? metadataCbk)
[FLAC__stream_encoder_init_stream()][4]

Initializes the decoder with the callbacks passed and returns a value from [bindings.encoder.InitStatus](#get-number-initstatus). The parameter `client_data` is not needed.

### Number init\_ogg\_stream(Buffer dec,  Callback? readCbk, Callback? writeCbk, Callback? seekCbk, Callback? tellCbk, Callback? metadataCbk)
[FLAC__stream_encoder_init_ogg_stream()][5]

Initializes the decoder for an ogg stream with the callbacks passed and returns a value from [bindings.encoder.InitStatus](#get-number-initstatus). The parameter `client_data` is not needed.

### Number init_file(Buffer dec,  String file, Callback? progressCbk)
[FLAC__stream_encoder_init_file()][6]

Initializes the decoder for decoding a file. Returns a value from [bindings.encoder.InitStatus](#get-number-initstatus). The parameter `client_data` is not needed.

### Number init\_ogg\_file(Buffer dec, String file, Callback? progressCbk)
[FLAC__stream_encoder_init_ogg_file()][7]

Initializes the decoder for decoding an ogg file. Returns a value from [bindings.encoder.InitStatus](#get-number-initstatus). The parameter `client_data` is not needed.

### Boolean finish(Buffer dec)
[FLAC__stream_encoder_finish()][8]

Finish the encoding process, flushing the encoder buffer, releasing some resources and setting the encoder to initial state.

### Boolean process(Buffer dec, [Buffer] pcmDataArray, Number samples)
[FLAC__stream_encoder_process()][9]

Passes some PCM data to the encoder. `pcmDataArray` length must be the same of the number of channels of the stream. The `Buffer`s inside must store 32bit integers, but must be clamped to the precision of the stream (bits per sample). 

### Boolean process_interleaved(Buffer dec, Buffer pcmData, Number samples)
[FLAC__stream_encoder_process_interleaved()][10]

Passes some PCM interleaved data to the encoder. `pcmData` must store 32bit integers, but must be clamped to the precision of the stream (bits per sample).

## Enums
### get Number State[]
[FLAC__StreamEncoderState](https://xiph.org/flac/api/group__flac__stream__encoder.html#gac5e9db4fc32ca2fa74abd9c8a87c02a5)

Represents the above `enum` as a associative array. For example `bindings.encoder.State.ABORTED` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number InitStatus[]
[FLAC__StreamEncoderInitStatus](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga3bb869620af2b188d77982a5c30b047d)

Represents the above `enum` as a associative array. For example `bindings.decoder.InitStatus.OK` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number ReadStatus[]
[FLAC__StreamEncoderReadStatus](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga2e81f007fb0a7414c0bbb453f37ea37f)

Represents the above `enum` as a associative array. For example `bindings.encoder.ReadStatus.CONTINUE` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number SeekStatus[]
[FLAC__StreamEncoderSeekStatus](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga6d5be3489f45fcf0c252022c65d87aca)

Represents the above `enum` as a associative array. For example `bindings.encoder.SeekStatus.OK` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number TellStatus[]
[FLAC__StreamEncoderTellStatus](https://xiph.org/flac/api/group__flac__stream__encoder.html#gab628f63181250eb977a28bf12b7dd9ff)

Represents the above `enum` as a associative array. For example `bindings.encoder.TellStatus.OK` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number WriteStatus[]
[FLAC__StreamEncoderWriteStatus](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga3737471fd49730bb8cf9b182bdeda05e)

Represents the above `enum` as a associative array. For example `bindings.encoder.WriteStatus.CONTINUE` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

## Constants
### get String StateString[]
[FLAC__StreamEncoderStateString](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga1410b7a076b0c8401682f9f812b66df5)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.encoder.State](#get-number-state).

### get String InitStatusString[]
[FLAC__StreamEncoderInitStatusString](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga0ec1fa7b3f55b4f07a2727846c285776)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.encoder.InitStatus](#get-number-initstatus).

### get String ReadStatusString[]
[FLAC__StreamEncoderReadStatusString](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga1654422c81846b9b399ac5fb98df61dd)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.encoder.ReadStatus](#get-number-readstatus).

### get String SeekStatusString[]
[FLAC__StreamEncoderSeekStatusString](https://xiph.org/flac/api/group__flac__stream__encoder.html#gabb137b2d787756bf97398f0b60e54c20)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.encoder.SeekStatus](#get-number-seekstatus).

### get String TellStatusString[]
[FLAC__StreamEncoderTellStatusString](https://xiph.org/flac/api/group__flac__stream__encoder.html#gaf8ab921ae968be2be255be1f136e1eec)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.encoder.TellStatus](#get-number-tellstatus).

### get String WriteStatusString[]
[FLAC__StreamEncoderWriteStatusString](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga9f64480accd01525cbfa25c11e6bb74e)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.encoder.WriteStatus](#get-number-writestatus).

## Callbacks
### Read callback
`Object read_callback(Buffer buffer)`

Called when the encoder needs some data. Fill the data into the buffer and return an object with `bytes` set to the bytes read and a valid return value from [bindings.encoder.ReadStatus](#get-number-readstatus) in `returnValue` field. `{bytes: ..., returnValue: ...}`

### Seek callback
`Number seek_callback(Number offset)`

Called when the encoder requests seeking on the stream. The value of `offset` could be truncated due to *Number* precision. Return a valid value from [bindings.encoder.SeekStatus](#get-number-seekstatus).

### Tell callback
`Object tell_callback()`

Called when the encoder wants to know the offset in bytes from the beginning of the stream. Return an object with `offset` value as the offset in bytes and `returnValue` as the valid return value from [bindings.encoder.TellStatus](#get-number-tellstatus). `{offset: ..., returnValue: ...}`

### Write callback
`Number read_callback(Buffer data, Number bytes, Number samples, Number nFrame)`

Called when the encoder encoded som audio. Return a valid value from [bindings.encoder.WriteStatus](#get-number-writestatus).

### Metadata callback
`read_callback(Object metadata)`

Called when the encoder ended encoding, and passes you the `STREAMINFO` metadata block to tell you to write it in the stream (if is possible). `metadata` is a JavaScript representation of a [FLAC__StreamMetadata](https://xiph.org/flac/api/structFLAC____StreamMetadata.html) struct.

### Progress callback
`progress_callback(Number bytesWritten, Number samplesWritten, Number framesWritten, Number totalFramesEstimated)`

Called by the encoder when encoded a chunk of audio, to tell you some statistics.

  [1]: https://xiph.org/flac/api/group__flac__stream__encoder.html
  [2]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gab09f7620a0ba9c30020c189ce112a52f
  [3]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga7212e6846f543618b6289666de216b29
  [4]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga7d801879812b48fcbc40f409800c453c
  [5]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga9d1981bcd30b8db4d73b5466be5570f5
  [6]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga9d1981bcd30b8db4d73b5466be5570f5
  [7]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga9d5117c2ac0eeb572784116bf2eb541b
  [8]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga4891de2f56045941ae222b61b0fd83a4
  [9]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga3522f9de5af29807df1b9780a418b7f3
  [10]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga4c56bc287efb1a0f69b117a84401baad