Contains all the functions and objects for [FLAC/metadata2](https://xiph.org/flac/api/group__flac__metadata__level2.html) interface. Don't think this documentation is a full replacement of the FLAC's one. Only tells all available functions, and the relation to the FLAC API, with a short description. If this documents lacks a function from the FLAC API, it means that has no bounded.

## functions
### Buffer? chain_new()
[FLAC__metadata_chain_new()][1]

Creates an instance of a _Metadata Chain_ or returns `null` if could not create it.

### chain_delete(Buffer chain)
[FLAC__metadata_chain_delete()][2]

Deletes an instance of a _Metadata Chain_ created by [bindings.metadata2.chain_new()](#buffer-chain_new). Passing an invalid object could crash node or make unexpected things.

### Number chain_status(Buffer chain)
[FLAC__metadata_chain_status()][3]

Gets the current state of the chain. You can get a string value of it with [bindings.metadata2.ChainStatusString](#get-string-chainstatusstring).

### Boolean chain_read(Buffer chain, String filename)
[FLAC__metadata_chain_read()][4]

Reads all metadata from a FLAC file into the chain.

### Boolean chain_read_ogg(Buffer chain, String filename)
[FLAC__metadata_chain_read_ogg()][5]

Reads all metadata from a OGG FLAC file into the chain.

### Boolean chain_write(Buffer chain, bool usePadding, bool preserveFileStats)
[FLAC__metadata_chain_write()][6]

Writes all metadata in the chain into the FLAC file. Read carefully the documentation of this function about the use of `usePadding` and `preserverFileStats`.

### chain_merge_padding(Buffer chain)
[FLAC__metadata_chain_merge_padding()][7]

Merge adjacent _PADDING_ blocks into a single one.

### chain_sort_padding(Buffer chain)
[FLAC__metadata_chain_sort_padding()][8]

Moves all PADDING blocks to the end of the chain, and then merge them into a single block.

### Buffer? iterator_new()
[FLAC__metadata_iterator_new()][9]

Tries to create a new _Metadata Iterator_ and returns a `Buffer` if succeeded, or `null` if it failed.

### iterator_delete(Buffer iterator)
[FLAC__metadata_iterator_delete()][10]

Deletes an instance of a _Metadata Iterator_ created by [bindings.metadata2.iterator_new()](#buffer-iterator_new). Passing an invalid object could crash node or make unexpected things.

### iterator_init(Buffer iterator, Buffer chain)
[FLAC__metadata_iterator_init()][11]

Initializes the iterator with the contents of the chain. But previously you must called any read functions ([bindings.metadata2.chain_read()](#chain_read(buffer-chain-string-filename)) or [bindings.metadata2.chain_read_ogg()](#chain_read_ogg(buffer-chain-string-filename))).

### iterator_next(Buffer iterator)
[FLAC__metadata_iterator_next()][12]

Points the iterator to the next block, if there's more.

### iterator_prev(Buffer iterator)
[FLAC__metadata_iterator_prev()][13]

Points the iterator to the previous block, if it's not in the beginning.

### Number iterator_get_block_type(Buffer iterator)
[FLAC__metadata_iterator_get_block_type()][14]

Get the type of the metadata block at the current position. The value can be converted to string using [bindings.metadata.MetadataTypeString](#).

### Object iterator_get_block(Buffer iterator)
[FLAC__metadata_iterator_get_block()][15]

Returns the current metadata block. You can convert the reference to an js Object using [bindings.metadata.convertToJsObject](#). But **any changes** you make on the js object **will not be reflected** in the chain, so you must save it with [bindings.metadata2.iterator_set_block()](#boolean-iterator_set_block(buffer-iterator-object-metadata)).

### Boolean iterator_set_block(Buffer iterator, Object metadata)
[FLAC__metadata_iterator_set_block()][16]

Replaces the current block by the one passed in `metadata`. The object you pass must be created by this API, either by [bindings.metadata2.iterator_get_block()](#object-iterator_get_block(buffer-iterator)) or any functions in [bindings.metadata](#) section.

### Boolean iterator_delete_block(Buffer iterator, Boolean replaceWithPadding)
[FLAC__metadata_iterator_delete_block()][17]

Removes the current block (either by delete it or by replacing it with padding), and points to the previous block. The metadata block you pass must be created by the [bindings.metadata](#) functions or get by [bindings.metadata2.iterator_get_block()](#object-iterator_get_block(buffer-iterator)).

### Boolean iterator_insert_block_before(Buffer iterator, Object metadata)
[FLAC__metadata_iterator_insert_block_before()][18]

Insert a new block before the current block. The metadata block you pass must be created by the [bindings.metadata](#) functions or get by [bindings.metadata2.iterator_get_block()](#object-iterator_get_block(buffer-iterator)).

### Boolean iterator_insert_block_after(Buffer iterator, Object metadata)
[FLAC__metadata_iterator_insert_block_after()][19]

Insert a new block after the current block. The metadata block you pass must be created by the [bindings.metadata](#) functions or get by [bindings.metadata2.iterator_get_block()](#object-iterator_get_block(buffer-iterator)).

## Enums
### get Number ChainStatus[]
[FLAC__Metadata_ChainStatus][20]

Given a String, returns the number value for the enum value for that string.

### get String ChainStatusString[]

Given a Number, converts it into a String representation of the _Chain Status_.


  [1]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga381a1b6efff8d4e9d793f1dda515bd73
  [2]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga46b6c67f30db2955798dfb5556f63aa3
  [3]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga8e74773f8ca2bb2bc0b56a65ca0299f4
  [4]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga5a4f2056c30f78af5a79f6b64d5bfdcd
  [5]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga3995010aab28a483ad9905669e5c4954
  [6]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga46bf9cf7d426078101b9297ba80bb835
  [7]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga0a43897914edb751cb87f7e281aff3dc
  [8]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga82b66fe71c727adb9cf80a1da9834ce5
  [9]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga1941ca04671813fc039ea7fd35ae6461
  [10]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga374c246e1aeafd803d29a6e99b226241
  [11]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga2e93196b17a1c73e949e661e33d7311a
  [12]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga60449d0c1d76a73978159e3aa5e79459
  [13]: https://xiph.org/flac/api/group__flac__metadata__level2.html#gaa28df1c5aa56726f573f90e4bae2fe50
  [14]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga83ecb59ffa16bfbb1e286e64f9270de1
  [15]: https://xiph.org/flac/api/group__flac__metadata__level2.html#gad3e7fbc3b3d9c192a3ac425c7b263641
  [16]: https://xiph.org/flac/api/group__flac__metadata__level2.html#gaf61795b21300a2b0c9940c11974aab53
  [17]: https://xiph.org/flac/api/group__flac__metadata__level2.html#gadf860af967d2ee483be01fc0ed8767a9
  [18]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga8ac45e2df8b6fd6f5db345c4293aa435
  [19]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga55e53757f91696e2578196a2799fc632
  [20]: https://xiph.org/flac/api/group__flac__metadata__level2.html#gafe2a924893b0800b020bea8160fd4531