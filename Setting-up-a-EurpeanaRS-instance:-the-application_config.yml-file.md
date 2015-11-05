The **application_config.yml** file allows to specify several settings for a EuropeanaRS instance.  
According to the [installation instructions](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-Installation), this file should be placed in /config/application_config.yml.  
This document explains the different options that can be specified in the application_config.yml file and how to fill it.  

The file contains two main blocks of settings: "development" and "production".  
The settings inside the development block will only be applied when the rails environment is development, while the production settings will be used when the rails environment is production.   
  

In the following table, all the possible settings are described:   


| Key           | Description |
|:-------------:|:-------------|
| domain      | The domain of the EuropeanaRS application. It's used to build absolute paths. Example of possible values: localhost:3000, europeanars.global.dit.upm.es, etc. |
| mail        | Configuration of the mail sender in EuropeanaRS. Allows to set up ActionMailer. Default mail[type] is "SMTP", but "SENDMAIL" is also accepted. The different configuration options are described in the [ActionMailer documentation](http://api.rubyonrails.org/classes/ActionMailer/Base.html).  |
| mail[main_mail]      | The contact email address. Should be a valid email.  |