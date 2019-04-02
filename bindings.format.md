Contains all the functions and objects for [FLAC/format](https://xiph.org/flac/api/group__flac__format.html) interface. Don't think this documentation is a full replacement of the FLAC's one. Only tells all available functions, and the relation to the FLAC API, with a short description.

Read carefully this Wiki page because contains all the mappings between the C structs and Javascript objects.

## Mappings C <=> Javascript
### [FLAC__StreamMetadata][1]

This structs has different forms depending on its type. Each type will be mapped to a JS class, whose base is always `Metadata`. Will contain the same attributes for its type:

 - [FLAC__StreamMetadata_StreamInfo](#flac__streammetadata_streaminfo)
 - [FLAC__StreamMetadata_Padding](#flac__streammetadata_padding)
 - [FLAC__StreamMetadata_Application](#flac__streammetadata_application)
 - [FLAC__StreamMetadata_SeekPoint](#flac__streammetadata_seekpoint)
 - [FLAC__StreamMetadata_SeekTable](#flac__streammetadata_seektable)
 - [FLAC__StreamMetadata_VorbisComment_Entry](#flac__streammetadata_vorbicomment_entry)
 - [FLAC__StreamMetadata_VorbisComment](#flac__streammetadata_vorbiscomment)
 - [FLAC__StreamMetadata_CueSheet_Index](#flac__streammetadata_cuesheet_index)
 - [FLAC__StreamMetadata_CueSheet_Track](#flac__streammetadata_cuesheet_track)
 - [FLAC__StreamMetadata_CueSheet](#flac__streammetadata_cuesheet)
 - [FLAC__StreamMetadata_Picture](#flac__streammetadata_picture)
 - [FLAC__StreamMetadata_Unknown](#flac__streammetadata_unknown)

They will contain these three attributes:

  - Number `type`: Indicates the type as a `Number`
  - Boolean `isLast`: Indicates if this block is the last
  - Number `length`: Indicates the length in bytes of the data block

And this methods:

### clone(): Metadata
[FLAC__metadata_clone()][37]

Tryies to clone the metadata object into a new one.

### isEqual(other: Metadata): boolean
[FLAC__metadata_is_equal()][38]

Returns true if both metadata objects are equals.

> Metadata objects have associated the C counterpart inside the `this` object (V8 thing). You cannot access to the raw pointer directly, but rather you have access to each field which will then access (or modify) the C struct directly. The object will always be updated.

> **NOTE**: Any operation of add or delete an item to all attributes that returns an `Array` *won't affect* the internal data. You must call their special methods for alter them.

### [FLAC__StreamMatadata_StreamInfo][2]

 - Number `minBlocksize`
 - Number `maxBlocksize`
 - Number `minFramesize`
 - Number `maxFramesize`
 - Number `channels`
 - Number `bitsPerSample`
 - Number `sampleRate`
 - Number `totalSamples`
 - Array `md5sum` _buffer of 16 bytes, modify the buffer, modifies the underlying struct_

### [FLAC__StreamMetadata_Padding][3]

Has nothing inside it. It's only a padding block :)

### [FLAC__StreamMetadata_Application][4]

 - Buffer `id` _contains the 4 byte in the buffer. Any modifications on this will affect the real one. If you change the buffer, you will lost the access to the array._
 - Buffer `data` _contains the data, its length is determined by the length attribute in the StreamMetadata object. You can also change the buffer, in this case the `...set_data` function will be called for you_

### [FLAC__StreamMetadata_SeekPoint][5]

 - Number | BigInt `sampleNumber`
 - Number | BigInt `streamOffset`
 - Number `frameSamples`

### [FLAC__StreamMetadata_SeekTable][6]

 - Array `points` *an array of FLAC__StreamMetadata_SeekPoints. Adding or deleting elements on this array __won't affect the C struct__, but modifying the items inside will affect the internal data. Use the [bindings.metadata](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata/) functions to modify them. Modifications in the elements inside will, instead, modify the C struct.*

#### resizePoints(newSize: number): boolean
[FLAC__metadata_seektable_resize_points()][39]

Changes the size of the seek points to the new one.

#### setPoint(pos: number, point: SeekTablePoint): boolean
[FLAC__metadata_seektable_set_point()][40]

#### insertPoint(pos: number, point: SeekTablePoint): boolean
[FLAC__metadata_seektable_insert_point()][41]

#### deletePoint(pos: number): boolean
[FLAC__metadata_seektable_delete_point()][42]

Deletes a point in the position `pos`.

#### isLegal(): boolean
[FLAC__metadata_seektable_is_legal()][43]

Checks wether the Seek Table is valid or not.

#### templateAppendPlaceholders(num: number): boolean
[FLAC__metadata_seektable_template_append_placeholders()][44]

Appends a number of placeholders points into the Seek Table.

#### templateAppendPoint(samplePoint: number | bigint): boolean
[FLAC__metadata_seektable_template_append_point()][45]

Append a specific seek point to the end of the table.

#### templateAppendPoints(samplePoints: Array<number | bigint>): boolean
[FLAC__metadata_seektable_template_append_points()][46]

Append some seek points to the end of the table.

#### templateAppendSpacedPoints(num: number, totalSamples: number | bigint): boolean
[FLAC__metadata_seektable_template_append_spaced_points()][47]

Append a set of evenly-spaced seek point templates to the end of a seek table.

#### templateAppendSpacedPointsBySamples(num: number, totalSamples: number | bigint): boolean
[FLAC__metadata_seektable_template_append_spaced_points_by_samples()][48]

Append a set of evenly-spaced seek point templates to the end of a seek table.

#### templateSort(compact?: boolean)
[FLAC__metadata_seektable_template_sort()][49]

Sort a seek table's seek points according to the format specification, removing duplicates. After all calls of `seektable_template_*` methods, you **must** call this one to make the table valid.
-

### [FLAC__StreamMetadata_VorbisComment_Entry][7]

This is really a String. But is special. Has a format that follows [this specification][8], but without the framing bit. Modify this String won't affect the C version of it. **Never will do**.

### [FLAC__StreamMetadata_VorbisComment][9]

 - String `vendorString` *this really is a VorbisComment_Entry?*
 - Array `comments` *an array of VorbisComment_Entry, so an array of Strings. All changes to the items or the array must be done using the [bindings.metadata](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata/). Changes to the array or its items will not affect the internal data.*

See [VorbisComment functions](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#vorbiscomment-metadata-functions).

### [FLAC__StreamMetadata_CueSheet_Index][10]

 - Number `offset` _if the node version has no support for `bigint`, then values will be truncated to 48 bit_
 - Number `number` _only can store values from 0 to 255_

### [FLAC__StreamMetadata_CueSheet_Track][11]

 - Number `offset` _if the node version has no support for `bigint`, then values will be truncated to 48 bit_
 - Number `number` _only can store values from 0 to 255_
 - Number `type` _only can store 0 or 1_
 - Number `preEmphasis` _only can store 0 or 1_
 - String `isrc` _always 12 alpha-numeric characters_
 - Array `indices` *an array of FLAC__StreamMetadata_CueSheet_Index. Adding or deleting elements on this array __won't affect the internal data__. Use the [bindings.metadata](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata/) functions to modify them. Modifications in inside items will, instead, modify the internal data.*

See [CueSheet functions](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#cuesheet-metadata-functions).

### [FLAC__StreamMetadata_CueSheet][12]

 - String `mediaCatalogNumber` _a string from 0 to 128 bytes (not chars)_
 - Number `leadIn` _if the node version has no support for `bigint`, then values will be truncated to 48 bit_
 - Boolean `is_cd`
 - Array `tracks` *an array of FLAC__StreamMetadata_CueSheet_Track. Adding or deleting elements on this array __won't affect the internal data__, but will modify the elements inside if are modified. Use the [bindings.metadata](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata/) functions to modify them. Modifications in inside items will, instead, modify the internal data.*

See [CueSheet functions](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#cuesheet-metadata-functions).

### [FLAC__StreamMetadata_Picture][13]

 - Number `pictureType` TODO
 - String `mime_type` _you must use [bindings.metadata.picture_set_mime_type](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-picutre_set_mime_typeobject-metadata-string-mimeType) to modify this field._
 - String `description` _you must use [bindings.metadata.picture_set_description](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-picutre_set_descriptionobject-metadata-string-mimeType) to modify this field._
 - Number `width`
 - Number `height`
 - Number `depth`
 - Number `colors`
 - Buffer `data`

See [Picture functions](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#picture-metadata-functions).

### [FLAC__StreamMetadata_Unknown][14]

 - Buffer `data` _length is determined in the StreamMetadata block. You are free to modify its contents, but you cannot change the pointer._

## Functions

### Boolean sample_rate_is_valid(Number samplerate)
[FLAC__format_sample_rate_is_valid()][15]

### Boolean blocksize_is_subset(Number blocksize, Number samplerate)
[FLAC__format_blocksize_is_subset()][16]

### Boolean sample_rate_is_subset(Number samplerate)
[FLAC__format_sample_rate_is_subset()][17]

### Boolean vorbiscomment_entry_name_is_legal(String name)
[FLAC__format_vorbiscomment_entry_name_is_legal()][18]

### Boolean vorbiscomment_entry_value_is_legal(String value)
[FLAC__format_vorbiscomment_entry_value_is_legal()][19]

Only pass the value, the bindings will get the length for you.

### Boolean vorbiscomment_entry_is_legal(String entry)
[FLAC__format_vorbiscomment_entry_is_legal()][20]

Only pass the entry _NAME=Value_ and it will get the length for you.

### Boolean seektable_is_legal(Object seektable)
[FLAC__format_seektable_is_legal()][21]

The object `seektable` must be created using the Metadata API.

### Object seektable_sort(Object seektable)
[FLAC__format_seektable_sort()][22]

The object `seektable` must be created using the Metadata API. Returns the object reordered.

### Boolean or String cuesheet_is_legal(Object cuesheet, Boolean check)
[FLAC__format_cuesheet_is_legal()][23]

The object `cuesheet` must be created using the Metadata API. Returns true if its OK, or returns a String with an error message.

### Boolean or String picture_is_legal(Object picture)
[FLAC__format_picture_is_legal()][24]

The object `picutre` must be created using the Metadata API. Returns true if its OK, or returns a String with an error message.

## Enums

### get Number MetadataType[]
[FLAC__MetadataType][25]

    {
        STREAMINFO: 0, PADDING: 1, APPLICATION: 2, SEEKTABLE: 3,
        VORBIS_COMMENT: 4, CUESHEET: 5, PICTURE: 6, UNDEFINED: 7
    }

### get Number EntropyCodingMethodType[]
[FLAC__EntropyCodingMethodType][26]

    {
        PARTITIONED_RICE: 0, PARTITIONED_RICE2: 1
    }

### get Number SubframeType[]
[FLAC__SubframeType][27]

    {
        CONSTANT: 0, VERBATIM: 1, FIXED: 2, LPC: 3
    }

### get Number ChannelAssignment[]
[FLAC__ChannelAssignment][28]

    {
        INDEPENDENT: 0, LEFT_SIDE: 1, RIGHT_SIDE: 2, MID_SIDE: 3
    }

### get Number StreamMetadata_Picture_Type[]
[FLAC__StreamMetadata_Picture_Type][29]

    {
        OTHER: 0,
        FILE_ICON_STANDARD: 1,
        FILE_ICON: 2,
        FRONT_COVER: 3,
        BACK_COVER: 4,
        LEAFLET_PAGE: 5,
        MEDIA: 6,
        LEAD_ARTIST: 7,
        ARTIST: 8,
        CONDUCTOR: 9,
        BAND: 10,
        COMPOSER: 11,
        LYRICIST: 12,
        RECORDING_LOCATION: 13,
        DURING_RECORDING: 14,
        DURING_PERFORMANCE: 15,
        VIDEO_SCREEN_CAPTURE: 16,
        FISH: 17,
        ILLUSTRATION: 18,
        BAND_LOGOTYPE: 19,
        PUBLISHER_LOGOTYPE: 20,
        UNDEFINED: ?,
    }

### get Number FrameNumberType[]
[FLAC__FrameNuberType][30]

    {
        FRAME_NUMBER: 0, SAMPLE_NUMBER: 1
    }

### get String MetadataTypeString[]
[FLAC__MetadataTypeString][31]

### get String EntropyCodingMethodTypeString[]
[FLAC__EntropyCodingMethodTypeString][32]

### get String SubframeTypeString[]
[FLAC__SubframeTypeString][33]

### get String ChannelAssignmentString[]
[FLAC__ChannelAssignmentString][34]

### get String FrameNumberTypeString[]
[FLAC__FrameNumberTypeString][35]

### get String StreamMetadata_Picture_TypeString[]
[FLAC__StreamMetadata_Picture_TypeString][36]


  [1]: https://xiph.org/flac/api/structFLAC____StreamMetadata.html
  [2]: https://xiph.org/flac/api/structFLAC____StreamMetadata__StreamInfo.html
  [3]: https://xiph.org/flac/api/structFLAC____StreamMetadata__Padding.html
  [4]: https://xiph.org/flac/api/structFLAC____StreamMetadata__Application.html
  [5]: https://xiph.org/flac/api/structFLAC____StreamMetadata__SeekPoint.html
  [6]: https://xiph.org/flac/api/structFLAC____StreamMetadata__SeekTable.html
  [7]:  https://xiph.org/flac/api/structFLAC____StreamMetadata__VorbisComment__Entry.html
  [8]: https://www.xiph.org/vorbis/doc/v-comment.html
  [9]: https://xiph.org/flac/api/structFLAC____StreamMetadata__VorbisComment.html
  [10]: https://xiph.org/flac/api/structFLAC____StreamMetadata__CueSheet__Index.html
  [11]: https://xiph.org/flac/api/structFLAC____StreamMetadata__CueSheet__Track.html
  [12]: https://xiph.org/flac/api/structFLAC____StreamMetadata__CueSheet.html
  [13]: https://xiph.org/flac/api/structFLAC____StreamMetadata__Picture.html
  [14]: https://xiph.org/flac/api/structFLAC____StreamMetadata__Unknown.html
  [15]: https://xiph.org/flac/api/group__flac__format.html#ga985a32bf66e3a69a48e8f9ccd7c5e2e9
  [16]: https://xiph.org/flac/api/group__flac__format.html#ga5370258a7aae32ad18b4c69fbd5e4a36
  [17]: https://xiph.org/flac/api/group__flac__format.html#gae305f200f9f4fca80f8ee3d004cf1164
  [18]: https://xiph.org/flac/api/group__flac__format.html#gae5fb55cd5977ebf178c5b38da831c057
  [19]: https://xiph.org/flac/api/group__flac__format.html#gad4509984c8a8a0b926a4fb1ba25ec449
  [20]: https://xiph.org/flac/api/group__flac__format.html#gab98da8754f99fdf7ba0583275b200de3
  [21]: https://xiph.org/flac/api/group__flac__format.html#ga02ed0843553fb8f718fe8e7c54d12244
  [22]: https://xiph.org/flac/api/group__flac__format.html#ga64dede2811616c7aa41caaed9c855cd4
  [23]: https://xiph.org/flac/api/group__flac__format.html#gaa9ed0fa4ed04dbfdaa163d0f5308c080
  [24]: https://xiph.org/flac/api/group__flac__format.html#ga82ca3ffc97c106c61882134f1a7fb1be
  [25]: https://xiph.org/flac/api/group__flac__format.html#gac71714ba8ddbbd66d26bb78a427fac01
  [26]: https://xiph.org/flac/api/group__flac__format.html#ga951733d2ea01943514290012cd622d3a
  [27]: https://xiph.org/flac/api/group__flac__format.html#ga1f431eaf213e74d7747589932d263348
  [28]: https://xiph.org/flac/api/group__flac__format.html#ga79855f8525672e37f299bbe02952ef9c
  [29]: https://xiph.org/flac/api/group__flac__format.html#gaf6d3e836cee023e0b8d897f1fdc9825d
  [30]: https://xiph.org/flac/api/group__flac__format.html#ga8fe9ebc78386cd2a3d23b7b8e3818e1c
  [31]: https://xiph.org/flac/api/group__flac__format.html#gaa9ad23f06a579d1110d61d54c8c999f0
  [32]: https://xiph.org/flac/api/group__flac__format.html#ga41603ac35eed8c77c2f2e0b12067d88a
  [33]: https://xiph.org/flac/api/group__flac__format.html#ga78d78f45f123cfbb50cebd61b96097df
  [34]: https://xiph.org/flac/api/group__flac__format.html#gab1a1d3929a4e5a5aff2c15010742aa21
  [35]: https://xiph.org/flac/api/group__flac__format.html#ga931a0e63c0f2b31fab801e1dd693fa4e
  [36]: https://xiph.org/flac/api/group__flac__format.html#gaa9ad23f06a579d1110d61d54c8c999f0
  [37]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga29af0ecc2a015ef22289f206bc308d80
  [38]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga6853bcafe731b1db37105d49f3085349
  [39]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaffa16bae5e3683c983dc137fd56f0c26
  [40]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaa1a69eb95a3c17aa973466589e85f3c1
  [41]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga794109d40ff0065659c005f1cf86d3c9
  [42]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga8e42ac803f857eaa7814838c49a15c5f
  [43]: https://xiph.org/flac/api/group__flac__metadata__object.html#gacd3e1b83fabc1dabccb725b2876c8f53
  [44]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga6280327ed000ee85846a5533fd40a33b
  [45]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga0b3aca4fbebc206cd79f13ac36f653f0
  [46]: https://xiph.org/flac/api/group__flac__metadata__object.html#gac838116fa0e48242651944ab94bab508
  [47]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga7dcbd38a3a71a8aa26e93a6992a8f83e
  [48]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga6bce5ee9332ea070d65482a2c1ce1c2d
  [49]: https://xiph.org/flac/api/group__flac__metadata__object.html#gafb0449b639ba5c618826d893c2961260