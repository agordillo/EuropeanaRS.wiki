The **application_config.yml** file allows to specify several settings for a EuropeanaRS instance.  
According to the [installation instructions](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-Installation), this file should be placed in /config/application_config.yml.  
This document explains the different options that can be specified in the application_config.yml file and how to fill it.  

The file contains two main blocks of settings: "development" and "production".  
The settings inside the development block will only be applied when the rails environment is development, while the production settings will be used when the rails environment is production.   
  

In the following table, all the possible settings are described:   


| Key           | Description |
|:-------------:|:-------------|
| domain      | The domain of the EuropeanaRS application. It's used to build absolute paths. Example of possible values: localhost:3000, europeanars.global.dit.upm.es, etc. |
| secret_token    | A secret key to cypher password and cookies. It must not be published. |
| mail        | Configuration of the mail sender in EuropeanaRS. Allows to set up ActionMailer. Default mail[type] is "SMTP", but "SENDMAIL" is also accepted. The different configuration options are described in the [ActionMailer documentation](http://api.rubyonrails.org/classes/ActionMailer/Base.html).  |
| mail[main_mail]      | The contact email address. Should be a valid email.  |
| europeana     | Settings related to the Europeana repository.  |
| europeana[api_key]     | Europeana API Key  |
| europeana[private_key]     | Europeana API Private Key  |
| europeana[my_europeana]    | If the value _"mimic"_ is assigned to this key, EuropeanaRS will not access the official MyEuropeana API and will communicate with a mimic component of MyEuropeana. This should be used only for development purposes. |
| facebook     | Facebook credentials: _facebook[app_id]_ and _facebook[app_secret]_.  |
| settings     | This key contains some general settings of the EuropeanaRS instance.   |
| settings[resource_types]     | The different type of resources to be considered by the application. Valid values are: _"TEXT"_,_"VIDEO"_,_"SOUND"_,_"IMAGE"_ and _"3D"_. All resource types are considered by default. |
|   settings[max_text_length]   | Maximun length (in characters) of the text that will be taking into account when measuring semantic distances using the TF-IDF. High values could lead to performance issues. |
| settings[max_user_los]    | Maximum number of Learning Objects of the users to be processed on the Recommender System. High values could lead to performance issues.  |
| settings[europeanars_database]  | Settings related to the internal database of EuropeanaRS. The value of the key _settings[europeanars_database][max_preselection_size]_ is the maximun number of Learning Objects retrieved by the search engine in the preselection phase. High values could lead to performance issues.  |
| settings[europeana_database]  | Settings used when the official Europeana repository is used as database for generating the recommendations. The value of the key _settings[europeana_database][max_preselection_size]_ is the maximun number of Learning Objects retrieved from Europeana in the preselection phase. High values could lead to performance issues.  |
| default_settings  | Default settings of the Recommender System. These settings (unlike the non-default settings) can be overriden by the specific settings of users and/or third-party web apps. |
| default_settings[database]  | The source database used for generate the recommendations. Accepted values: _"EuropeanaRS"_, _"Europeana_", _"All"_ |
| default_settings[query]  |  |
| default_settings [preselection_filter_resource_type]  |  |
| default_settings [preselection_filter_languages]  |  |
| default_settings [europeana_database]  | _default_settings[europeana_database][preselection_size]_ |
| default_settings [europeanars_database]  | _default_settings[europeanars_database][preselection_size]_ _default_settings[europeanars_database][query]_ |
| europeanars_api  |  |
| europeanars_api[require_key]  |  |
| weights  |  |
| weights[default_rs]  |  |
| weights[default_los]  |  |
| weights[default_us]  |  |
| weights[popularity]  |  |
| filters  |  |
| filters[default_rs]  |  |
| filters[default_los]  |  |
| filters[default_us]  |  |