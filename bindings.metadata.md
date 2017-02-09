Contains all the functions and objects for [FLAC/metadata](https://xiph.org/flac/api/group__flac__metadata__object.html) interface. Don't think this documentation is a full replacement of the FLAC's one. Only tells all available functions, and the relation to the FLAC API, with a short description. If this documents lacks a function from the FLAC API, it means that has no bounded.

See the [C <=> Javascript mapping](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format) and how they work.

 - [Metadata functions](#metadata-functions)
 - [Application metadata functions](#application-metadata-functions)
 - [SeekTable metadata functions](#seektable-metadata-functions)
 - [VorbisComment metadata functions](#vorbiscomment-metadata-functions)
 - [CueSheet metadata functions](#cuesheet-metadata-functions)
 - [Picture metadata functions](#picture-metadata-functions)

## Metadata functions

### Object? new(Number type)
[FLAC__metadata_new()][1]

Returns an object of type `type`, or null if failed. Valid values for `type` can be found [here](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-number-metadatatype).

### Object? clone(Buffer metadata)
[FLAC__metadata_clone()][2]

Tryies to clone the metadata object into a new one.

### delete(Buffer metadata)
[FLAC__metadata_delete()][3]

Deletes the metadata object.

### Boolean is_equal(Buffer metadata1, Buffer metadata2)
[FLAC__metadata_is_equal()][4]

Returns true if both metadata objects are equals.

## Application metadata functions

### Boolean application_set_data(Buffer metadata, Buffer data)
[FLAC__metadata_application_set_data()][5]

Sets the data value for an application metadata object. Always makes a copy of the data.

## SeekTable metadata functions

### Boolean seektable_resize_points(Buffer metadata, Number newSize)
[FLAC__metadata_seektable_resize_points()][6]

Changes the size of the seek points to the new one.

### Boolean seektable_set_point(Buffer metadata, Number pos, Object point)
[FLAC__metadata_seektable_set_point()][7]

The `point` object must have this structure:

    {
        "sample_number": ...,
        "stream_offset": ...,
        "frame_samples": ...
    }

### Boolean seektable_insert_point(Buffer metadata, Number pos, Object point)
[FLAC__metadata_seektable_insert_point()][8]

The `point` object must have the structure show before.

### Boolean seektable_delete_point(Buffer metadata, Number pos)
[FLAC__metadata_seektable_delete_point()][9]

Deletes a point in the position `pos`.

### Boolean seektable_is_legal(Buffer metadata)
[FLAC__metadata_seektable_is_legal()][10]

Checks wether the Seek Table is valid or not.

### Boolean seektable_template_append_placeholders(Buffer metadata, Number num)
[FLAC__metadata_seektable_template_append_placeholders()][11]

Appends a number of placeholders points into the Seek Table.

### Boolean seektable_template_append_point(Buffer metadata, Number samplePoint)
[FLAC__metadata_seektable_template_append_point()][12]

Append a specific seek point to the end of the table.

### Boolean seektable_template_append_points(Buffer metadata, Array[Number] samplePoints)
[FLAC__metadata_seektable_template_append_points()][13]

Append some seek points to the end of the table.

### Boolean seektable_template_append_spaced_points(Buffer metadata, Number num, Number totalSamples)
[FLAC__metadata_seektable_template_append_spaced_points()][14]

Append a set of evenly-spaced seek point templates to the end of a seek table.

### Boolean seektable_template_append_spaced_points_by_samples(Buffer metadata, Number num, Number totalSamples)
[FLAC__metadata_seektable_template_append_spaced_points_by_samples()][15]

Append a set of evenly-spaced seek point templates to the end of a seek table.

### Boolean seektable_template_sort(Buffer metadata, Boolean compact)
[FLAC__metadata_seektable_template_sort()][16]

Sort a seek table's seek points according to the format specification, removing duplicates. After all calls of `seektable_template_*` methods, you **must** call this one to make the table valid.

## VorbisComment metadata functions

### Boolean vorbiscomment_set_vendor_string(Buffer metadata, String vendorString)
[FLAC__metadata_vorbiscomment_set_vendor_string()][17]

Sets the vendor string of a VorbisComment. Always makes a copy of the string.

### Boolean vorbiscomment_resize_comments(Buffer metadata, Number newSize)
[FLAC__metadata_vorbiscomment_resize_comments()][18]

Changes the size of the VorbisComment list.

### Boolean vorbiscomment_set_comment(Buffer metadata, Number pos, String comment)
[FLAC__metadata_vorbiscomment_set_comment()][19]

Overwrites an entry positioned in `pos` with `comment`. Always makes a copy of the string.

### Boolean vorbiscomment_insert_comment(Buffer metadata, Number pos, String comment)
[FLAC__metadata_vorbiscomment_insert_comment()][20]

Inserts in `pos` position a new `comment`. Always makes a copy of the string.

### Boolean vorbiscomment_append_comment(Buffer metadata, String comment)
[FLAC__metadata_vorbiscomment_append_comment()][21]

Inserts at the end of the list a new `comment`. Always makes a copy of the string.

### Boolean vorbiscomment_replace_comment(Buffer metadata, String comment, Boolean all)
[FLAC__metadata_vorbiscomment_replace_comment()][22]

Replaces the first, of all if `all` is true, comment(s) that matches the field name (`NAME=Value`, only the `NAME` part will match). Always makes a copy of the string.

### Boolean vorbiscomment_delete_comment(Buffer metadata, Number pos)
[FLAC__metadata_vorbiscomment_delete_comment()][23]

Deletes the VorbisComment entry on the position `pos`.

### Number vorbiscomment_find_entry_from(Buffer metadata, Number offset, String name)
[FLAC__metadata_vorbiscomment_find_entry_from()][24]

Find the first entry starting from `offset` position and matching the field name with `name`. 

### Number vorbiscomment_remove_entry_matching(Buffer metadata, String name)
[FLAC__metadata_vorbiscomment_remove_entry_matching()][25]

Removes the first entry that matches its field name with `name`.

### Number vorbiscomment_remove_entries_matching(Buffer metadata, String name)
[FLAC__metadata_vorbiscomment_remove_entries_matching()][26]

Removes all entries that match their field name with `name`.

## CueSheet metadata functions

### Object? cuesheet_track_new()
[FLAC__metadata_cuesheet_track_new()][27]

Creates a new [CueSheet Track](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#flac__streammetadata_cuesheet_track).

### Object? cuesheet_track_clone(Buffer cuesheettrack)
[FLAC__metadata_cuesheet_track_clone()][28]

Clones a CueSheet Track.

### cuesheet_track_delete(Buffer cuesheettrack)
[FLAC__metadata_cuesheet_track_delete()][29]

Deletes a CueSheet Track

### Boolean cuesheet_track_resize_indices(Buffer metadata, Number pos, Number newNum)
[FLAC__metadata_cuesheet_track_resize_indices()][30]

Resizes the indices list to `newNum` for the track number `pos`.

### Boolean cuesheet_track_insert_index(Buffer metadata, Number trackPos, Number indexPos, Number offset, Number number)
[FLAC__metadata_cuesheet_track_insert_index()][31]

Inserts a new index in the position `indexPos` for the track number `trackPos`. The values for the new point are `offset` and `number`. Here don't need to pass an object. Because yes...

### Boolean cuesheet_track_insert_blank_index(Buffer metadata, Number trackPos, Number indexPos)
[FLAC__metadata_cuesheet_track_insert_blank_index()][32]

Inserts a new empty index in the position `indexPos` for the track number `trackPos`.

### Boolean cuesheet_track_delete_index(Buffer metadata, Number trackPos, Number indexPos)
[FLAC__metadata_cuesheet_track_delete_index()][33]

Deletes an index in the position `indexPos` for the track number `trackPos`.

### Boolean cuesheet_resize_tracks(Buffer metadata, Number newTrackSize)
[FLAC__metadata_cuesheet_resize_tracks()][34]

Resize the track array.

### Boolean cuesheet_set_track(Buffer metadata, Number trackPos, Object track)
[FLAC__metadata_cuesheet_set_track()][35]

Sets a track in a CueSheet block. The ownership of the object will be passed to the `metadata` object, so you don't need to delete the `track` object.

### Boolean cuesheet_insert_track(Buffer metadata, Number trackPos, Object track)
[FLAC__metadata_cuesheet_insert_track()][36]

Insert a track in a CueSheet block at `trackPos`.  The ownership of the object will be passed to the `metadata` object, so you don't need to delete the `track` object.

### Boolean cuesheet_insert_blank_track(Buffer metadata, Number trackPos)
[FLAC__metadata_cuesheet_insert_blank_track()][37]

Insert a blank track in a CueSheet block at `trackPos`.

### Boolean cuesheet_delete_track(Buffer metadata, Number trackPos)
[FLAC__metadata_cuesheet_delete_track()][38]

Deletes the track in `trackPos`.

### Boolean or String cuesheet_is_legal(Buffer metadata, Number trackPos)
[FLAC__metadata_cuesheet_is_legal()][39]

Checks whether the track is valid (returning `true`) or if there's an error (returning a string).

### Number cuesheet_calculate_cddb_id(Buffer metadata)
[FLAC__metadata_cuesheet_calculate_cddb_id()][40]

Calculate and return the CDDB/freedb ID for a cue sheet. The function assumes the cue sheet corresponds to a CD; the result is undefined if the cuesheet's `is_cd` value is not set.

## Picture metadata functions

### Boolean picture_set_mime_type(Buffer metadata, String mimetype)
[FLAC__metadata_picture_set_mime_type()][41]

Sets the MIME type for the picture. Always will copy the string.

### Boolean picture_set_description(Buffer metadata, String description)
[FLAC__metadata_picture_set_description()][42]

Sets the description of the picture. Always will copy the string.

### Boolean picture_set_data(Buffer metadata, Buffer data)
[FLAC__metadata_picture_set_data()][43]

Copies the data inside the buffer `data` into the picture metadata.

### Boolean or String picture_is_legal(Buffer metadata)
[FLAC__metadata_picture_is_legal()][44]

Checks whether the picture metadata is valid (returning `true`) or is invalid (returning a string).

  [1]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga5df7bc8c72cafed1391bdc5ffc876e0f
  [2]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga29af0ecc2a015ef22289f206bc308d80
  [3]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga6b3159744a1e5c4ce9d349fd0ebae800
  [4]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga6853bcafe731b1db37105d49f3085349
  [5]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga07cd39bbe12f4f4e144e38c5265b997d
  [6]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaffa16bae5e3683c983dc137fd56f0c26
  [7]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaa1a69eb95a3c17aa973466589e85f3c1
  [8]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga794109d40ff0065659c005f1cf86d3c9
  [9]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga8e42ac803f857eaa7814838c49a15c5f
  [10]: https://xiph.org/flac/api/group__flac__metadata__object.html#gacd3e1b83fabc1dabccb725b2876c8f53
  [11]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga6280327ed000ee85846a5533fd40a33b
  [12]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga0b3aca4fbebc206cd79f13ac36f653f0
  [13]: https://xiph.org/flac/api/group__flac__metadata__object.html#gac838116fa0e48242651944ab94bab508
  [14]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga7dcbd38a3a71a8aa26e93a6992a8f83e
  [15]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga6bce5ee9332ea070d65482a2c1ce1c2d
  [16]: https://xiph.org/flac/api/group__flac__metadata__object.html#gafb0449b639ba5c618826d893c2961260
  [17]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga5cf1a57afab200b4b67730a77d3ee162
  [18]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga829152404c9d160c7bc67699dd7f857e
  [19]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaefadb16fe0fff9600beab0edbac8d226
  [20]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga44ec196a99c8cd7d1d50817c8532ddb3
  [21]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga889b8b9c5bbd1070a1214c3da8b72863
  [22]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga0608308e8c4c09aa610747d8dff90a34
  [23]: https://xiph.org/flac/api/group__flac__metadata__object.html#gafe14896322f7d638f5de0c61addd1dc7
  [24]: https://xiph.org/flac/api/group__flac__metadata__object.html#gab644c34515c04630c62a7645fab2947e
  [25]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga017d743b3200a27b8567ef33592224b8
  [26]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga5a3ff5856098c449622ba850684aec75
  [27]: https://xiph.org/flac/api/group__flac__metadata__object.html#gafe2983a9c09685e34626cab39b3fb52c
  [28]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga1293d6df6daf2d65143d8bb40eed9261
  [29]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaa533fd7b72fa079e783de4b155b241ce
  [30]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga484f21de7d533e4825cf807d29ef0204
  [31]: https://xiph.org/flac/api/group__flac__metadata__object.html#gae8be6ad7b27a18c91eb0b91dc305e433
  [32]: https://xiph.org/flac/api/group__flac__metadata__object.html#gafd40ef6dcc277f99934deee5367cc627
  [33]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga84584f2244b7d8597b8fec1d81ea5fb8
  [34]: https://xiph.org/flac/api/group__flac__metadata__object.html#gac99e38ed08f342665c63913bd0cc33fc
  [35]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaa4708c652be442b19227695621b62088
  [36]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaa974947ae8ec1c86cbb155e0af7593e9
  [37]: https://xiph.org/flac/api/group__flac__metadata__object.html#gab4a8c0855971e650df3331daf84d3fd1
  [38]: https://xiph.org/flac/api/group__flac__metadata__object.html#gae1912dfbc599c79732025fd5a5f279cc
  [39]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga1a443d9299ce69694ad59bec4519d7b2
  [40]: https://xiph.org/flac/api/group__flac__metadata__object.html#gaff2f825950b3e4dda4c8ddbf8e2f7ecd
  [41]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga4511ae9ca994c9f4ab035a3c1aa98f45
  [42]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga293fe7d8b8b9e49d2414db0925b0f442
  [43]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga00c330534ef8336ed92b30f9e676bb5f
  [44]: https://xiph.org/flac/api/group__flac__metadata__object.html#ga88268a5186e37d4b98b4df7870561128
