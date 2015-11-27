## A table per model/uploader
A fork has implemented one storage table per model/uploader.  This is a good idea for at least several reasons:
  1. CanCan permissions (their use-case)
  2. Database flexibility:
    * performance: `TABLESPACE` for big files on fast (SSD) storage
    * isolation eases manipulation: dump one table to dump all files for a given model
    * ...?

Considerations:
  1. Migrating from the current single table configuration?
    * Provide a `configure.single_table = ...` option
    * Provide a migration to split the single table to new tables and copy; a big table will be slow to migrate if doing this in Ruby-land.

## Dependency updates
  1. Target Carrierwave master: multi-file upload, investigate other possible improvements
  2. Target Rails/ActiveRecord 5; afterward see if Rails/ActiveRecord 4 is sufficient

## Test coverage

## Configuration hints
Provide a configuration hints for speedy retrieval outside the Rails/Ruby stack; e.g., connect nginx to Postgres directly to retrieve and send the file.