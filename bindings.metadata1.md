Contains all the functions and objects for [FLAC/metadata1](https://xiph.org/flac/api/group__flac__metadata__level1.html) interface. Don't think this documentation is a full replacement of the FLAC's one.

### Buffer? new()
[FLAC__metadata_simple_iterator_new()][1]

### delete(Buffer iterator)
[FLAC__metadata_simple_iterator_delete()][2]

### Number status(Buffer iterator)
[FLAC__metadata_simple_iterator_status()][3]

The value returned can be converted to String using [bindings.metadata1.SimpleIteratorStatusString](#get-string-simpleiteratorstatusstring).

### Boolean init(Buffer iterator, String filename, Boolean ro, Boolean preserveFileStats)
[FLAC__metadata_simple_iterator_init()][4]

### Boolean is_writable(Buffer iterator)
[FLAC__metadata_simple_iterator_is_writable()][5]

### Boolean next(Buffer iterator)
[FLAC__metadata_simple_iterator_next()][6]

### Boolean prev(Buffer iterator)
[FLAC__metadata_simple_iterator_prev()][7]

### Boolean is_last(Buffer iterator)
[FLAC__metadata_simple_iterator_is_last()][8]

### Number get_block_offset(Buffer iterator)
[FLAC__metadata_simple_iterator_get_block_offset()][9]

### Number get_block_type(Buffer iterator)
[FLAC__metadata_simple_iterator_get_block_type()][10]

The value returned can be converted to String using [bindings.format.MetadataTypeString](https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-string-metadatatypestring).

### Number get_block_length(Buffer iterator)
[FLAC__metadata_simple_iterator_get_block_length()][11]

### Array get_application_id(Buffer iterator)
[FLAC__metadata_simple_iterator_get_application_id()][12]

Returns the application id in form of array, or false if the block isn't of type of APPLICATION.

### Object get_block(Buffer iterator)
[FLAC__metadata_simple_iterator_get_block()][13]

The object is yours, that means that you must free it using [bindings.metadata.delete](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#delete(object-metadata)).

### Boolean set_block(Buffer iterator)
[FLAC__metadata_simple_iterator_set_block()][14]

### Boolean insert_block_after(Buffer iterator, Object metadata, Boolean usePadding)
[FLAC__metadata_simple_iterator_insert_block_after()][15]

The metadata object must be created and modified using the [bindings.metadata](https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata)
API.

### Boolean delete_block(Buffer iterator, Boolean usePadding)
[FLAC__metadata_simple_iterator_delete_block()][16]

## Enums

### get Number SimpleIteratorStatus[]
[FLAC__Metadata_SimpleIteratorStatus][17]

### get String SimpleIteratorStatusString[]
[FLAC__Metadata_SimpleIteratorStatusString][18]

  [1]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga017ae86f3351888f50feb47026ed2482
  [2]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga4619be06f51429fea71e5b98900cec3e
  [3]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gae8fd236fe6049c61f7f3b4a6ecbcd240
  [4]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gaba8daf276fd7da863a2522ac050125fd
  [5]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga5150ecd8668c610f79192a2838667790
  [6]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gabb7de0a1067efae353e0792dc6e51905
  [7]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga6db5313b31120b28e210ae721d6525a8
  [8]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga9eb215059840960de69aa84469ba954f
  [9]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gade0a61723420daeb4bc226713671c6f0
  [10]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga17b61d17e83432913abf4334d6e0c073
  [11]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga93ec66e9cfb99f04ce4125b8be906cef
  [12]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gad4fea2d7d98d16e75e6d8260f690a5dc
  [13]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga1b7374cafd886ceb880b050dfa1e387a
  [14]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gae1dd863561606658f88c492682de7b80
  [15]: https://xiph.org/flac/api/group__flac__metadata__level1.html#ga7a0c00e93bb37324a20926e92e604102
  [16]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gac3116c8e6e7f59914ae22c0c4c6b0a23
  [17]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gac926e7d2773a05066115cac9048bbec9
  [18]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gaa2a8b972800c34f9f5807cadf6ecdb57
