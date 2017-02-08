## First, selecting the API

There's three types of metadata to manipulate metadata on flacs files with the FLAC API:

 - [metadata0](#metadata0)
 - [metadata1](#metadata1)
 - [metadata2](#metadata2)

And then, common to all, the [metadata](#metadata) API that manipulates the objects itself, not the files.

**What offers the metadata0 API?** It's an easy way to only access to the StreamInfo, VorbisComment, CueSheet and Pictures metadata blocks.

**What offers the metadata1 API?** It's the easy way to read and write all metadata blocks from a file using an Iterator. Is quite efficient and uses less memory than _metadata2_ but is slow.

**What offers the metadata2 API?** A complete way to read and write all metadata blocks from a file using an Iterator. Reads all blocks into memory and operates in memory until save. Is faster than level 1 doing operations.

[See this link for a more precise information about the three APIs][1]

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

 > **Note** Is a good practice to check whether this functions return true. That means everything is okay. If something goes wrong you can use [flac.bindings.metadata1.status()][2] to know what happend.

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
flac.bindings.metadata1.set_block(it, newBlock, true); //Replaces the current block (at which the iterator points)
flac.bindings.metadata1.insert_block_after(it, newBlock, true); //Inserts the now block after the current one, then the iterator will point to the inserted block
```


Easy as that. **Remember** that you must free (_delete_) the blocks using the [metadata](#metadata) API, the bindings nor flac API will do it for you :(

Last thing is how to delete a block:

```javascript
flac.bindings.metadata1.delete_block(it, true); //Deletes the current block (at which the iterator points). You cannot delete STREAMINFO blocks.
```

This replaces the current block into a PADDING block (because of that `true` at the end). If you pass a `false`, the block will be deleted and will rewrite all the flac file.

Oh, I nearly forget that, you **must** delete the iterator too, when you don't need it anymore:

```javascript
flac.bindings.metadata1.delete(it);
it = null;
```

And thats all for the Metadata1 API.

## Metadata2

In process...

## Metadata

Also in proces...


  [1]: https://xiph.org/flac/api/group__flac__metadata.html
  [2]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.metadata1#number-statusbuffer-iterator
  [3]: https://xiph.org/flac/api/group__flac__metadata__level1.html#gaba8daf276fd7da863a2522ac050125fd
  [4]: https://github.com/melchor629/node-flac-bindings/wiki/bindings.format#get-string-metadatatypestring