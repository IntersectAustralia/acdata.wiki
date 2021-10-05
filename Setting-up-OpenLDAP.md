ACData uses LDAP for authentication. For local development, you need an instance of OpenLDAP running on your computer so that ACData can use it for authentication.

## CentOS/RedHat Distributions

```
$ sudo yum install openldap-servers openldap-clients
```
Then follow the editing instructions

## Ubuntu 8 onwards (the cn=config Easy Way!)
Make sure you have the bdb (Berkeley DB Util and DB Dev - user Synaptic Package Manager to find them or for Mac see below) development package installed. (libdb-dev, db*-util)

The LDAP server needs to be bootstrapped with a minimal amount of information, namely an organisation which acts as a root node for the database and an admin. Ubuntu now includes scripts to configure the admin password when slapd is installed through apt-get. The organisation domain component is obtained from the `/etc/hosts` file. Open this file up in a text editor and change the initial lines so they look like the following (you can change it back immediately after installing slapd):

```
127.0.0.1	localhost
127.0.1.1	ubuntu.localhost	ubuntu
```

Then run:

```
$ sudo apt-get install slapd ldap-utils
```

When prompted for a password, enter `Pass.123`

That's it! 

If you're still unable to pass through db:setup, type the following command to enter new server configuration details:
```
sudo dpkg-reconfigure slapd
```
Then reset the values at each prompt to reflect the following:
```
omit server config? NO
domain => localhost
organization => unsw
administrator password: Pass.123
administrator password: Pass.123
backend => BDB
remove database on purge ? YES
move old database? YES
allow LPADv2? NO
```
And try db:setup again

## OS X using Homebrew

If you use the [Homebrew](http://mxcl.github.com/homebrew/) package manager, you can install both OpenLDAP and BerkeleyDB with the following command:

```
brew install berkeley-db@4 openldap
```

## Ubuntu/Debian Distributions and OS X Manual Method

Make sure you have the bdb (Berkeley DB Util and DB Dev - user Synaptic Package Manager to find them or for Mac see below) development package installed. (libdb-dev, db*-util)
If you need to install them, here are some handy instructions: http://www.linuxfromscratch.org/blfs/view/svn/server/db.html

Download the latest [OpenLDAP release](http://www.openldap.org/software/download/)

```
$ tar zxf openldap-x.x.x.tgz
$ cd openldap-x.x.x
$ ./configure
$ make depend
$ make
$ sudo make install
```

## Configuration Files

```
$ slappasswd
```

`slappasswd` is the OpenLDAP password utility. Follow the prompts, copy the generated password string.

Edit the configuration file

**CentOS/Redhat: `/etc/openldap/slapd.conf`**
```
# cp /usr/share/openldap-servers/slapd.conf.obsolete /etc/openldap/slapd.conf
```

Ensure `slapd.d` doesn't exist in `/etc/openldap` directory. (e.g. ` mv /etc/openldap/slapd.d ~/temp`)

**Ubuntu/Mac OS X: `/usr/local/etc/openldap/slapd.conf`**

(on Mac/Ubuntu you _may_ need to copy `slapd.conf.example` into `slapd.conf`)

* change `suffix` to fit your organisation (eg `dc=localhost`)
* change `rootdn` to reflect the change you made to `suffix` (e.g `cn=admin,dc=localhost`)
* change the `rootpw` to be the encrypted string generated above

make sure you have these schema loaded:
```
include   /usr/local/etc/openldap/schema/core.schema
include   /usr/local/etc/openldap/schema/cosine.schema
include   /usr/local/etc/openldap/schema/nis.schema
include   /usr/local/etc/openldap/schema/inetorgperson.schema
```

Copy the config file to the required location:

```
sudo cp -v /usr/local/etc/openldap/slapd.conf /etc/openldap
```

Copy the file `/etc/openldap/DB_CONFIG.example` and put it into `/var/lib/ldap` as `DB_CONFIG`.
Before copying, make sure the folder is created.
```
# sudo mkdir -vp /var/lib/ldap
# sudo cp -v /usr/share/openldap-servers/DB_CONFIG.example /var/lib/ldap/DB_CONFIG
```

## Start the LDAP server

**Redhat-based Linux:**
```
$ sudo service slapd start
```

Ensure `slapd` service starts even after server reboot

```
$ sudo chkconfig --level 345 slapd on
```

**Ubuntu**
```
sudo /usr/local/libexec/slapd
```

**macOSX**
```
sudo /usr/libexec/slapd
```

## Installing Berkeley DB on OS X

Download from [[http://download.oracle.com/berkeley-db/db-4.8.30.tar.gz]] and unpack, then run the following commands:


```shell
cd db-4.8.30/build_unix/
../dist/configure LDFLAGS='-arch x86_64 -arch i386' CFLAGS='-arch x86_64 -arch i386'
make
sudo make install

check that its worked using:
/usr/local/BerkeleyDB.4.8/bin/db_archive -V

set some flags:
CPPFLAGS="-I/usr/local/BerkeleyDB.4.8/include"
export CPPFLAGS
LDFLAGS="-L/usr/local/lib -L/usr/local/BerkeleyDB.4.8/lib -R/usr/local/BerkeleyDB.4.8/lib"
export LDFLAGS
LD_LIBRARY_PATH="/usr/local/BerkeleyDB.4.8/lib"
export LD_LIBRARY_PATH

then run the open ldap steps as per the above instructions
```

## Testing

Make sure rake,populate,faker get ready.

```
gem install populator
```
```
gem install faker
```

Using `rake db:populate` will build a up the necessary directory structure in your local LDAP instance for development.

Then you can do a test query:

```shell
ldapsearch -D 'cn=admin,dc=localhost' -W -x -b 'o=unsw,dc=localhost'
```
