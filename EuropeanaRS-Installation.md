# EuropeanaRS Installation

 1. <a href="#requirements">Previous requirements </a>
     1. <a href="#sshkeys">Generate SSH keys for GitHub</a>
 2. <a href="#development_install">Installation for development</a>
     1. <a href="#packages">Required packages</a>
     2. <a href="#set_up_europeanars">Set up the EuropeanaRS instance</a>
     3. <a href="#database">Database</a>
         1. <a href="#database">PostgreSQL installation</a>
         2. <a href="#populate">Populate</a>
     4. <a href="#search_engine">Install the search engine</a>
     5. <a href="#development_server">Start server</a>

**********************************************************************


## <a name="requirements">Previous requirements</a>

* A computer with:
  * **Ubuntu 14.04**
  * Internet connection  

Install **ruby**  and **git**:

```bash
sudo apt-get install ruby git-core
```

## <a name="sshkeys">Generate SSH keys for GitHub</a>  

To access to GitHub repositories via git you need to generate public and private keys. If you have already generated SSH keys for Github, you can skip this step.   
To generate the ssh keys, you can check the [official github guide](https://help.github.com/articles/generating-ssh-keys/), or follow the next instructions.  

Execute the following command:

```bash
ssh-keygen
```
Accept the default name it proposes and do not introduce password (if you introduce one you will have to introduce it every time you access the repository).

In /home/_{username}_/.ssh (where username is the name of your user) there will be two files: id_rsa and id_rsa.pub.  
Now you have to add the public key (the one in id_rsa.pub) to your GitHub account.  
To do that, go to _Settings -> SSH keys -> Add SSH Key_ in your account, and save your public key.  

To check that it has been added correctly execute the following command:  
```bash
ssh git@github.com
```  
If everything works fine, this command will print a message like "You've successfully authenticated".  

&nbsp;    
&nbsp;    

## <a name="development_install">Installation for development</a>

First off, you have to download the source code from git.  
Go to your workspace folder and execute the following command to clone the EuropeanaRS repository:  

```bash
git clone https://github.com/agordillo/EuropeanaRS.git
```  
   

##<a name="packages">Required packages</a>

The following packages should be installed.  
```bash
sudo apt-get install libxml2-dev libxslt-dev libmysqlclient-dev libsqlite3-dev libpq-dev nodejs
```

Now enter in the folder _europeanars_ and execute the following commands:  
```bash
cd europeanars  
gem install bundler  
bundle install
```     

##<a name="set_up_europeanars">Set up the EuropeanaRS instance</a>
To start the EuropeanaRS application you need to set up the EuropeanaRS instance.  
First off, you must copy the file **/config/application_config.yml.example** to config/application_config.yml.  

```bash
cp config/application_config.yml.example config/application_config.yml
``` 

This file will look something like this:  

```xml
development:
  domain: "localhost:3000"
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
      query:
        skos_concept: "http://vocab.getty.edu/aat/300026656"
        type: "TEXT"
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

test:
  secret_token: ""
```  

To set up a EuropeanaRS instance for development, some values should be specified in this file.  
  
Execute the following command and use its output as the value for the _secret_token_ key of the application_config.yml file.
```bash
bundle exec rake secret
``` 

If you want to use the Europeana repository, you should get an API key from http://labs.europeana.eu/api/introduction. Without a key, EuropeanaRS will not be able to use the Europeana Search API or any other Europeana service.  
After obtaining the key, you will be able to fill these settings:  
```xml
europeana:
    api_key: ""        #Request an API key here: http://labs.europeana.eu/api/introduction
    private_key: ""
``` 

If you are interested in the different options that can be specified in the application_config.yml file to customize and set up a EuropeanaRS instance, you can check the [setting up a EuropeanaRS instance](https://github.com/agordillo/EuropeanaRS/wiki/Setting-up-a-EurpeanaRS-instance:-the-application_config.yml-file) section.  
 

&nbsp;   
  
##<a name="database">Database</a>
EuropeanaRS requires postgres 9.3.9+ as database management system. To install it:

```bash
sudo apt-get install postgresql postgresql-contrib
```  

To assign a password to the postgres user:
```bash
sudo -u postgres psql postgres
posgres#> ALTER USER postgres with password '{your_db_password}';
posgres#> \q
``` 

To create the europeanars database for development:
```bash
sudo -u postgres createdb europeanars_development
``` 

Copy the file **/config/database.yml.example** to config/database.yml.  
```bash
cp config/database.yml.example config/database.yml
``` 

The config/database.yml file should look like this:  

```xml
development:
  adapter: postgresql
  encoding: unicode
  database: europeanars_development
  host: localhost
  pool: 5
  username: postgres
  password: {your_db_password}
```   

##<a name="populate">Populate the database</a>  

You can use a development dump which will populate the database with all necessary entities for starting the application and perform developing tasks, or just start with an empty database.  

###<a name="dump">Use the development dump</a>

Execute the following commands:  
```bash
cd EuropeanaRS
sudo ./dumps/loaddump.sh
(and type 'y' when the script asks for confirmation)
```  

###<a name="empty_database">Starts with an empty database</a>

Execute the following commands:  
```bash
cd EuropeanaRS
bundle exec rake db:migrate
```  

If you want to create an initial user and an initial application execute the following command:  
```bash
bundle exec rake db:populate:install
```  
After this, your EuropeanaRS application will have:  
A user called 'Demo' with email 'demo@europeanars.com' and password 'demonstration'.  
An application called 'EuropeanaRS' and API KEY and PRIVATE KEY 'demonstration'.    

&nbsp;  

##<a name="search_engine">Install the search engine</a>  
EuropeanaRS requires [Sphinx](http://sphinxsearch.com/) 2.2.10 or higher as search engine. To install it:  

```bash
wget http://sphinxsearch.com/files/sphinxsearch_2.2.10-release-0ubuntu12~precise_amd64.deb
sudo dpkg -i sphinxsearch_2.2.10-release-0ubuntu12~precise_amd64.deb
``` 
  
Besides, you must copy the file **/config/thinking_sphinx.yml.example** to config/thinking_sphinx.yml.  

```bash
cp config/thinking_sphinx.yml.example config/thinking_sphinx.yml
``` 

Finally, to set up and initiate Sphinx execute the following commands in the EuropeanaRS folder:  
```bash
bundle exec rake ts:index
bundle exec rake ts:config
bundle exec rake ts:rebuild
```  
After that, your local EuropeanaRS instance will be ready for development.  

&nbsp;  

##<a name="development_server">Start local server for development</a>

Start the server executing:  

```bash
bundle exec rake ts:rebuild
bundle exec rails s
```  

Check that it is working with a web browser by opening <a href="http://localhost:3000">http://localhost:3000</a>.   
Remember that you can log in using the _demo_ user (email 'demo@europeanars.com' and password 'demonstration').  

&nbsp;  
[[/images/europeanars.png]]