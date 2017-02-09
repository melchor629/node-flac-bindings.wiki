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

### Boolean set_ogg_serial_number(Buffer dec, Number value)
[FLAC__stream_encoder_set_ogg_serial_number()][11]

The problem here is that V8 Number precision is not as high as a `long` in 64Bit platforms. Maybe fails because of that.

### Boolean set_verify(Buffer dec, Boolean value)
[FLAC__stream_encoder_set_verify()][12]

### Boolean set_streamable_subset(Buffer dec, Boolean value)
[FLAC__stream_encoder_set_streamable_subset()][13]

### Boolean set_channels(Buffer dec, Number value)
[FLAC__stream_encoder_set_channels()][14]

### Boolean set_bits_per_sample(Buffer dec, Number value)
[FLAC__stream_encoder_set_bits_per_sample()][15]

### Boolean set_sample_rate(Buffer dec, Number value)
[FLAC__stream_encoder_set_sample_rate()][16]

### Boolean set_compression_level(Buffer dec, Number value)
[FLAC__stream_encoder_set_compression_level()][17]

In the FLAC documentation exposes what parameters involves changing the compression level.

### Boolean set_blocksize(Buffer dec, Number value)
[FLAC__stream_encoder_set_blocksize()][18]

### Boolean set_do_mid_side_stereo(Buffer dec, Boolean value)
[FLAC__stream_encoder_set_do_mid_side_stereo()][19]

### Boolean set_loose_mid_side_stereo(Buffer dec, Boolean value)
[FLAC__stream_encoder_set_loose_mid_side_stereo()][20]

### Boolean set_apodization(Buffer dec, String value)
[FLAC__stream_encoder_set_apodization()][21]

### Boolean set_max_lpc_order(Buffer dec, Number value)
[FLAC__stream_encoder_set_max_lpc_order()][22]

### Boolean set_qlp_coeff_precision(Buffer dec, Number value)
[FLAC__stream_encoder_set_qlp_coeff_precision()][23]

### Boolean set_do_qlp_coeff_prec_search(Buffer dec, Boolean value)
[FLAC__stream_encoder_set_do_qlp_coeff_prec_search()][24]

### Boolean set_do_escape_coding(Buffer dec, Boolean value)
[FLAC__stream_encoder_set_do_escape_coding()][25]

### Boolean set_do_exhaustive_model_search(Buffer dec, Boolean value)
[FLAC__stream_encoder_set_do_exhaustive_model_search()][26]

### Boolean set_min_residual_partition_order(Buffer dec, Number value)
[FLAC__stream_encoder_set_min_residual_partition_order()][27]

### Boolean set_max_residual_partition_order(Buffer dec, Number value)
[FLAC__stream_encoder_set_max_residual_partition_order()][28]

### Boolean set_rice_parameter_search_dist(Buffer dec, Number value)
[FLAC__stream_encoder_set_rice_parameter_search_dist()][29]

### Boolean set_total_samples_estimate(Buffer dec, Number value)
[FLAC__stream_encoder_set_total_samples_estimate()][30]

The problem here is that this functions expects a `uint64_t` (aka 64bit unsigned number without decimals) and the maximum precision of the V8 Number is less. So maybe gets truncated part of the number if is too high. Should not happen in general, but keep in mind that.

### Boolean set_metadata(Buffer dec, Array[Object] metadataObjects)
[FLAC__stream_encoder_set_metadata()][31]

The array must contain metadata objects created using the [metadata][53] API. Objects created by hand will make node crash. You must keep the objects alive until the encoder is deleted (aka not delete them untile you delete the encoder).

### Number get_state(Buffer dec)
[FLAC__stream_encoder_get_state()][32]

You can get a string representation of that using [flac.bindings.encoder.State\[\]](#get-number-state) or using [flac.bindings.encoder.get_resolved_state_string()](#string-get_resolved_state_string).

### Number get_verify_decoder_state(Buffer dec)
[FLAC__stream_encoder_get_verify_decoder_state()][33]

You can get a string representation of that using [flac.bindings.decoder.StateString](https://github.com/melchor629/node-flac-bindings/wiki/bindings.decoder#get-string-statestring).

### String get_resolved_state_string(Buffer dec)
[FLAC__stream_encoder_get_resolved_state_string()][34]

### Object get_verify_decoder_error_stats(Buffer dec)
[FLAC__stream_encoder_get_verify_decoder_error_stats()][35]

Returns an object with this structure:

```json
{
  "absoluteSample": ..., //could be truncated due to V8 Number precision
  "frameNumber": ...,
  "channel": ...,
  "sample": ...,
  "expected": ...,
  "got": ...
}
```

### Boolean get_verify(Buffer dec)
[FLAC__stream_encoder_get_verify()][36]

### Boolean get_streamable_subset(Buffer dec)
[FLAC__stream_encoder_get_streamable_subset()][37]

### Number get_channels(Buffer dec)
[FLAC__stream_encoder_get_channels()][38]

### Number get_bits_per_sample(Buffer dec)
[FLAC__stream_encoder_get_bits_per_sample()][39]

### Number get_sample_rate(Buffer dec)
[FLAC__stream_encoder_get_sample_rate()][51]

### Number get_blocksize(Buffer dec)
[FLAC__stream_encoder_get_blocksize()][40]

### Boolean get_do_mid_side_stereo(Buffer dec)
[FLAC__stream_encoder_get_do_mid_side_stereo()][41]

### Boolean get_loose_mid_side_stereo(Buffer dec)
[FLAC__stream_encoder_get_loose_mid_side_stereo()][42]

### Number get_max_lpc_order(Buffer dec)
[FLAC__stream_encoder_get_max_lpc_order()][43]

### Number get_qlp_coeff_precision(Buffer dec)
[FLAC__stream_encoder_get_qlp_coeff_precision()][44]

### Boolean get_do_qlp_coeff_prec_search(Buffer dec)
[FLAC__stream_encoder_get_do_qlp_coeff_prec_search()][52]

### Boolean get_do_escape_coding(Buffer dec)
[FLAC__stream_encoder_get_do_escape_coding()][45]

### Boolean get_do_exhaustive_model_search(Buffer dec)
[FLAC__stream_encoder_get_do_exhaustive_model_search()][46]

### Number get_min_residual_partition_order(Buffer dec)
[FLAC__stream_encoder_get_min_residual_partition_order()][47]

### Number get_max_residual_partition_order(Buffer dec)
[FLAC__stream_encoder_get_max_residual_partition_order()][48]

### Number get_rice_parameter_search_dist(Buffer dec)
[FLAC__stream_encoder_get_rice_parameter_search_dist()][49]

### Number get_total_samples_estimate(Buffer dec)
[FLAC__stream_encoder_get_total_samples_estimate()][50]

The returned number could be truncated due to V8 Number precision. But remembering that the setter also had this limitation, maybe it will return the number correctly. _(?)_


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
  [11]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gaf4f75f7689b6b3fff16b03028aa38326
  [12]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga795be6527a9eb1219331afef2f182a41
  [13]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga35a18815a58141b88db02317892d059b
  [14]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gab151c81577dc385196b10727ec24459d
  [15]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gabfa3c989377785cda7c496b69dcb98cb
  [16]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga07fc8c7806381a055a1eef26387e509f
  [17]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gae49cf32f5256cb47eecd33779493ac85
  [18]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga3f2d344e090d0f6df5dfe8825c28bd61
  [19]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga3bff001a1efc2e4eb520c954066330f4
  [20]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga7965d51b93f14cbd6ad5bb9d34f10536
  [21]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga6598f09ac782a1f2a5743ddf247c81c8
  [22]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gac256b4ef560fcf099c02eb52bb6c30e9
  [23]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gaa325049ebb02d6fbe820d2268850c6de
  [24]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga495890067203958e5d67a641f8757b1c
  [25]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gaed594c373d829f77808a935c54a25fa4
  [26]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga054313e7f6eaf5c6122d82c6a8b3b808
  [27]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga31867a9cf8bc7276942381e4a8145969
  [28]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gac2e2147be6e4edf68e02d011349fa08c
  [29]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga11f0c589113b17507c0a620b7872036c
  [30]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gab943094585d1c0a4bec497e73567cf85
  [31]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga9c1098e664d7997947493901ed869b64
  [32]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga0803321b37189dc5eea4fe1cea25c29a
  [33]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga820704b95a711e77d55363e8753f9f9f
  [34]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga0916f813358eb6f1e44148353acd4d42
  [35]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga48197fd6507314858222a8e6903292ba
  [36]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga9efc4964992e001bcec0a8eaedee8d60
  [37]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga201e64032ea4298b2379c93652b28245
  [38]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga535991ba463573d7ad2271ea943051e8
  [39]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga44afb2b8e2623b1dff02e4116c6c58cb
  [40]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga21da057fd9c30bc2475b9bd18b9a1504
  [41]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga32da1f89997ab94ce5d677fcd7e24d56
  [42]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga1455859cf3d233bd4dfff86af010f4fa
  [43]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gadce7c7d6af89c3bbac0bb0c76d6e257b
  [44]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga5b311992ac47554ae90c8f5a8ed745a7
  [45]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga0c944049800991422c1bfb3b1c0567a5
  [46]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga7bc8b32f58df5564db4b6114cb11042d
  [47]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga1f29fb94e5c54f1d46ad31c2af0dc5ac
  [48]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga55773d82163302c52936299068510e9d
  [49]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gafd70690deb118136ca4baed350d99cb8
  [50]: https://xiph.org/flac/api/group__flac__stream__encoder.html#gaa22d8935bd985b9cccf6592160ffc6f2
  [51]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga830bc5489b60fbe814a683a8c4ebc81d
  [52]: https://xiph.org/flac/api/group__flac__stream__encoder.html#ga65bee5a769d4c5fdc95b81c2fb95061c
  [53]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata