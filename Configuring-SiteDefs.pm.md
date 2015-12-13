# Summary
SiteDefs.pm is used to configure the web instance of gEVAL including what species/assemblies to display on the site.

## Configuring SiteDefs.pm

```
sub update_conf {
  $SiteDefs::ENSEMBL_PORT                   = 18000;
  $SiteDefs::ENSEMBL_PROXY_PORT             = undef; 
  $SiteDefs::ENSEMBL_SERVERNAME             = undef;
  $SiteDefs::ENSEMBL_STATIC_SERVER          = '';
  $SiteDefs::ENSEMBL_MIRRORS                = undef;
```
* ENSEMBL_PORT - your choosing.
* ENSEMBL_PROXY_PORT - optional.
* ENSEMBL_SERVERNAME - an alternate domain name, optional.
* ENSEMBL_STATIC_SERVER - optional.
* ENSEMBL_MIRRORS - optional.

```
  $SiteDefs::APACHE_DIR                     = '/localsw';
  $SiteDefs::SAMTOOLS_DIR                   = '/localsw/bin/samtools-0.1.18';
  $SiteDefs::BIOPERL_DIR                    = '/localsw/cvs/bioperl-live/';
  $SiteDefs::MINI_BIOPERL_161_DIR           = '/localsw/cvs/mini-bioperl-161/';
  $SiteDefs::ENSEMBL_PRIVATE_AUTH           = '/localsw/etc/privateauth';
  $SiteDefs::DATAFILE_BASE_PATH             = '';
  $SiteDefs::APACHE_BIN                     = '/localsw/bin/httpd';
```
Add locations for the appropriate software.  Aside from APACHE_DIR, APACHE_BIN and BIOPERL_DIR the rest are optional.

```
  $SiteDefs::ENSEMBL_USERDB_NAME            = 'gEVAL ACCOUNTS DATABASE';
  $SiteDefs::ENSEMBL_USERDB_USER            = 'USER';
  $SiteDefs::ENSEMBL_USERDB_HOST            = 'HOST';
  $SiteDefs::ENSEMBL_USERDB_PORT            = 'PORT';
  $SiteDefs::ENSEMBL_USERDB_PASS            = 'PASSWORD';
  $SiteDefs::ENSEMBL_HELPDESK_EMAIL         = 'YOUR-EMAIL';
  $SiteDefs::ENSEMBL_NOREPLY_EMAIL          = 'YOUR-OTHER-EMAIL';

  $SiteDefs::SOAP_PROXY                     = 'IF YOU USE PROXY';
  $SiteDefs::SAMTOOLS_HTTP_PROXY            = 'IF YOU USE PROXY';
```
The USERDB section refers to the gEVAL_accounts database that was added in the mySQL section of the installation guide.  ENSEMBL_HELPDESK_EMAIL and ENSEMBL_NOREPLY_EMAIL can be pointed to any email for correspondence.  PROXY sections are optional, otherwise can be removed.

```
  $SiteDefs::ENSEMBL_FAVOURITE_SPECIES  = [XXXXXXX]; # Default species
```
The FAVOURITE_SPECIES can be configured to display a selection of assemblies/species in the popular/favorite/commonly used section(s).

#### Species/assemblies to add to gEVAL
```
  $SiteDefs::__species_aliases{ 'XXXXXX' }   = [qw( ALIAS [optional] )];
```
The species_aliases section is where the individual species assemblies/databases can be added.
* "XXXXXX" -> species alias or the same as the species.url value in the meta table of the database.
* "ALIAS" -> optional alias that is used by the webcode.  eg) alias of "Homo_sapien" can be pointed to Human_GRCh38.

**example)**

> $SiteDefs::__species_aliases{'Human_GRCh38'}   = [qw(Human GRCh38 Homo_sapiens)]

* _geval.sanger.ac.uk/Human_ or 
* _geval.sanger.ac.uk/GRCh38_ 

will redirect to _geval.sanger.ac.uk/Human_GRCh38_.