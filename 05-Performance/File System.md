Items must be considered for file system performance:
- block size (default 4k)
- fragmentation
- journaling
	- deals with metadata
	- data blocks

View filesystem features for ext4:

```sh
dumpe2fs /dev/sdb1
# Filesystem features:      has_journal
```

has_journal is a flag that enable journaling of the filesystem, which first writes to the journal then commit to disk.

Disabling journal:

```sh
tune2fs -O ^has_journal /dev/sdb1
```

Fragmentation utilities for ext4:

```sh
e4defrag
```

For XFS filesystem, it does not have as much as Ext4 utilities for performance.

If you got a mount that is shared and heavily used, make its own mount and turn off its journaling:

```sh
mount -o data=writeback /dev/sdb2 /share 
```