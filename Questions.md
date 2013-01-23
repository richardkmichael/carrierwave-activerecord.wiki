### Identifiers

Why does CarrierWave write the identifier before storing the file?
Would it be better to store the file and receive back an identifier,
then write it?  Think: coat check ticket; give coat, get a claim number.
NOTE: I could fix this with my own uploader, but I'm "re-using"
`lib/carrierwave/orm/active_record.rb`.

https://github.com/jnicklas/carrierwave/blob/master/lib/carrierwave/orm/activerecord.rb#L29 

### Engines

Why does a CarrierWave storage engine have a file which responds to
`#write()`, accepting a file (path); but responds to `#read()` with
data?

Why does `#write()` take a SanitizedFile, but `#read()` return a custom
engine specific file class; on which it expects to call `#read()`?

### Uploaders

Why proxy `url()`, but not `filename()` (it comes from `store.rb`), and
must be overridden in the uploader (meaning, we need a custom uploader).
Actually: Passing through the cache sets `@filename` on the uploader,
see `cache.rb#125`, because a SanitizedFile is created, whose `filename`
method checks for `respond_to? :original_filename` on the `@file`.

If you want to read the uploader (serialization) column, use
<model>.read_uploader(<column_name>), e.g.
`article.read_uploader(uploader.mounted_as)`.

Change `Store#filename` to proxy to `file.filename`.  Move it to Proxy?
However, the Url module also contains `file.respond_to? :foo` tests.

### SanitizedFile

Why doesn't SanitizedFile#original_filename (L23) set the
@original_filename, it checks for "respond_to?" on the contained File
object.  Also, if it's going to return a value, it should set the
ivar.  The private method `file=` sets `@original_filename`.

`attr_accessor :file`, but the setter `file=` is private; so why not
`attr_reader :file`?

The initializer assigns to the [private] setter, `self.file = file`, not
the ivar.  The ivar is set by the setter.

Use `HashWithIndifferenceAccess` in the private setter `file=`.  Take
care with colliding keys, e.g. what if it has keys `'tempfile'` and
`:tempfile`.
