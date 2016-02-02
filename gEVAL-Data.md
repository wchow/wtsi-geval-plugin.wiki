## gEVAL Data

Currently the pipelines used to run the analyses for each assembly are in house.  We instead will be providing database dumps of key species for use to load into local instances of gEVAL.  If you like to request a specific dump that is not available here please contact us at geval-help@sanger.ac.uk

## gEVAL Databases

The location of the dumps are here:

> ftp://ngs.sanger.ac.uk/production/grit/gEVAL/sql/

1. download the compressed files (and checksum if needed)
2. gunzip the files.
3. in your mysql instance client:
`Create Database <DATABASE_NAME>`

4. load the file into the appropriate database via `mysqlimport` or

`mysql [host/usr/pwd/port parameters] <DATABASE_NAME>  < uncompressed.sql files.`
