# Summary

This page is a guide on configuring the necessary ini files in gEVAL.
Sample files are located in:

> conf_generic/ directory.

## DEFAULTS.ini

```
[general]

ENSEMBL_SITE_NAME       = gEVAL Browser
ENSEMBL_SITE_NAME_SHORT = gEVAL

DATABASE_HOST                  =         ;DB server hostname/IP address [add yours]
DATABASE_HOST_PORT             =         ;DB server TCP/IP port         [add yours]
DATABASE_DBUSER                =         ;DB read-only user             [add yours]
DATABASE_DBPASS                =         ;DB read-only password         [add yours]
DATABASE_WRITE_USER            =         ;DB write user                 [add yours]
DATABASE_WRITE_PASS            =         ;DB write password             [add yours]
```
Configure this section to the mySQL database that you have set up.

```
# for connecting to the blog, and setup the proxy for this.

ENSEMBL_BLOG_URL          = ; If you have a blog
ENSEMBL_BLOG_RSS          = ; and a blog RSS
ENSEMBL_BLOG_COUNT        = 10 # how many to show
ENSEMBL_WWW_PROXY         = 
ENSEMBL_SITETYPE          = gEVAL
```
There is functionality to link to a blog.  This is what is seen on the front page of the main gEVAL page.  This can be configured here, as well as any configuration if you're behind a proxy.

```
# added to prevent user added data formats, for gEVAL. you can add others.
UNSUPPORTED_FILE_FORMATS  = [bam vep_input datahub gbrowse]
```
These are some of the file formats currently disabled in gEVAL, but can be changed. 

```
[databases]
DATABASE_WEBSITE    =  ; mysql geval_website db name(geval_website db for website static information loaded in installation guide )
[DATABASE_WEBSITE]
HOST = ; mysql host for geval_website
PORT = ; mysql port for geval_website
```
This should be the same configuration as your main mySQL instance.

```
[ENSEMBL_STYLE]
GRAPHIC_TTF_PATH     = /localsw/fonts/ ; remember the trailing slash
```
This should point to the location where the MS truetype fonts are located (ie Times.ttf, arial.ttf etc.).  This may be in /usr/share/fonts.

The rest of the configuration is specifically for the look/colours of the site, and no need to be changed.

## MULTI.ini

```
[databases]
DATABASE_WEBSITE       = ; add your geval_website database
DATABASE_USERDATA      = ; add your geval_accounts database
DATABASE_COMPARA       = ; add your compara database
```
This is where to add the names of the appropriate databases.  geval_website and geval_accounts as per mySQL setup in the installation guide.  Compara database if appropriate.

```
[DATABASE_USERDATA]
HOST = ; add this if your host is dfferent for your ensembl_account
[DATABASE_COMPARA]
HOST= ; like above
PORT= ; like above
```
Add the database parameters here, HOST, PORT.  USER/PASS if necessary as well.


## SPECIES.ini where species is your species alias.

For every new species/assembly added into SiteDefs.ini, a new SPECIES.ini file needs to be created, where SPECIES is the alias, or found in the database meta table under species.url.

example:
```
  $SiteDefs::__species_aliases{ 'Human_GRCh38' }   = [qw( Human human homo_sapien Human_GRCh38 )];
```
The ini file that would be needed is _Human_GRCh38.ini_.

Using the sample species.ini sample file as a guide, configure the bits below:

```
# Assembly info
ENSEMBL_CHROMOSOMES     = [ ADD YOUR TOP LEVELS TO SHOW in KARYOTYPE]
SPECIES_PRODUCTION_NAME = ; this should be equivalent to the production name as in the database meta table.
```
ENSEMBL_CHROMOSOMES defines what to draw in the karyotype window.  As the coord_system of chromosome is usually toplevel, adding this, will draw the chromosomes, and appear in either the search results karyotype view or the chromosome karyotype view.  Note when the error pertaining to can not connect to database, pops up in gEVAL, there is a strong likelihood that an item in this variable is not available.  For example _ENSEMBL_CHROMOSOMES = [1 2 3 4]_ but chromosome _4_ doesn't exist.

```
[databases]
DATABASE_CORE           = ; DATABASE NAME
```
This is where you place the name of the database pertaining to the specie/assembly.

```
[DATABASE_CORE]
HOST= ; if your db is not on the same host as default, add host/port/user etc here.
PASS= ;
PORT= ;
``` 
The above parameters is completely optional.  Its there if the database is hosted on another machine from the default setting set in DEFAULTS.ini.  Otherwise just remove it completely.

```
# Below is to add the sample that is show on the landing page.
[SAMPLE_DATA]
LOCATION_TEXT     = MINI_TPF:1-10000 
```
This is for use in the landing pages.  The LOCATION_TEXT example is the sample search item seen under the search bar.