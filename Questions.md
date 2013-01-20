### Identifiers

Why does CarrierWave write the identifier before storing the file?
Would it be better to store the file and receive back an identifier,
then write it?  Think: coat check ticket; give coat, get a claim number.
NOTE: I could fix this with my own uploader, but I'm "re-using"
`lib/carrierwave/orm/active_record.rb`.

https://github.com/jnicklas/carrierwave/blob/master/lib/carrierwave/orm/activerecord.rb#L29 


