## First, selecting the API

There's three types of metadata to manipulate metadata on flacs files with the FLAC API:

 - [metadata0](#metadata0)
 - [metadata1](#metadata1)
 - [metadata2](#metadata2)

And then, common to all, the [metadata](#metadata) API that manipulates the objects itself, not the files.

**What offers the metadata0 API?** It's an easy way to only access to the StreamInfo, VorbisComment, CueSheet and Pictures metadata blocks.

**What offers the metadata1 API?** It's the easy way to read and write all metadata blocks from a file using an Iterator. Is quite efficient and uses less memory than _metadata2_ but is slow.

**What offers the metadata2 API?** A complete way to read and write all metadata blocks from a file using an Iterator. Reads all blocks into memory and operates in memory until save. Is faster than level 1 doing operations.

[See this link for a more precise information about the three APIs][1].

[There is an example](#an-example) at the end of this guide. I recommend you first to read the guide and then see the example.

 > **Note** The bindings tries to bind everything, but there are some functions that cannot be bound because of the arguments they need (are difficult to implement or impossible). Pay attention to the documentation of the bindings (available on this Wiki).

 > **Note 2** The documentation is not really a fully documentation, only tries to show what is bound and the differences between the C API and the node bindings. You will always find links to the original C API documentation that will explain better than me how the API works.

 > **Note 3** [See how the C structs and the Javascript objects are mapped][7], keep it in a separate page to see it while you read this guide.

## Metadata0

You can get metadata blocks from the file quickly with that:

```javascript
const flac = require('flac-bindings');
let streamInfo = flac.bindings.metadata0.get_streaminfo('a file.flac');
let tags = flac.bindings.metadata0.get_tags('a file.flac');
let cuesheet = flac.bindings.metadata0.get_cuesheet('a file.flac');
let picture = flac.bindings.metadata0.get_picture('a file.flac', -1, null, null, -1, -1, -1, -1);
```

Easy as that. But remember, you must delete the blocks from memory (free them) when you not need them:

```javascript
flac.bindings.metadata.delete(streamInfo);
flac.bindings.metadata.delete(tags);
flac.bindings.metadata.delete(cuesheet);
flac.bindings.metadata.delete(picture);
```

## Metadata1

With this iterator, things get interesting. First you must create an instance of the iterator:

```javascript
let it = flac.bindings.metadata1.new();
```

You should check if `it` is a valid object (aka: not a `null` object). After that, you must initialize the iterator with a file and some options:

```javascript
flac.bindings.metadata1.init(it, 'a file.flac', isReadOnly, shouldPreserveStats)
```

 > **Note** Is a good practice to check whether this functions return true. That means everything is okay. If something goes wrong you can use [flac.bindings.metadata1.status()][2] to know what happen.

To see how it works the last two parameters, you shold see [the flac documentation][3].

If everything goes right, you can now iterate over the metadata blocks and manipulate them:

```javascript
flac.bindings.metadata1.next(it); //Advances its pointer to the next block
flac.bindings.metadata1.prev(it); //Backs its pointer to the previous block
let blockType = flac.bindings.metadata1.get_block_type(it); //Gets the block type of the block to which the iterator is pointing at
let block = flac.bindings.metadata1.get_block(it); //Gets the block to which the iterator is pointing at
```

 > You can use [flac.bindings.metadata.MetadataTypeString][4] to get a string representation of the type of the metadata block.

The block you get is _yours_ (according to the FLAC API). So you can modify it using the [metadata](#metadata) API or modifing the attributes of the block directly. But you must delete it when it is not needed anymore with the method seen in [Metadata0](#metadata0).

To store any changes of a metadata block, you must call:

```javascript
flac.bindings.metadata1.set_block(it, block, true);
```

 > The `true` value is to indicate the flac API to use padding blocks if available to be as efficient as he can.

You can insert blocks created using the [metadata](#metadata) API (_click the link after read this section, if you want_) in two ways:

```javascript
let newBlock = flac.bindings.metadata.new(flac.bindings.metadata.MetadataType.VORBISCOMMENT);
 ... //Make some stuff using the metadata API and/or directly to the newBlock object
flac.bindings.metadata1.set_block(it, newBlock, true); //Replaces the current block (at which the iterator points)
flac.bindings.metadata1.insert_block_after(it, newBlock, true); //Inserts the now block after the current one, then the iterator will point to the inserted block
```


Easy as that. **Remember** that you must free (_delete_) the blocks using the [metadata](#metadata) API, the bindings nor flac API will do it for you :(

Last thing is how to delete a block:

```javascript
flac.bindings.metadata1.delete_block(it, true); //Deletes the current block (at which the iterator points). You cannot delete STREAMINFO blocks.
```

 > **Note** You cannot delete the STREAMINFO block.

This replaces the current block into a PADDING block (because of that `true` at the end). If you pass a `false`, the block will be deleted and will rewrite all the flac file.

Oh, I nearly forget that, you **must** delete the iterator too, when you don't need it anymore:

```javascript
flac.bindings.metadata1.delete(it);
it = null;
```

And thats all for the Metadata1 API.

## Metadata2

Let's get done with metadata2. Before start coding, you must understand that in this _level_ there are two objects to play with: the _chain_ and the _iterator_. The _chain_ is where you open the file and you write to the file, and also you can consolidate the padding blocks. The iterator is like the _level 1_ ([metadata1](#metadata1)) and you already know how to use it. In this API, everything you do is not saved directly to the file, is all in memory, so you must **ensure to save** the changes and **to not modify** the flac file by other ways while using this API.

Well, let's start creating the chain and initializing it with a file:

```javascript
let chain = flac.bindings.metadata2.chain_new();
flac.bindings.metadata2.chain_read(chain, 'a file.flac'); //Opens the file, reads all blocks into the memory and closes the file
```

 > **Note** Is a good practice to check whether this functions return true. That means everything is okay. If something goes wrong you can use [flac.bindings.metadata2.chain_status()][6] to know what happen.

If everything goes ok, you can now create the iterator. But optionally you can reorder and merge the padding blocks to optimize them (`flac.bindings.metadata2.chain_sort_padding(chain)` and `flac.bindings.metadata2.chain_merge_padding(chain)`). Let's see how to create and initialize the iterator:

```javascript
let it = flac.bindings.metadata2.iterator_new(); //Creates a new level2 iterator
flac.bindings.metadata2.iterator_init(it, chain); //Initializes it with the chain
```

To move the iterator fowards and backwards:

```javascript
flac.bindings.metadata2.iterator_next(it); //Moves the pointer to the next block
flac.bindings.metadata2.iterator_prev(it); //Moves the pointer to the previous block
let blockType = flac.bindings.metadata2.iterator_get_block_type(it); //Gets the block type of the current block
let block = flac.bindings.metadata2.iterator_get_block(it); //Gets the current block
```

 > **Note** In this metadata API the blocks you get are owned by the chain, that means that if you modify them, the changes will be reflected directly to the chain and you don't need to save it back into the iterator, as in [metadata1](#metadata1) does. Also, you cannot **delete** the object using the [metadata](#metadata) API. If you do, you can cause some serious problems, leading to a crash.

If you want to add or replace a block, first you must create and modify it with the [metadata](#metadata) API or directly modifying the attributes, and then you can use this three methods:

```javascript
flac.bindings.metadata2.iterator_insert_after(it, block); //Inserts after the current block, the iterator will point into this new block
flac.bindings.metadata2.iterator_insert_before(it, block); //Inserts before the current block, the iterator will point into this new block
flac.bindings.metadata2.iterator_set_block(it, block); //Replaces the current block with a new one
```

 > **Note** The blocks, once added/replaced into the iterator, will be propiety of the chain. That means that you don't need to delete them, and any changes you do on them will be reflected directly in the chain.
 > **Note 2** You cannot insert STREAMINFO blocks. You cannot insert before the STREAMINFO block, this one will always be the first. You can only replace a STREAMINFO block with another STREAMINFO block. You cannot delete the STREAMINFO block.

To delete a block:

```javascript
flac.bindings.metadata2.iterator_delete_block(it, true); //Deletes the block that the iterator points at. The iterator points to the padding block created, or just the previous one
```

 > The `true` value is to indicate the flac API to replace with a padding block. If `false` is provided, then it will be deleted and the iterator will point to the previous block.
 > **Note** Any references to the block deleted will be invalid, so make sure that you don't use them anymore, otherwise node could crash or do wierd things.

When you are done with the iterator, you must delete it:

```javascript
flac.bindings.metadata2.iterator_delete(it); //Deletes the iterator, but not the chain
it = null;
```

Once done that, you can always reorder and/or merge padding blocks again:

```javascript
flac.bindings.metadata2.chain_sort_padding(chain);
flac.bindings.metadata2.chain_merge_padding(chain);
```

 > **Note** Calling one or both methods will invalidate any iterator. Ensure that you don't have any iterator created before calling any of these methods.

And finally you can save all changes:

```javascript
flac.bindings.metadata2.chain_write(chain, usePadding, shouldPreserveStats);
```

To see how it works the last two parameters, you shold see [the flac documentation][5].

And don't forget to delete the chain when you are done:

```javascript
flac.bindings.metadata2.chain_delete(chain);
chain = null;
```

 > **Note** All references to blocks that were owned by the chain will become invalid. Ensure to not use them anymore or node could crash.


## Metadata

In general, most of the attributes of the C structs can be modified directly without the need of any function. But there's some others that they need to be modified using a function (a C setter). The [mapping between C and Javascript][7] tries to limitate the modification of these attributes when is told to not modify directly (_I recommend you to see how the objects are mapped_).

First, the objects must be created using the API, you cannot simply create a JS Object and pass it to the API, it won't let you go. When creating the object, you must tell the kind of it ([see the possible types][8])

```javascript
let block = flac.bindings.metadata.new(flac.bindings.format.MetadataType.VORBISCOMMENT); //Creates a new metadata block of type VorbisComment
```

The objects can be cloned:

```javascript
let clonedBlock = flac.bindings.metadata.clone(block);
```

The objects must be deleted when not needed (except when using with the [metadata2](#metadata2) API, _remember why?_):

```javascript
flac.bindings.metadata.delete(clonedBlock);
clonedBlock = null;
```

To get things clear, when you read _modify the object directly_, it means:

```javascript
let block = flac.bindings.metadata.new(flac.bindings.format.MetadataType.CUESHEET);
block.media_catalog_number = "ANUMBERFORTHECATALOG123";
block.lead_in = 120;
block.is_cd = true;
  ...
```

It means access to the object directly and modify the attributes directly, because it is possible in some attributes. Remember, all changes done here will be changed in the associated C struct, so you (nor the bindings internally) don't need to call any special methods to make effective this changes.

For this reason and optimisation and etc., all the metadata objects needed in the whole bindings must be created using the method showed before. And also is why you **never, never, never** can modify the `_ptr` attribute of the objects, otherwise you will loose the reference of the C struct and bad things could happen.

The below sections is to get clear with the functions of the metadata API, to know what you can do to modify the attributes that cannot be modified directly.

### Application metadata objects

According to the API, you cannot modify the `data` attribute directly, you must use the function:

```javascript
flac.bindings.metadata.application_set_data(applicationBlock, data); //data must be a buffer
```

### SeekTable metadata objects

To add, delete or modify points in the seek table, you must use the following functions:

  - [`flac.bindings.metadata.seektable_resize_points`][9]
  - [`flac.bindings.metadata.seektable_set_point`][10]
  - [`flac.bindings.metadata.seektable_insert_point`][11]
  - [`flac.bindings.metadata.seektable_delete_point`][12]
  - [`flac.bindings.metadata.seektable_is_legal`][13]
  - [`flac.bindings.metadata.seektable_template_append_placeholders`][14]
  - [`flac.bindings.metadata.seektable_template_append_point`][15]
  - [`flac.bindings.metadata.seektable_template_append_points`][16]
  - [`flac.bindings.metadata.seektable_template_append_spaced_points`][17]
  - [`flac.bindings.metadata.seektable_template_append_spaced_points_by_samples`][18]
  - [`flac.bindings.metadata.seektable_template_sort`][19]

Read carefully how they work (on the C documentation) and how to use it (on the Wiki documentation).

### VorbisComment metadata objects

A VorbisComment is a list of entries and a vendor entry. You cannot modify any of these attributes directly, but the API provides functions to alter them.

To modify the vendor entry, you must use:

  - [`flac.bindings.metadata.vorbiscomment_set_vendor_string`][20]

To insert, delete, resize, replace the entries list, here is a list of functions available:

  - [`flac.bindings.metadata.vorbiscomment_resize_comments`][21]
  - [`flac.bindings.metadata.vorbiscomment_set_comment`][22]
  - [`flac.bindings.metadata.vorbiscomment_insert_comment`][23]
  - [`flac.bindings.metadata.vorbiscomment_append_comment`][24]
  - [`flac.bindings.metadata.vorbiscomment_replace_comment`][25]
  - [`flac.bindings.metadata.vorbiscomment_delete_comment`][26]
  - [`flac.bindings.metadata.vorbiscomment_find_entry_from`][27]
  - [`flac.bindings.metadata.vorbiscomment_remove_entry_matching`][28]
  - [`flac.bindings.metadata.vorbiscomment_remove_entries_matching`][29]

### CueSheet metadata objects

In a CueSheet object, you can modify everything except the list of CueSheet tracks. In a CueSheet track, you can modify everything except the indices list.

To add, replace and delete tracks to the list you can use:

  - [`flac.bindings.metadata.cuesheet_resize_tracks`][30]
  - [`flac.bindings.metadata.cuesheet_set_track`][31]
  - [`flac.bindings.metadata.cuesheet_insert_track`][32]
  - [`flac.bindings.metadata.cuesheet_insert_blank_track`][33]
  - [`flac.bindings.metadata.cuesheet_delete_track`][34]

To add, replace and delete indices in the indices list of a track, first you must create a CueSheet track, modify what you want (and can) and then store the track in the CueSheet object, and then use:

  - [`flac.bindings.metadata.cuesheet_track_resize_indices`][35]
  - [`flac.bindings.metadata.cuesheet_track_insert_index`][36]
  - [`flac.bindings.metadata.cuesheet_track_insert_blank_index`][37]
  - [`flac.bindings.metadata.cuesheet_track_delete_index`][38]

I didn't mention how to create a CueSheet track to modify it and then adding it to the CueSheet metadata object. Here is how:

  - [`flac.bindings.metadata.cuesheet_track_new`][39]
  - [`flac.bindings.metadata.cuesheet_track_clone`][40]

At last, you can check if the CueSheet metadata object is valid with:

  - [`flac.bindings.metadata.cuesheet_is_legal`][41]

### Picture metadata objects

The picture metadata objects can modify the size, the depth and colors (o _colours_) attributes directly, but the MIME type, the description and the image data don't. To modify them, you can use:

  - [`flac.bindings.metadata.picture_set_mime_type`][42]
  - [`flac.bindings.metadata.picture_set_description`][43]
  - [`flac.bindings.metadata.picture_set_data`][44]

You can check if the picture object is valid or not with:

  - [`flac.bindings.metadata.picture_is_legal`][45]

## An example

This is an example of how to use (a bit) the [metadata1](#metadata1) API with the [metadata](#metadata) API to iterate over the blocks of a FLAC file, append an Application block and modify the VorbisComment block. Is not a very complete example, but maybe it helps you a bit:

```javascript
const flapa = require('./index'); //You must use here require('flac-bindings'); This file is a test of mine
const fs = require('fs');
const Buffer = require('buffer').Buffer;

(cbk => {
    //Copy the original, only because this is a test, I don't really want to modify the file
    let rs = fs.createReadStream('original-file.flac');
    rs.pipe(fs.createWriteStream('test.flac'));
    rs.on('end', cbk);
})(() => {
    //When it is done copying, it will call this block of code
    let it = flapa.bindings.metadata1.new();
    flapa.bindings.metadata1.init(it, "test.flac", false, false);
    console.log(flapa.bindings.metadata1.SimpleIteratorStatusString[flapa.bindings.metadata1.status(it)]);

    do {
        console.log(flapa.bindings.format.MetadataTypeString[flapa.bindings.metadata1.get_block_type(it)]);
        console.log(require('util').inspect(flapa.bindings.metadata1.get_block(it)));
        console.log("");
    } while(flapa.bindings.metadata1.next(it));

    flapa.bindings.metadata1.prev(it);
    let obj = flapa.bindings.metadata.new(flapa.bindings.format.MetadataType.APPLICATION);
    console.log(obj);
    flapa.bindings.metadata.application_set_data(obj, Buffer.alloc(16, 0xAF));
    flapa.bindings.metadata1.insert_block_after(it, obj, true);
    flapa.bindings.metadata.delete(obj);

    flapa.bindings.metadata1.prev(it);
    flapa.bindings.metadata1.prev(it);

    obj = flapa.bindings.metadata1.get_block(it);
    console.log(flapa.bindings.metadata.vorbiscomment_insert_comment(obj, obj.comments.length - 1, "DESCRIPTION=Maqui note"));
    console.log(flapa.bindings.metadata1.set_block(it, obj, true));
    console.log(obj); //You will notice here that the modifications to the block are visible in the console.log :)
    flapa.bindings.metadata.delete(obj);

    flapa.bindings.metadata1.delete(it);
});
```

  [1]: https://xiph.org/flac/api/group__flac__metadata.html
  [2]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata1#number-statusbuffer-iterator
  [3]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gaba8daf276fd7da863a2522ac050125fd
  [4]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-string-metadatatypestring
  [5]: https://xiph.org/flac/api/group__flac__metadata__level2.html#ga46bf9cf7d426078101b9297ba80bb835
  [6]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata2#number-chain_statusbuffer-chain
  [7]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#mappings-c--javascript
  [8]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-number-metadatatype
  [9]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_resize_pointsbuffer-metadata-number-newsize
  [10]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_set_pointbuffer-metadata-number-pos-object-point
  [11]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_insert_pointbuffer-metadata-number-pos-object-point
  [12]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_delete_pointbuffer-metadata-number-pos
  [13]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_is_legalbuffer-metadata
  [14]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_template_append_placeholdersbuffer-metadata-number-num
  [15]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_template_append_pointbuffer-metadata-number-samplepoint
  [16]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_template_append_pointsbuffer-metadata-arraynumber-samplepoints
  [17]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_template_append_spaced_pointsbuffer-metadata-number-num-number-totalsamples
  [18]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_template_append_spaced_points_by_samplesbuffer-metadata-number-num-number-totalsamples
  [19]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-seektable_template_sortbuffer-metadata-boolean-compact
  [20]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-vorbiscomment_set_vendor_stringbuffer-metadata-string-vendorstring
  [21]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-vorbiscomment_resize_commentsbuffer-metadata-number-newsize
  [22]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-vorbiscomment_set_commentbuffer-metadata-number-pos-string-comment
  [23]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-vorbiscomment_insert_commentbuffer-metadata-number-pos-string-comment
  [24]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-vorbiscomment_append_commentbuffer-metadata-string-comment
  [25]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-vorbiscomment_replace_commentbuffer-metadata-string-comment-boolean-all
  [26]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-vorbiscomment_delete_commentbuffer-metadata-number-pos
  [27]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#number-vorbiscomment_find_entry_frombuffer-metadata-number-offset-string-name
  [28]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#number-vorbiscomment_remove_entry_matchingbuffer-metadata-string-name
  [29]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#number-vorbiscomment_remove_entries_matchingbuffer-metadata-string-name
  [30]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_resize_tracksbuffer-metadata-number-newtracksize
  [31]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_set_trackbuffer-metadata-number-trackpos-object-track
  [32]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_insert_trackbuffer-metadata-number-trackpos-object-track
  [33]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_insert_blank_trackbuffer-metadata-number-trackpos
  [34]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_delete_trackbuffer-metadata-number-trackpos
  [35]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_track_resize_indicesbuffer-metadata-number-pos-number-newnum
  [36]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_track_insert_indexbuffer-metadata-number-trackpos-number-indexpos-number-offset-number-number
  [37]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_track_insert_blank_indexbuffer-metadata-number-trackpos-number-indexpos
  [38]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-cuesheet_track_delete_indexbuffer-metadata-number-trackpos-number-indexpos
  [39]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#object-cuesheet_track_new
  [40]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#object-cuesheet_track_clonebuffer-cuesheettrack
  [41]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-or-string-cuesheet_is_legalbuffer-metadata-number-trackpos
  [42]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-picture_set_mime_typebuffer-metadata-string-mimetype
  [43]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-picture_set_descriptionbuffer-metadata-string-description
  [44]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-picture_set_databuffer-metadata-buffer-data
  [45]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata#boolean-or-string-picture_is_legalbuffer-metadata