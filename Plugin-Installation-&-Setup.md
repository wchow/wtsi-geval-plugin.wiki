Welcome to the wtsi-geval-plugin wiki!

## Background
The current notes relates to the use of _gEVAL e73_ and _Ensembl code release/73_.

**Important Note:** Databases used are not backward compatible. Ensembl database release/66 will not work with 73.

This page houses the web plugin used for the gEVAL Browser.  The code requires ensembl webcode e73 and the associated web software requirements installed.  It also includes the ensembl e73 core and compara code set.  The browser interacts with a mysql database for content and control.  The resulting browser will mirror to the public [gEVAL website](http://geval.sanger.ac.uk). 

## Contents
## Getting Started

A lot of the setup/installation follows that of the [ensembl-webcode installation](http://www.ensembl.org/info/docs/webcode/mirror/configure.html) so this is definitely a good resource if things don't work out.

### Hardware Requirements

gEVAL uses the Ensembl infrastructure and like Ensembl is written in Perl.  

>Please use the suggested hardware requirements as per the [Ensembl page](http://www.ensembl.org/info/docs/webcode/mirror/requirements.html).

### Software Installation

#### A. Non-Ensembl Software

* [Git](http://www.ensembl.org/info/docs/webcode/mirror/install/non-ensembl-code.html#git) - versioning system for downloading Ensembl code (recommended)
* [Perl](http://www.ensembl.org/info/docs/webcode/mirror/install/non-ensembl-code.html#perl) - Open source scripting language
* [Apache and mod_perl](http://www.ensembl.org/info/docs/webcode/mirror/install/non-ensembl-code.html#apache) - Open source web server
* [MySQL](http://www.ensembl.org/info/docs/webcode/mirror/install/non-ensembl-code.html#mysql) - Open source database server

*A list of Perl modules which can be downloaded via CPAN*

Please see this [page](http://www.ensembl.org/info/docs/webcode/mirror/install/non-ensembl-code.html#Perlmodules) for more information with the above software set and modules.

Another good resource for set up of the above [LAMP stack](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) (substitute P with Perl instead of PHP ;-) )

#### B. Ensembl Core, Compara & Web

> Since e75 the Ensembl team(s) have collated all their code into one central git repository https://github.com/Ensembl

Choose a location which will be there server root directory ie /gevalbrowser

**(1)** First git clone the appropriate **e73** ensembl webcode set.  This will create the ensembl-webcode directory.
```
  cd /gevalbrowser
  git clone -b release/73 https://github.com/Ensembl/ensembl-webcode.git
  cd ensembl-webcode
```

**(2)** next go into the ensembl-webcode directory as above and clone the rest of the code.

```
  git clone -b release/73 https://github.com/Ensembl/ensembl.git
  git clone -b release/73 https://github.com/Ensembl/ensembl-compara.git
  git clone -b release/73 https://github.com/Ensembl/ensembl-tools.git
  git clone -b release/73 https://github.com/Ensembl/public-plugins.git
  git clone -b release/73 https://github.com/Ensembl/ensembl-draw.git
  git clone -b release/73 https://github.com/Ensembl/ensembl-external.git
  git clone -b release/73 https://github.com/Ensembl/ensembl-funcgen.git
  git clone -b release/73 https://github.com/Ensembl/ensembl-orm.git
  git clone -b release/73 https://github.com/Ensembl/ensembl-variation.git
```

#### C. gEVAL plugin

Clone the gEVAL plugin under this github page
```
git clone https://github.com/wchow/wtsi-geval-plugin.git
```

## Setup

** Important Note: The webcode setup is interrupted by the database setup, not necessary, but it would be nice to let the website know where the data is coming from.**

### A. mySQL Database setup.

> This assumes you have mySQL running, with the necessary access. Refer back to Non-Ensembl software section.

The webcode requires two databases for session control and ensembl specific information, with the former being the most important, and the latter just being there for consistency.

Download the following sql files, gunzip and load.

* [ensembl_accounts](ftp://ftp.ensembl.org/pub/release-73/mysql/ensembl_accounts/ensembl_accounts.sql.gz)
* [ensembl_website](ftp://ftp.ensembl.org/pub/release-73/mysql/ensembl_website_73/ensembl_website_73.sql.gz)

```
  mysql -e "CREATE DATABASE geval_accounts"
  mysql -e "CREATE DATABASE geval_website"
  mysql geval_accounts < ensembl_accounts.sql
  mysql geval_website < ensembl_website_73.sql
```
The above assumes, you have mysql root access, otherwise substitute with -h,-u,-p,-P requirements.

#### Loading in gEVAL database

You can download copies of the gEVAL databases as per this [page](/wchow/wtsi-geval-plugin/wiki/gEVAL-Data). These can then be loaded into your mySQL instance.

### B. Webcode Setup

**(1)** Initial Directory configuration
```
  mkdir logs
  mkdir conf/packed
  mkdir htdocs/minified  
  chmod 777 logs
  chmod 777 conf
  chmod 777 htdocs/minified (if exist)
```

> You should now have this directory structure
```
  cbuild
  conf
  ctrl_scripts
  ensembl
  ensembl-compara
  ensembl-draw
  ensembl-external
  ensembl-funcgen
  ensembl-orm
  ensembl-tools
  ensembl-variation
  gEVAL_plugin
  htdocs
  logs
  modules
  perl
  public-plugins
  tmp
  utils
  -19 items.
```

**(2)** Copy the plugins.pm file to point the code to the geval plugin. 

```
  cp gEVAL_plugin/gEVAL_webcode/conf_generic/Plugins.pm conf
```

**(3)** Edit the configuration files

**IMPORTANT NOTE:** this is with the assumption that you have your mysql instance set up and have loaded in a gEVAL database as per mySQL database setup**

> conf_generic/ contains sample files for you to edit
> Read the documentation for more specific details for editing these files (SiteDefs.pm, *ini)

**IMPORTANT NOTE 2** When you are ready to edit new SiteDefs.pm and ini files. In the same directory as conf_generic create a conf directory and copy the files (README in conf_generic explains a bit more) ie:

```
cd gEVAL_plugin/gEVAL_webcode/
mkdir conf
cp -r conf_generic/* conf
```
Edit the file(s) below in the new conf directory.

##### SiteDefs.pm

The SiteDefs.pm configures the site wide environment variables needed for the gEVAL web instance.  This also includes the list of the chosen species/assembly that will be hosted by the site.

To configure SiteDefs.pm add the appropriate information to SiteDefs.pm as per this [page](https://github.com/wchow/wtsi-geval-plugin/wiki/Configuring-SiteDefs.pm).

##### ini Files

There are 2 static ini files that need to be edited and any new gEVAL assembly will also need a new ini file.  The two static ini files are:

* DEFAULTS.ini - Configures the site specific connections and look.
* MULTI.ini - Used to configure primarily compara (if used).

<species>.ini is needed wherever a species/assembly is added in SiteDefs.pm.  <species> is the name of the species_alias added in SiteDefs.pm which should correspond to the species.url in the meta table of the respective database.  For example:

```
  $SiteDefs::__species_aliases{ 'Human_GRCh38' }   = [qw( Human human homo_sapien Human_GRCh38 )];
```
The ini file that would be needed is _Human_GRCh38.ini_.

Please see this [page](https://github.com/wchow/wtsi-geval-plugin/wiki/Configuring-ini-Files) for configuring DEFAULTS.ini, MULTI.ini and <species>.ini file.

**(4)** Load in extra environment configurations

The webcode also needs to know where the underlying perl/site_perl code is. It is best to either add this to your perl environment variables or to create a file to source from:

for example (in bash):
```
export PERL5LIB=/localsw/lib/perl5/site_perl/5.14.2/x86_64-linux-thread-multi:/localsw/lib/perl5/site_perl/5.14.2:/localsw/lib/perl5/5.14.2/x86_64-linux-thread-multi:/localsw/lib/perl5/5.14.2
```
Change to where your code is.

Then each time you want to start/restart the server you can just type "source <FILE>".

## Start/Stop/Restart Server

Go back to main directory:

```
cd /ensemblweb/user/project/ensembl-website
ctrl_script/start_server
```

Wait long time to build the initial packed files of the databases.

Other useful controls

```
ctrl_script/stop_server
ctrl-script/restart-server [-r]
```

[-r] option automatically removes the config.packed cache file in conf/

Rule of Thumb: If you have database changes, remove the conf/packed/species.packed cache files, otherwise usually a ctrl_script/restart_server -r will do the job.

The server information including the host/address is displayed with a start/restart of the instance.
