# How to install and deploy a EuropeanaRS instance in a production environment

1. <a href="#requirements">Prerequisites</a>

2. <a href="#initial">Initial configuration</a>
    1. <a href="#root">Gaining root access</a>
    2. <a href="#updating">Updating your system</a>
    3. <a href="#locale">Setting the default locale</a>

3. <a href="#installation">Installing the production environment</a>
    1. <a href="#base">Installing base packages</a>
    2. <a href="#deps">Installing dependencies</a>
    3. <a href="#ruby">Installing ruby</a>
    4. <a href="#sphinx">Installing Sphinx</a>
    5. <a href="#postgres">Installing postgres</a>
    6. <a href="#passenger">Passenger Install</a>
    7. <a href="#apacheaccess">Allowing Apache access</a>
    8. <a href="#apachemods">Enabling Apache mods</a>  

4. <a href="#europeanars_installation">Installing EuropeanaRS</a>
    1. <a href="#folder">Creating the folder structure</a>
    2. <a href="#production">Downloading Sources</a>
    3. <a href="#database">Configuring database access</a>
    4. <a href="#settings">Configuring EuropeanaRS settings</a>
        1. <a href="#application">Application Config</a>
        2. <a href="#depenv">Deployment Environment Config</a>
        3. <a href="#apache">Apache Config</a>  

5. <a href="#startup">Startup Scripts</a>
    1. <a href="#startup">Startup For EuropeanaRS</a>
    2. <a href="#startupsphinx">Startup For Sphinx</a>
    3. <a href="#dblog">Database and log Deployment</a>
    4. <a href="#cron">Cron Task</a>
    5. <a href="#symlink">Convenience Symlink</a>  

6. <a href="#deployment">Final Deployment</a>



## <a name="requirements">Prerequisites</a>
* A computer with:
  * **Ubuntu 14.04**
  * Internet connection

## <a name="initial">Initial Configuration</a>

### <a name="root">Gaining root access</a>
We will begin by ensuring our default user, from now on {username}, has root permission by adding it to the sudoers list:
```bash
sudo adduser {username} sudo
```
You will be prompted for the root password.

### <a name="updating">Updating your system</a>
Next, we will ensure Ubuntu packages are updated to the latest version.
For that purpose we will update the package database and the global system:
```bash
sudo apt-get update; sudo apt-get dist-upgrade
```
### <a name="locale">Setting the default locale</a>
To ensure a sane fallback locale, execute the following commands:
```bash
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
sudo locale-gen en_US.UTF-8
sudo dpkg-reconfigure locales
sudo update-locale LC_ALL="en_US.utf-8"
```

##<a name="base">Installing base packages</a>  

###<a name="deps">Installing dependencies</a>
The following packages are needed dependencies for our environment, and can be installed by executing:
```bash
sudo apt-get install git-core libxml2-dev nodejs libxslt1-dev libmysqlclient-dev libsqlite3-dev  libpq-dev make apache2-threaded-dev apache2-mpm-worker libcurl4-openssl-dev
```

###<a name="ruby">Installing ruby</a>
First, we'll import the ruby repo gpg key:
```bash
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
```
Next, we'll install a local **ruby** version 2.2.1 by **rvm** method
```bash
curl -L https://get.rvm.io | bash -s stable --ruby --autolibs=enable --auto-dotfiles
source /home/{username}/.rvm/scripts/rvm
echo 'gem: --no-rdoc --no-ri' >> ~/.gemrc 
gem install bundler
echo "export rvmsudo_secure_path=1">> /home/{username}/.bashrc
```  

###<a name="sphinx">Installing Sphinx</a>
EuropeanaRS requires sphinx 2.2.10 or higher. The easiest way to install a valid and compliant version of sphinx is to download and install the corresponding deb package:
```bash
wget http://sphinxsearch.com/files/sphinxsearch_2.2.10-release-0ubuntu12~precise_amd64.deb
sudo dpkg -i sphinxsearch_2.2.10-release-0ubuntu12~precise_amd64.deb
```

###<a name="postgres">Installing postgres</a>
EuropeanaRS requires postgres as database management system. To install it:
```bash
sudo apt-get install postgresql postgresql-contrib
```

To assign a password to the postgres user:
```bash
sudo -u postgres psql postgres
posgres#> ALTER USER postgres with password '{your_db_password}';
posgres#> \q
```

To create the europeanars_production database:
```bash
sudo -u postgres createdb europeanars_production
```

### <a name="passenger">Passenger Install</a>
To use the passenger app server for ruby, we'll install and configure it with the following commands:
```bash
sudo apt-get install libapache2-mod-passenger
sudo a2enmod passenger
sudo service apache2 restart
```

## <a name="europeanars">Installing EuropeanaRS</a>

### <a name="folder">Creating the folder structure</a>
We will create the folder structure by executing the following commands:
```bash
sudo mkdir /u
sudo chown {username}:root /u
mkdir /u/apps
mkdir /u/apps/europeanars
mkdir /u/apps/europeanars/shared/
mkdir /u/apps/europeanars/shared/log
mkdir /u/apps/europeanars/shared/pids
```

## <a name="production">Downloading Sources</a>
Next, we'll download the source code from git into /u/apps/europeanars by executing the following commands:  

```bash
cd /u/apps/europeanars
git clone https://github.com/agordillo/EuropeanaRS current
```  

## <a name="database">Configuring database access</a>
We will create the database file in /u/apps/europeanars/shared/database.yml , which will include the settings for accessing the postgresql database previously configured.

```bash
cp /u/apps/europeanars/current/config/database.yml.example /u/apps/europeanars/shared/database.yml
```  
  
The /u/apps/europeanars/shared/database.yml file should have the following content:
```yaml
production:
  adapter: postgresql
  database: europeanars_production
  encoding: utf8
  host: localhost
  username: postgres
  password: {your_db_password}
```

### <a name="apacheaccess">Allowing Apache access</a>
To allow remote access to our server, we'll remove the deny all directives in /etc/apache2/apache2.conf by removing the following lines:
```bash
<Directory />
        Options FollowSymLinks
        AllowOverride None
        Require all denied
</Directory>
<Directory /usr/share>
        AllowOverride None
        Require all granted
</Directory>
<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
```

## <a name="settings">Configuring EuropeanaRS settings</a>

### <a name="application">Application Config</a>
The configuration of a EuropeanaRS instance can be specified through the **application_config.yml** file.
```bash
cp /u/apps/europeanars/current/config/application_config.yml.example /u/apps/europeanars/shared/application_config.yml
```

Edit the /u/apps/europeanars/shared/application_config.yml file to specify the settings of your EuropeanaRS instance.  
For more information about how to edit this file, please check [Setting up a EuropeanaRS instance](https://github.com/agordillo/EuropeanaRS/wiki).

```yaml
production:
  secret_token: ""     # Execute 'bundle exec rake secret' to generate a new secret_token and copy it here
  europeana:
    api_key: ""        #Request an API key here: http://labs.europeana.eu/api/introduction
    private_key: ""
    oauth2_client_id: ""
    oauth2_client_key: ""
    oai_pmh_key: ""    #Request an access key for the OAI-PMH service here: http://labs.europeana.eu/api/oai-pmh-access-key
    # my_europeana: "mimic" #To use a mimic of the MyEuropeana API instead of the real one. This should be used only for development.
  facebook: #Get Facebook credentials for your app from https://developers.facebook.com/
    app_id: ""
    app_secret: ""
  mail:
    no_reply_mail: "no-reply@europeanars.com"
    main_mail: "no-reply@europeanars.com"
    type: "SMTP" #Type can be "SENDMAIL" or "SMTP" (default)
    # gmail_credentials:
    #   username: ""
    #   password: ""
  settings: #settings for the Recommender System
    resource_types: ["TEXT","VIDEO","SOUND","IMAGE","3D"]
    max_text_length: 50 #Maximun length in characters of the texts that will be taking into account when measuring semantic distances. High values could lead to performance issues.
    max_user_los: 2 #Maximum number of LOs of the users to be processed on the RS. High values could lead to performance issues.
    europeanars_database:
      max_preselection_size: 500 #Maximun number of Learning Objects retrieved by the search engine in the preselection phase of the recommendations. High values could lead to performance issues.
    europeana_database:
      max_preselection_size: 500 #Maximun number of Learning Objects retrieved from Europeana in the preselection phase. High values could lead to performance issues.
  default_settings: #Default settings for the Recommender System
    database: "EuropeanaRS" #database used for generate the recommendations. Accepted values: "EuropeanaRS", "Europeana", "All"
    query: ""
    preselection_filter_resource_type: "true"
    preselection_filter_languages: "true"
    europeanars_database:
      preselection_size: 500
    europeana_database:
      preselection_size: 500
  europeanars_api:
    require_key: "true" #if false, no app key would be required when using the EuropeanaRS API.
  weights:
    default_rs:
      los_score: 0.4
      us_score: 0.4
      quality_score: 0.1
      popularity_score: 0.1
    default_los:
      title: 0.2
      description: 0.15
      language: 0.5
      year: 0.15
    default_us:
      language: 0.5
      los: 0.5
    popularity:
      visit_count: 0.5
      like_count: 0.5
  filters:
    default_rs:
      los_score: 0
      us_score: 0
      quality_score: 0
      popularity_score: 0
    default_los:
      title: 0
      description: 0
      language: 0
      year: 0
    default_us:
      language: 0
      los: 0
```

### <a name="apache">Apache Config</a>
To configure our web server, we need to create the file /etc/apache2/sites-available/europeanars.conf, with the following content:
```bash
<VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName XXXX.org
        ServerAlias www.XXXX.org
        ServerAlias m.XXXX.org
        DocumentRoot /u/apps/europeanars/current/public/
        <Directory /u/apps/europeanars/current/public/>
                AllowOverride all
                Options -MultiViews
                AllowOverride FileInfo
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Next, we will create symbolic links to the apache configuration files:
```bash
sudo rm /etc/apache2/sites-enabled/000-default.conf
sudo ln -s /etc/apache2/sites-available/europeanars.conf /etc/apache2/sites-enabled/europeanars.conf
```

## <a name="startup">Startup Scripts</a>
To enable automatic startup for EuropeanaRS and sphinx services we'll follow the next steps.
Coming soon...


### <a name="dblog">Final steps in the production machine</a>

To finish the installation:
```bash
cp  /u/apps/europeanars/shared/database.yml /u/apps/europeanars/current/config/database.yml
cp  /u/apps/europeanars/shared/application_config.yml /u/apps/europeanars/current/config/application_config.yml
cd /u/apps/europeanars/current
bundle install --without development test
bundle exec rake db:populate:install_production RAILS_ENV=production
cd ..
sudo rm -rf /u/apps/europeanars/current/
sudo chown {username}:www-data /u/apps/europeanars/shared/log/searchd.production.pid
sudo chmod 777 /u/apps/europeanars/shared/log/searchd.production.pid
```

## <a name="deployment">Set up development machine for deployment</a>
The next steps are taken in a development machine.  
To install a development environment you can read the following instructions:
[EuropeanaRS Installation](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-Installation)

In the development machine, we'll customize the production environment based on our deployment file in europeanars/config/deploy/{environment}.yml. The europeanars/config/deploy/example.yml contains all the information that should be filled in:

```bash
message: "Deploying to EuropeanaRS"
repository: git@github.com:agordillo/EuropeanaRS.git
branch: master
server_url: 127.0.0.1 #put here the server URL (e.g. example.com)
username: ubuntu
keys: /home/username/.ssh/ssh-keypair #remove this line if you don't want to use ssh keys
```

Finally, we can deploy our EuropeanaRS application by executing:
```bash
bundle exec cap deploy DEPLOY={environment}
```

This way, if we define a production environment in europeanars/config/deploy/production.yml, we can deploy it with the following command:
```bash
bundle exec cap deploy DEPLOY=production
```
This way, we can specify several production environments for the same application in our development machine.