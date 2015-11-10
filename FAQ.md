# Frequently Asked Questions


 1. <a href="#q1"> What is EuropeanaRS and how is it different from Europeana? </a>
 2. <a href="#q2"> Under which license is EuropeanaRS released? Is the source code available? </a>
 3. <a href="#q3"> Which is the latest stable version of EuropeanaRS? </a>
 5. <a href="#q4"> How can I install and deploy my own EuropeanaRS instance? </a>


**********************************************************************

## <a name="q1">What is EuropeanaRS and how is it different from Europeana?</a>

**Europeana** is a **Learning Object Repository** which provides access to millions of books, paintings, films, museum objects and archival records that have been digitised throughout Europe. Europeana portal can be visited at [http://www.europeana.eu](http://www.europeana.eu).   
  
**EuropeanaRS** is an open source **Hybrid Learning Object Recommender System** developed using Ruby on Rails.  
EuropeanaRS allows to retrieve Learning Objects from Europeana (in several and different ways) and to use them to generate recommendations based on contextual information like a Learning Object Profile (to recommend other similar resources) and/or a User Profile (to recommend resources similar to the user and/or similar to the resources the user liked in the past).  
EuropeanaRS can harvest Learning Objects from Europeana to built its own database and then use it for generate recommendations, or can retrieve Learning Objects from Europeana in real time to generate the recommendations. A combined approach (retrieving both local database and official Europeana repository) is also possible.  
EuropeanaRS can be used as a standalone system, but it also provides an API (called **EuropeanaRS API**) that can be used by third-party web applications or repositories to generate recommendations. So, EuropeanaRS provides Learning Object Recommendation as a service.  

 
## <a name="q2">Under which license is EuropeanaRS released? Is the source code available?</a>

EuropeanaRS is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. You can read the details of the GNU General Public License at http://www.gnu.org/licenses.  
Source code its available at [https://github.com/agordillo/EuropeanaRS](https://github.com/agordillo/EuropeanaRS).


## <a name="q3">Which is the latest stable version of EuropeanaRS?</a>

The latest releases can be seen [here](http://github.com/agordillo/EuropeanaRS/releases).  


## <a name="q4">How can I install and deploy my own EuropeanaRS instance?</a>

You can find installation and configuration instructions in the [Wiki](https://github.com/agordillo/EuropeanaRS/wiki).  
For getting started, we strongly recommend you to read the [EuropeanaRS installation](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-Installation) guide.