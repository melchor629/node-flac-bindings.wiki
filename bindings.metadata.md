Contains all the functions and objects for [FLAC/metadata](https://xiph.org/flac/api/group__flac__metadata__object.html) interface. Don't think this documentation is a full replacement of the FLAC's one. Only tells all available functions, and the relation to the FLAC API, with a short description. If this documents lacks a function from the FLAC API, it means that has no bounded.

See the [C <=> Javascript mapping](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format) and how they work.

 - [Metadata functions](#metadata-functions)
 - [Application metadata functions](#application-metadata-functions)
 - [SeekTable metadata functions](#seektable-metadata-functions)
 - [VorbisComment metadata functions](#vorbiscomment-metadata-functions)
 - [CueSheet metadata functions](#cuesheet-metadata-functions)
 - [Picture metadata functions](#picture-metadata-functions)

## Metadata functions

### Object? new(Buffer metadata)
[FLAC__metadata_new()][1]

### Object? clone(Buffer metadata)
[FLAC__metadata_clone()][2]

### delete(Buffer metadata)
[FLAC__metadata_delete()][3]

### Boolean is_equal(Buffer metadata1, Buffer metadata2)
[FLAC__metadata_is_equal()][4]

## Application metadata functions

### Boolean application_set_data(Buffer metadata, Buffer data)
[FLAC__metadata_application_set_data()][5]

## SeekTable metadata functions

### Boolean seektable_resize_points(Buffer metadata, Number newSize)
[FLAC__metadata_seektable_resize_points()][6]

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

### Boolean seektable_is_legal(Buffer metadata)
[FLAC__metadata_seektable_is_legal()][10]

### Boolean seektable_template_append_placeholders(Buffer metadata, Number num)
[FLAC__metadata_seektable_template_append_placeholders()][11]

### Boolean seektable_template_append_point(Buffer metadata, Number samplePoint)
[FLAC__metadata_seektable_template_append_point()][12]

### Boolean seektable_template_append_points(Buffer metadata, Array[Number] samplePoints)
[FLAC__metadata_seektable_template_append_points()][13]

### Boolean seektable_template_append_spaced_points(Buffer metadata, Number num, Number totalSamples)
[FLAC__metadata_seektable_template_append_spaced_points()][14]

### Boolean seektable_template_append_spaced_points_by_samples(Buffer metadata, Number num, Number totalSamples)
[FLAC__metadata_seektable_template_append_spaced_points_by_samples()][15]

### Boolean seektable_template_sort(Buffer metadata, Boolean compact)
[FLAC__metadata_seektable_template_sort()][16]

## VorbisComment metadata functions

### vorbiscomment_set_vendor_string(Buffer metadata)
[FLAC__metadata_vorbiscomment_set_vendor_string()][17]

### vorbiscomment_resize_comments(Buffer metadata)
[FLAC__metadata_vorbiscomment_resize_comments()][18]

### vorbiscomment_set_comment(Buffer metadata)
[FLAC__metadata_vorbiscomment_set_comment()][19]

### vorbiscomment_insert_comment(Buffer metadata)
[FLAC__metadata_vorbiscomment_insert_comment()][20]

### vorbiscomment_append_comment(Buffer metadata)
[FLAC__metadata_vorbiscomment_append_comment()][21]

### vorbiscomment_replace_comment(Buffer metadata)
[FLAC__metadata_vorbiscomment_replace_comment()][22]

### vorbiscomment_delete_comment(Buffer metadata)
[FLAC__metadata_vorbiscomment_delete_comment()][23]

### vorbiscomment_find_entry_from(Buffer metadata)
[FLAC__metadata_vorbiscomment_find_entry_from()][24]

### vorbiscomment_remove_entry_matching(Buffer metadata)
[FLAC__metadata_vorbiscomment_remove_entry_matching()][25]

### vorbiscomment_remove_entries_matching(Buffer metadata)
[FLAC__metadata_vorbiscomment_remove_entries_matching()][26]

## CueSheet metadata functions

### cuesheet_track_new(Buffer metadata)
[FLAC__metadata_cuesheet_track_new()][27]

### cuesheet_track_clone(Buffer metadata)
[FLAC__metadata_cuesheet_track_clone()][28]

### cuesheet_track_delete(Buffer metadata)
[FLAC__metadata_cuesheet_track_delete()][29]

### cuesheet_track_resize_indices(Buffer metadata)
[FLAC__metadata_cuesheet_track_resize_indices()][30]

### cuesheet_track_insert_index(Buffer metadata)
[FLAC__metadata_cuesheet_track_insert_index()][31]

### cuesheet_track_insert_blank_index(Buffer metadata)
[FLAC__metadata_cuesheet_track_insert_blank_index()][32]

### cuesheet_track_delete_index(Buffer metadata)
[FLAC__metadata_cuesheet_track_delete_index()][33]

### cuesheet_resize_tracks(Buffer metadata)
[FLAC__metadata_cuesheet_resize_tracks()][34]

### cuesheet_set_track(Buffer metadata)
[FLAC__metadata_cuesheet_set_track()][35]

### cuesheet_insert_track(Buffer metadata)
[FLAC__metadata_cuesheet_insert_track()][36]

### cuesheet_insert_blank_track(Buffer metadata)
[FLAC__metadata_cuesheet_insert_blank_track()][37]

### cuesheet_delete_track(Buffer metadata)
[FLAC__metadata_cuesheet_delete_track()][38]

### cuesheet_is_legal(Buffer metadata)
[FLAC__metadata_cuesheet_is_legal()][39]

### cuesheet_calculate_cddb_id(Buffer metadata)
[FLAC__metadata_cuesheet_calculate_cddb_id()][40]

## Picture metadata functions

### picture_set_mime_type(Buffer metadata)
[FLAC__metadata_picture_set_mime_type()][41]

### picture_set_description(Buffer metadata)
[FLAC__metadata_picture_set_description()][42]

### picture_set_data(Buffer metadata)
[FLAC__metadata_picture_set_data()][43]

### picture_is_legal(Buffer metadata)
[FLAC__metadata_picture_is_legal()][44]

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
