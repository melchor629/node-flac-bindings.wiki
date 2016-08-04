Contains all the functions and objects for [FLAC/stream_decoder](https://xiph.org/flac/api/group__flac__stream__decoder.html) interface. Don't think this documentation is a full replacement of the FLAC's one. Only tells all available functions, and the relation to the FLAC API, with a short description.

## Functions
### Buffer? new()
[FLAC__stream_decoder_new()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga529c3c1e46417570767fb8e4c76f5477)

Creates an instance of a FLAC decoder. If return `null`, then an error has occurred, probably with memory.

### delete(Buffer dec)
[FLAC__stream_decoder_delete()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gad9cf299956da091111d13e83517d8c44)

Deletes an instance of a FLAC decoder freeing all the native resources.

### Boolean set_ogg_serial_number(Buffer dec, Number serialNumber)
[FLAC__stream_decoder_set_ogg_serial_number()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga7fd232e7a2b5070bd26450487edbc2a1)

Sets the serial number of an ogg stream. Only useful if the stream will be an ogg one.

### Boolean set_md5_checking(Buffer dec, Boolean md5Checking)
[FLAC__stream_decoder_set_md5_checking()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga8f402243eed54f400ddd2f296ff54497)

Set the MD5 signature check flag.

### Boolean set_metadata_respond(Buffer dec, Number metadataType)
[FLAC__stream_decoder_set_metadata_respond()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gad4e685f3d055f70fbaed9ffa4f70f74b)

Tells the decoder to pass all metadata blocks of this type to the *metadata callback*. See [bindings.format.MetadataType](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-number-metadatatype) for values accepted in `metadataType` argument.

### Boolean set_metadata_respond_application(Buffer dec, [Number] id)
[FLAC__stream_decoder_set_metadata_respond_application()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gaee1196ff5fa97df9810f708dc2bc8326)

Tells the decoder to pass all APPLICATION metadata blocks that matches the `id` to the *metadata callback*. `id` has to be an array of characters, that is, `['f'.charCodeAt(0), 'l'.charCodeAt(0), 'a'.charCodeAt(0), 'c'.charCodeAt(0)]` as an example.

### Boolean set_metadata_respond_all(Buffer dec)
[FLAC__stream_decoder_set_metadata_respond_all()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga1ce03d8f305a818ff9a573473af99dc4)

Tells the decoder to pass all metadata blocks to the *metadatata callback*.

### Boolean set_metadata_ignore(Buffer dec, Number metadataType)
[FLAC__stream_decoder_set_metadata_ignore()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gad75f067720da89c4e9d96dedc45f73e6)

Tells the decoder to ignore all metadata blocks that matches `metadataType` type. See [bindings.type.MetadataType](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-number-metadatatype) for all valid values.

### Boolean set_metadata_ignore_application(Buffer dec, [Number] id)
[FLAC__stream_decoder_set_metadata_ignore_application()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gaab41e8bc505b24df4912de53de06b085)

Tells the decoder to ignore all APPLICATION metadata blocks that matches the given id. The format of `id` is the same as in `set_metadata_respond_application`.

### Boolean set_metadata_ignore_all(Buffer dec)
[FLAC__stream_decoder_set_metadata_ignore_all()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gaa1307f07fae5d7a4a0c18beeae7ec5e6)

Tells the decoder to ignore all metadata blocks.

### Number get_state(Buffer dec)
[FLAC__stream_decoder_get_state()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gaf99dac2d9255f7db4df8a6d9974a9a9a)

Gets the current decoder status. See [bindings.decoder.State](#get-number-state) and [bindings.decoder.StateString](#get-string-statestring).

### String get_resolved_state_string(Buffer dec)
[FLAC__stream_decoder_get_resolved_state_string()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gad28257412951ca266751a19e2cf54be2)

Gets a string representation of the decoder status.

### Boolean get_md5_checking(Buffer dec)
[FLAC__stream_decoder_get_md5_checking()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gae27a6b30b55beda03559c12a5df21537)

Gets if md5 checking is enabled or not.

### Number get_total_sample(Buffer dec)
[FLAC__stream_decoder_get_total_samples()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga930d9b591fcfaea74359c722cdfb980c)

Gets the total number of samples. Will return 0 if is undefined. Will return a valid value only after the decoder read the STREAMINFO block.

This value can be truncated due to *Number* precision. This function returns a value of 64 bits but *Number* has only 48 bits.

### Number get_channels(Buffer dec)
[FLAC__stream_decoder_get_channels()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gadefff696d65e72afeb2f058e45066be1)

Gets the number of channels from the last decoded frame. Will return a valid value only after the decoder had decoded at least one frame.

### Number get_channel_assignment(Buffer dec)
[FLAC__stream_decoder_get_channel_assignment()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gae62fdf93c1fedd5fea9258ecdc78bb53)

Gets the channel assignment from the last decoded frame. Will return a valid value only after the decoder had decoded at least one frame. Return values are from [bindings.format.ChannelAssignment](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-number-channelassignment).

### Number get_bits_per_sample(Buffer dec)
[FLAC__stream_decoder_get_bits_per_sample()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga51dc941b24bfe01f8311c9aba86e77f8)

Gets the bits per sample from the last decoded frame. Will return a valid value only after the decoder had decoded at least one frame.

### Number get_sample_rate(Buffer dec)
[FLAC__stream_decoder_get_sample_rate()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga1b0170d020b47c1b841ce8437b564429)

Gets the sample rate from the last decoded frame in Hz. Will return a valid value only after the decoder had decoded at least one frame.

### Number get_blocksize(Buffer dec)
[FLAC__stream_decoder_get_blocksize()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga568a710a87dbd051b0edba6b53ae52ee)

Gets the current block size of the stream. Will return a valid value only after the decoder had decoded at least one frame.

### Number get_decode_position(Buffer dec)
[FLAC__stream_decoder_get_decode_position()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gaffd9b0d0832ed01e6d75930b5391def5)

Returns the current byte offset from the start of the stream.

This value can be truncated due to *Number* bits precision. This function returns a 64 bit integer, but *Number* only stores 48 bits or less.

### Number init_stream(Buffer dec, Function readCbk, Function? seekCbk, Function? tellCbk, Function? lengthCbk, Function? eofCbk, Function writeCbk, Function? metadataCbk, Function errorCbk)
[FLAC__stream_decoder_init_stream()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga150d381abc5249168e439bc076544b29)

Initializes the decoder and prepares to start decoding. Returned values are of type [bindings.decoder.InitStatus](#get-number-initstatus). `client_data` is not needed.

### Number init_ogg_stream(Buffer dec, Function readCbk, Function? seekCbk, Function? tellCbk, Function? lengthCbk, Function? eofCbk, Function writeCbk, Function? metadataCbk, Function errorCbk)
[FLAC__stream_decoder_init_ogg_stream()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga1b043adeb805c779c1e97cb68959d1ab)

Initializes the decoder and prepares to start decoding an OGG stream. Returned values are of type [bindings.decoder.InitStatus](#get-number-initstatus). `client_data` is not needed.

### [FLAC__stream_decoder_init_FILE()]()
### [FLAC__stream_decoder_init_ogg_FILE()]()
Both are functions that are imposible to implement on node.js because require a `FILE*` form the C API.

### Number init_file(Buffer dec, String filename, Function writeCbk, Function? metadataCbk, Function error Cbk)
[FLAC__stream_decoder_init_file()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga4021ead5cff29fd589c915756f902f1a)

Initializes the decoder and prepares to start decoding the file. Returned values are of type [bindings.decoder.InitStatus](#get-number-initstatus). `client_data` is not needed.

### Number init_ogg_file(Buffer dec, String filename, Function writeCbk, Function? metadataCbk, Function error Cbk)
[FLAC__stream_decoder_init_ogg_file()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga548f15d7724f3bff7f2608abe8b12f6c)

Initializes the decoder and prepares to start decoding the OGG file. Returned values are of type [bindings.decoder.InitStatus](#get-number-initstatus). `client_data` is not needed.

### Boolean finish(Buffer dec)
[FLAC__stream_decoder_finish()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga96c47c96920f363cd0972b54067818a9)

Finish the decoder process, flushing the decoding buffer, releasing some resources and setting the decoder to initial state.

### Boolean flush(Buffer dec)
[FLAC__stream_decoder_flush()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga95570a455e582b2ab46ab9bb529f26ac)

Flushes decoder's buffers. This will deactivate md5 checking if was enabled.

### Boolean reset(Buffer dec)
[FLAC__stream_decoder_reset()](https://xiph.org/flac/api/group__flac__stream__decoder.html#gaa4183c2d925d5a5edddde9d1ca145725)

Resets the decoding process to the beginning.

### Boolean process_single(Buffer dec)
[FLAC__stream_decoder_process_single()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga9d6df4a39892c05955122cf7f987f856)

Process one metadata block or audio frame.

### Boolean process_until_end_of_metadata(Buffer dec)
[FLAC__stream_decoder_process_until_end_of_metadata()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga027ffb5b75dc39b3d26f55c5e6b42682)

Process all metadata blocks, and stops when there's no more metadata blocks.

### Boolean process_until_end_of_stream(Buffer dec)
[FLAC__stream_decoder_process_until_end_of_stream()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga89a0723812fa6ef7cdb173715f1bc81f)

Process all the metadata blocks and audio frames from the current position until the end of stream.

### Boolean skip_single_frame(Buffer dec)
[FLAC__stream_decoder_skip_single_frame()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga85b666aba976f29e8dd9d7956fce4301)

Skip one audio frame.

### Boolean seek_absolute(Buffer dec)
[FLAC__stream_decoder_seek_absolute()](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga6a2eb6072b9fafefc3f80f1959805ccb)

Seek to the absolute sample given and continues decoding from there.

## Enums
### get Number State[]
[FLAC__StreamDecoderState](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga3adb6891c5871a87cd5bbae6c770ba2d)

Represents the above `enum` as a associative array. For example `bindings.decoder.State.ABORTED` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number InitStatus[]
[FLAC__StreamDecoderInitStatus](https://xiph.org/flac/api/group__flac__stream__decoder.html#gaaed54a24ac6310d29c5cafba79759c44)

Represents the above `enum` as a associative array. For example `bindings.decoder.InitStatus.OK` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number ReadStatus[]
[FLAC__StreamDecoderReadStatus](https://xiph.org/flac/api/group__flac__stream__decoder.html#gad793ead451206c64a91dc0b851027b93)

Represents the above `enum` as a associative array. For example `bindings.decoder.ReadStatus.CONTINUE` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number SeekStatus[]
[FLAC__StreamDecoderSeekStatus](https://xiph.org/flac/api/group__flac__stream__decoder.html#gac8d269e3c7af1a5889d3bd38409ed67d)

Represents the above `enum` as a associative array. For example `bindings.decoder.SeekStatus.OK` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number TellStatus[]
[FLAC__StreamDecoderTellStatus](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga83708207969383bd7b5c1e9148528845)

Represents the above `enum` as a associative array. For example `bindings.decoder.TellStatus.OK` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number LengthStatus[]
[FLAC__StreamDecoderLengthStatus](https://xiph.org/flac/api/group__flac__stream__decoder.html#gad5860157c2bb34501b8b9370472d727a)

Represents the above `enum` as a associative array. For example `bindings.decoder.LengthStatus.OK` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number WriteStatus[]
[FLAC__StreamDecoderWriteStatus](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga73f67eb9e0ab57945afe038751bc62c8)

Represents the above `enum` as a associative array. For example `bindings.decoder.WriteStatus.CONTINUE` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

### get Number ErrorStatus[]
[FLAC__StreamDecoderErrorStatus](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga130e70bd9a73d3c2416247a3e5132ecf)

Represents the above `enum` as a associative array. For example `bindings.decoder.ErrorStatus.LOST_SYNC` will return a *Number* that represents this enum value. An invalid enum value will return `undefined`.

## Constants
### get String StateString[]
[FLAC__StreamDecoderStateString](https://xiph.org/flac/api/group__flac__stream__decoder.html#gac192360ac435614394bf43235cb7981e)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.State](#get-number-state).

### get String InitStatusString[]
[FLAC__StreamDecoderInitStatusString](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga0effa1d3031c3206a1719faf984a4f21)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.InitStatus](#get-number-initstatus).

### get String ReadStatusString[]
[FLAC__StreamDecoderReadStatusString](https://xiph.org/flac/api/group__flac__stream__decoder.html#gab1ee941839b05045ae1d73ee0fdcb8c9)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.ReadStatus](#get-number-readstatus).

### get String SeekStatusString[]
[FLAC__StreamDecoderSeekStatusString](https://xiph.org/flac/api/group__flac__stream__decoder.html#gac49aff0593584b7ed5fd0b2508f824fc)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.SeekStatus](#get-number-seekstatus).

### get String TellStatusString[]
[FLAC__StreamDecoderTellStatusString](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga3c1b7d5a174d6c2e6bcf1b9a87b5a5cb)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.TellStatus](#get-number-tellstatus).

### get String LengthStatusString[]
[FLAC__StreamDecoderLengthStatusString](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga792933fa9e8b65bfcac62d82e52415f5)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.LengthStatus](#get-number-lengthstatus).

### get String WriteStatusString[]
[FLAC__StreamDecoderWriteStatusString](https://xiph.org/flac/api/group__flac__stream__decoder.html#ga9df7f0fd8cf9888f97a52b5f3f33cdb0)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.WriteStatus](#get-number-writestatus).

### get String ErrorStatusString[]
[FLAC__StreamDecoderErrorStatusString](https://xiph.org/flac/api/group__flac__stream__decoder.html#gac428c69b084529322df05ee793440b88)

Represents the above `const char*` array as a JavaScript array. Returns a String representation for enum [bindings.decoder.ErrorStatus](#get-number-errorstatus).

## Callbacks
### Read callback
`Object read_callback(Buffer buffer)`

Called when the decoder needs some data. Fill the data into the buffer and return an object with `bytes` set to the bytes read and a valid return value from [bindings.decoder.ReadStatus](#get-number-readstatus) in `returnValue` field. `{bytes: ..., returnValue: ...}`

### Seek callback
`Number seek_callback(Number offset)`

Called when the decoder requests seeking on the stream. The value of `offset` could be truncated due to *Number* precision. Return a valid value from [bindings.decoder.SeekStatus](#get-number-seekstatus).

### Tell callback
`Object tell_callback()`

Called when the decoder wants to know the offset in bytes from the beginning of the stream. Return an object with `offset` value as the offset in bytes and `returnValue` as the valid return value from [bindings.decoder.TellStatus](#get-number-tellstatus). `{offset: ..., returnValue: ...}`

### Length callback
`Object length_callback()`

Called when the decoder wants to know the length of the stream. Return an object with `length` set to the length value and `returnValue` as a valid return value from [bindings.decoder.LengthStatus](#get-number-lengthstatus).

### EOF callback
`Boolean eof_callback()`

Called when the decoder wants to know if the stream has no more data, has arrived to its end of file. Return true if have arrived the EOF, or false otherwise.

### Write callback
`Number read_callback(Object frame, [Buffer] buffers)`

Called when the decoder decoded some data. `frame` contain a [FLAC__Frame](https://xiph.org/flac/api/structFLAC____Frame.html) representation in JavaScript. `buffers` are the array of buffers (one per channel). Return a valid value from [bindings.decoder.WriteStatus](#get-number-writestatus).

### Metadata callback
`read_callback(Object metadata)`

Called when the decoder read a metadata block, and you requested that block to be passed here. `metadata` is a JavaScript representation of a [FLAC__StreamMetadata](https://xiph.org/flac/api/structFLAC____StreamMetadata.html) struct.

### Error callback
`error_callback(Number error)`

Called when the decoder had an error. See [bindings.decoder.ErrorStatus](#get-number-errorstatus) and [bindings.decoder.ErrorStatusString](#get-string-errorstatustring) to know what's going on.
