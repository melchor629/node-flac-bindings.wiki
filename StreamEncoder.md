A [stream.Transform][1] class that converts some PCM input to flac output, all in memory, suitable for connecting to other streams.

## StreamEncoder(options)
You can pass all the options that can expect the [Transform][1] object, but also you can pass:

 - **isOggStream**: Boolean
	 - Indicates if the output would be an ogg stream or a raw FLAC stream
	 - Defaults to **false**
 - **channels**: Number
	 - Indicates to the encoder the number of channels that will have the PCM stream
	 - Defaults to **2**
 - **bitsPerSample**: Number
	 - Indicates to the encoder the bits per sample of the PCM stream
	 - Defaults to **16**
 - **samplerate**: Number
	 - Indicates to the encoder the samplerate of the PCM stream
	 - Defaults to **44100**
 - **oggSerialNumber**: Number
	 - Indicates the serial number of the ogg stream, if its an ogg stream
	 - No default value, you **must** provide this value if its an **ogg stream**
 - **totalSamplesEstimate**: Number
	 - An estimation of the total samples of the PCM stream
	 - Optional
 - **inputAs32**: Boolean
         - Tells the encoder that the input is in `bitsPerSamples` but stored in 32 bit integer, common in 24 bit audio input. Default value is `false` except if the `bitsPerSamples` is 24.
         - Optional
 - **compressionLevel**: Number
    - Sets the compression level for the decoder, changing the parameters below this one for you
    - [See what are the parameters changed](https://xiph.org/flac/api/group__flac__stream__encoder.html#gae49cf32f5256cb47eecd33779493ac85)
    - Optional
 - **doMidSideStereo**: Boolean
    - When `true`, encodes stereo streams using mid-side encoding.
    - Optional
 - **looseMidSideStereo**: Number
    - When `true` and `doMidSideStereo` set to `true`, enables adaptative switching between mid-side and left-right encoding
    - Optional
 - **apodization**: String
    - [See  this link](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga6598f09ac782a1f2a5743ddf247c81c8)
    - Optional
 - **maxLpcOrder**: Number
    - Set the maximum LPC Order, or set to 0 to use fixed predictors
    - Optional
 - **qlpCoeffPrecision**: Number
    - Set the precision of the QLP coefficients, or 0 to let the encoder select it for you
    - Optional
 - **doQlpCoeffPrecSearch**: Boolean
    - [See  this link](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga495890067203958e5d67a641f8757b1c)
    - Optional
 - **doExhaustiveModelSearch**: Boolean
    - [See  this link](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga054313e7f6eaf5c6122d82c6a8b3b808)
    - Optional
 - **minResidualPartitionOrder**: Number
    - [See  this link](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga31867a9cf8bc7276942381e4a8145969)
    - Optional
 - **maxResidualPartitionOrder**: Number
    - [See  this link](https://xiph.org/flac/api/group__flac__stream__encoder.html#gac2e2147be6e4edf68e02d011349fa08c)
    - Optional
 - **riceParameterSearchDist**: Number
    - [See  this link](https://xiph.org/flac/api/group__flac__stream__encoder.html#ga11f0c589113b17507c0a620b7872036c)
    - Optional

### StreamEncoder.write(Buffer chunk, Callback? callback)
Writes some PCM data to be encoded. The buffer must contain PCM with the bps passed in the constructor, that is, if you want a 16 bps, the buffer must contain 16bps PCM. It will transform for you to 32bit buffer, that is the kind of data accepted by FLAC library, except you set to true the option `inputAs32`.

### Buffer StreamEncoder.read()
Reads all encoded audio stored in the buffer. It is not recommended to pass the size parameter, available in the implementation of [Transform][1] stream.

  [1]: https://nodejs.org/api/stream.html#stream_duplex_and_transform_streams