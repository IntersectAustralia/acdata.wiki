This application has been successfully deployed using the following environment:

* RedHat Enterprise Linux 5.2 (CentOS 6.x was used for development and QA environments)
* PostgreSQL 8.4
* Apache 2.2.x

This guide assumes you are using a functionally similar setup.

# Server Installation

## Assumed Server Preparation

You have installed:

* RHEL5/CentOS 6 or later with the standard "Server" packages.
* the [EPEL](http://fedoraproject.org/wiki/EPEL) yum repository.
* Postfix (or equivalent MTA), or else have an SMTP server that will accept connections from this server.

Disable selinux, unless you are willing to add all the policy allow rules for the application. The list of rules is not covered here. Use a tool like [audit2allow](http://wiki.centos.org/HowTos/SELinux) to obtain this once you have set up the application.

The firewall should allow incoming traffic to http (80) and https (443) ports.

You should have TLS certificates and have installed them on the server.

## Server Set Up

Create a user for the application to run as, e.g.

<code>root@host $ useradd acdata</code>

You will need to give this user [sudo](http://wiki.centos.org/TipsAndTricks/BecomingRoot) access to cp, mkdir, chown, chmod and /sbin/service. E.g. use visudo to add the following to the sudoers file:

<pre>
acdata  ALL = /bin/mkdir, /bin/cp, /bin/chmod, /bin/chown, /bin/mkdir, /sbin/service
</pre>

(You'll obviously need to set a password for the acdata user).

Also enable yourself to ssh into the server as this user by adding your public key to this user's <tt>.ssh/authorized_keys</tt> file.

Install the following RPMs:

<pre>
yum install gcc gcc-c++ patch readline readline-devel zlib zlib-devel libyaml-devel libffi-devel gd unzip \
openssl openssl-devel make bzip2 autoconf automake libtool bison httpd httpd-devel apr-devel apr-util-devel \
mod_ssl mod_xsendfile ntp postgresql postgresql-libs postgresql-server postgresql-devel 
</pre>

<pre>
yum install curl curl-devel openssl openssl-devel tzdata libxml2 libxml2-devel libxslt libxslt-devel sqlite-devel git
</pre>

**If your system doesn't have a cron daemon installed** by default, you'll need one. Try <tt>cronie</tt> for CentOS 6 or greater.

Initialise the PostgreSQL server if it hasn't been done previously, i.e.

<code>
root@host $ service postgresql initdb
</code>

While not necessary, we highly recommend you install the [Ruby Version Manager](https://rvm.io/) (rvm). It enables you to install specific versions of Ruby and Rubygems without affecting the system version of Ruby.

*As the user you created* (e.g. acdata, not root), install rvm:

<pre>
acdata@host $ curl -L get.rvm.io | bash -s stable
acdata@host $ source ~/.rvm/scripts/rvm
</pre>

Install Ruby. The web application was built against 1.9.3-p194. While it will probably will work with later versions, you would need to regression test it to be certain. Even minor version number changes in Ruby can break some compatibility.

<pre>
acdata@host $ rvm install ruby-1.9.3-p194
acdata@host $ rvm use ruby-1.9.3-p194
</pre>

Create a gemset, and then install bundler and passenger

<pre>
acdata@host $ rvm use @acdata --create
acdata@host $ gem install bundler -v 1.0.20
acdata@host $ gem install passenger
acdata@host $ passenger-install-apache2-module
</pre>

Take note of the Apache configuration directives issued by Passenger. E.g.

<pre>
LoadModule passenger_module /home/acdata/.rvm/gems/ruby-1.9.3-p194@acdata/gems/passenger-3.0.12/ext/apache2/mod_passenger.so
PassengerRoot /home/acdata/.rvm/gems/ruby-1.9.3-p194@acdata/gems/passenger-3.0.12
PassengerRuby /home/acdata/.rvm/wrappers/ruby-1.9.3-p194@acdata/ruby
</pre>

*Don't cut and paste the above.*

The paths to passenger in particular will be used when updating the Apache configuration for the web application.

Create the directories that you will use to store the data files (you'll put these path into your configuration file in later steps).

## Create Required Directories

You'll need a place that the user you created (e.g. acdata) can write files to. For example if the volume that <tt>/home</tt> is mounted on has sufficient space, you can create these under <tt>/home/acdata/data</tt>

You need a directory for project data, rda (RIF-CS) records, and MemRE exports. E.g.

<pre>
acdata@host $ pwd
/home/acdata
acdata@host $ mkdir -p data/projects data/rda data/memre code_base tmp
</pre>

Take note of these paths as you will need to put them in a configuration file later.

## Database Setup
Start the database and ensure it starts automatically on server (re)start.

<pre>
root@host $ service postgresql start
root@host $ chkconfig --level 345 postgresql on
</pre>

Create a role to be used to access the database. You'll need to be the postgres user. The default role in the web application's configuration file is "acdata". 

<pre>
root@host $ su - postgres
postgres@host $ createuser -U postgres -P acdata
Enter password for new role: [password]
Enter it again: [password]
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) y
Shall the new role be allowed to create more new roles? (y/n) n
</pre>

Configure PostgreSQL to allow local connections via password.

Edit <tt>/var/lib/pgsql/data/pg_hba.conf</tt> changing the local and host authentication from "trust" (or "ident") to "password" as below:

<pre>
# "local" is for Unix domain socket connections only
local   all         all                               password
# IPv4 local connections:
host    all         all         127.0.0.1/32          password
# IPv6 local connections:
host    all         all         ::1/128               password
</pre>

Then restart PostgreSQL
<pre>
root@host $ service postgresql restart
</pre>


# Codebase Preparation

## Get latest code version from github
<pre>
acdata@host $ cd
acdata@host $ cd code_base
acdata@host code_base $ wget https://github.com/IntersectAustralia/acdata/archive/master.zip -O master.zip
acdata@host code_base $ unzip master.zip
</pre>

Copy of the code is now in : code_base/acdata-master
## Install all dependencies 
<pre>
acdata@host $ cd
acdata@host $ cd code_base/acdata-master
acdata@host $ bundle install
</pre>
## Edit Configuration

You will need to edit a number of files before you can deploy. 

You will be editing

* Rails application configuration - data paths and email addresses
* User management emails (Devise)
* Deployment configuration (Capistrano)
* Database configuration
* Apache configuration
* Authentication System Configuration (LDAP)
* Initial users

### Application Configuration Files

Edit <tt>config/acdata_config.yml</tt> and set the following:

* account_request_user_status_email_sender
* account_request_admin_notification_sender
* ands_publishable_moderator_notification_sender
* slide_scanning_request_notification_sender
* slide_scanning_request_admin_email
* files_root
* rda_files_root
* memre_files_root
* deploy_config_root

<tt>files_root</tt>, <tt>rda_files_root</tt> and <tt>memre_files_root</tt> are the full paths of the directories you created in the _Create Required Directories_ step earlier. 

<tt>deploy_config_root</tt> is the directory where a template configuration file will be installed (and later referenced) that holds sensitive configuration items (like username/password values for external systems that ACData integrates with). This configuration file is detailed in the Post Installation section below. The value of this item should probably be the home directory of the user you created (e.g. /home/acdata).

Edit <tt>config/environments/production.rb</tt> to set the base URL used in links in email sent:

<pre>
config.action_mailer.default_url_options = { :host => 'HOSTNAME' }
</pre>

If you're using development, staging and qa environments, then you can edit those files as well.

### User Management System Emails

In <tt>config/initializers/devise.rb</tt> edit the line for the sender email address:

<code>
config.mailer_sender = "changeme@HOSTNAME"
</code>

### Deployment Configuration

Edit <tt>config/deploy/production_local.rb</tt> to set the user, base deployment directory, base data directory, code base directory. You may need to change:

<pre>
set(:user) { 'acdata' }
set :deploy_base, '/home/acdata'
set :data_dir, '/home/acdata/data'
set(:deploy_to) { "#{deploy_base}/acdata-web" }
set :deploy_via, :copy
set :scm, :none
set :repository, "/home/acdata/code_base/acdata-master/"
set :use_sudo, true
set :copy_dir, "/home/#{user}/tmp/"
set :remote_copy_dir, "/tmp"
</pre>

* <tt>user</tt> is your unix user name
* <tt>deploy_base</tt>, <tt>data_dir</tt> are the full paths of the directories you created in the _Create Required Directories_ step earlier
* <tt>repository</tt> is full path to the directory where you downloaded code

### Database Configuration File

In <tt>config/database.yml</tt> edit the database configuration. Set the password for the *production* sections and if needed change the username, host or other settings:

<pre>
production:
adapter: postgresql
host: localhost
database: acdata
username: acdata
password: '******'
pool: 5
timeout: 5000
</pre>

You can leave the password as '******' as you'll be prompted to give the actual password when running the deploy script.

### Apache Configuration File

You will need to alter the Apache configuration file to reflect the version of Passenger you installed, the IP address of the server, the paths to the TLS certificates (if any), and other settings as needed.

Under <tt>config/httpd/</tt> are Apache configuration files for production, staging and qa servers. The appropriate one is deployed into <tt>/etc/httpd/conf.d/rails_acdata.conf</tt>.

Use the lines output from running <tt>passenger-install-apache2-module</tt> that you should have noted earlier to replace the 3 passenger configuration lines in the <tt>production_rails_acdata.conf</tt> configuration file.

Of all the configuration, only the following is absolutely essential for rails to run:

<pre>
LoadModule passenger_module /home/intersect/.rvm/gems/ruby-1.9.3-p194@acdata/gems/passenger-3.0.11/ext/apache2/mod_passenger.so
PassengerRoot /home/intersect/.rvm/gems/ruby-1.9.3-p194@acdata/gems/passenger-3.0.11
PassengerRuby /home/acdata/acdata-web/current/script/production_ruby_with_env

RailsEnv production
&lt;Directory /home/acdata/acdata-web/current/public&gt;
    AllowOverride all
    Options -MultiViews
&lt;/Directory&gt;
</pre>

You'll almost certainly want to have some form of https virtualhost configuration though, to at least keep your passwords from being intercepted when you login.

The rails_acdata.conf should look similar to file below. As you can see we have removed the lines related to SSL.

<pre>


<VirtualHost gsw1-acdata-qa-test-vm.intersect.org.au>
    ServerName gsw1-acdata-qa-test-vm.intersect.org.au
    DocumentRoot /home/acdata/acdata-web/current/public

   LoadModule passenger_module /home/acdata/.rvm/gems/ruby-1.9.3-p194@acdata/gems/passenger-3.0.19/ext/apache2/mod_passenger.so
   PassengerRoot /home/acdata/.rvm/gems/ruby-1.9.3-p194@acdata/gems/passenger-3.0.19
   PassengerRuby /home/acdata/.rvm/wrappers/ruby-1.9.3-p194@acdata/ruby

    PassengerTempDir /home/acdata/tmp

    ErrorLog logs/acdata_ssl_error_log
    TransferLog logs/acdata_ssl_access_log
    LogLevel warn

    SetEnvIf User-Agent ".*MSIE.*" \
         nokeepalive ssl-unclean-shutdown \
         downgrade-1.0 force-response-1.0

    CustomLog logs/acdata_ssl_request_log \
          "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"

    # Uploads of up to 100MB permitted
    LimitRequestBody 100000000

    RailsEnv production

    XSendFile on
    XSendFilePath /home/acdata/data
    XSendFilePath /tmp
    <Directory /home/acdata/acdata-web/current/public>
        AllowOverride all
        Options -MultiViews
        ExpiresActive On
        ExpiresByType image/gif A2592000
        ExpiresByType image/jpg A2592000
        ExpiresByType image/png A2592000
        ExpiresByType text/css A2592000
        ExpiresByType application/x-javascript A2592000
    </Directory>

    FileETag MTime

    RewriteEngine on
    RewriteRule ^/help/?$ /help/index.php [L,R]
    Alias /help/ /home/acdata/help/

    <Directory /home/acdata/help>
        Order allow,deny
        Allow from all
        DirectoryIndex index.php
    </Directory>

</VirtualHost>




</pre>
### Authentication System Configuration (LDAP)

Authentication is via LDAP. The UNSW instance of ACData uses the UNSW ActiveDirectory instance for authentication (which is only accessible to certain hosts on the UNSW network).

If you are using another directory for authentication then change the configuration in <tt>config/ldap.yml</tt> appropriately.

### Initial Users

In <tt>config/initial_users.yml</tt> is a list of users (which should be present in the UNSW ActiveDirectory system) which will be added to the ACData application as pre-approved (i.e. ready to login) users. Edit this file to add/remove the users you want. The password field is irrelevant to the production system and is ignored.

## Deploying

Please note each of this commands will prompt for password (first prompt after run) this is you unix username password. 
First time, from place where you have the code:

<pre>
$ cap production_local deploy:setup
$ cap production_local deploy:update
</pre>

The deploy:update task will prompt you for the database user password. This is the password you assigned to the acdata database role in the **Database Setup** section previously.

Then execute the following to create the database and populate it.

<pre>
$ cap production_local deploy:db_create
$ cap production_local deploy:schema_load
$ cap production_local deploy:seed
</pre>

Ensure that the Apache user can read the web application files. Assuming the user you created has their own group, and the group has read permission to the web application files (e.g. /home/acdata/acdata-web), then you could add the Apache user to the group.



## Post Installation

You will have a bare deployment configuration file called <tt>acdata_deploy_config.yml</tt> deployed into the <tt>deploy_config_root</tt> directory you configured in the <tt>config/acdata_config.yml</tt> file (e.g. into /home/acdata/data).

You need to configure this with the URLs, UIDs, passwords etc. for integration with the following systems:

* NMR
* MemRE
* Aperio

Fill in the (currently empty) values for **each** of the attributes.

With the installation and configuration complete, you can start the web server:

<pre>
root@host $ service httpd start
</pre>

Check that you can successfully visit the site at the hostname or IP you configured.

If you have problems you can check both the Apache logs and also web application logs in the logs directory under the acdata directory (e.g. under /home/acdata/acdata-web/shared/log).

##Subsequent deployments 

When you just want to update the code leaving all setting and database untouched here is the simplest way.

* Get latest version of the code and put it in the same place where you put during initial deployment. Make sure you remove previous version 
<pre>
acdata@host $ cd
acdata@host $ cd code_base
acdata@host $ rm master.zip
acdata@host $ rm -Rf acdata-master
acdata@host code_base $ wget https://github.com/IntersectAustralia/acdata/archive/master.zip -O master.zip
acdata@host code_base $ unzip master.zip
acdata@host code_base $ cd acdata-master
</pre>

* Get a copy of yours previously changed config files 
<pre>
acdata@host acdata-master $./restore_config.sh <deploy_base_folder>
</pre>
You need to specify <tt>deploy_base_folder</tt>. That is folder that you originally specified in <tt>production_local.rb</tt> file as <tt>:deploy_base</tt> during installation. In this example that would be:

<pre>
acdata@host acdata-master $./restore_config.sh /home/acdata
</pre>

* Update the code

<pre>
acdata@host acdata-master $ cap production_local deploy:update_code
</pre>