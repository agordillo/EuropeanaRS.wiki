##
## EuropeanaRS API (1.0)
##  

1. <a href="#introduction">Introduction</a>
2. <a href="#authentication">Authentication</a>
3. <a href="#get_api_key">How to get an API Key</a>
4. <a href="#query_syntax">Query Syntax</a>
  1. <a href="#los">Learning Object Profiles</a>
  2. <a href="#users">User Profiles</a>
  3. <a href="#settings">Recommendation Settings</a> 
5. <a href="#response">Response Information</a>
6. <a href="#results">Understanding the Results</a>
7. <a href="#users_api">Handling Users</a>
8. <a href="#js">JavaScript library for EuropeanaRS API</a>
9. <a href="#example">Web Application Example</a>
  

##
# <a name="introduction">Introduction</a>
##  

**EuropeanaRS API** is a web API that allows performing cross-domain requests of Learning Object recommendations based on contextual information, user profiles and customized settings.  
It can be used by third-party applications to obtain recommendations from a EuropanaRS instance.  
This documentation belongs to the **version 1.0** of the EuropeanaRS API.  
  
## 
## <a name="authentication">Authentication</a>
## 

The EuropeanaRS API supports a basic authentication mechanism based on a pair of application keys: public key and private key.    
When using the EuropeanaRS API, every call must be provided with a special authentication parameter _api_key_. The value of this parameter should be the public key of the application that tries to use the API.  
Some secondary methods of the API, like the ones belonging to the [EuropeanaRS Users API](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-Users-API), may also require the private key of the application. In these cases, the key should be provided in the _private_key_ parameter. See <a href="#get_api_key">how to get an API Key</a>.

## 
## <a name="get_api_key">How to get an API Key</a>
## 
To get an API Key for a EuropeanaRS instance, sign up is required.  
After that, the user should go to **My Profile > API Keys > Get API Key**.  
Several API Keys can be created with the same user for different applications.


## 
## <a name="query_syntax">Query Syntax</a>
## 

The access point of the EuropeanaRS API is **/api**. So, for the Europeana instance http://europeanars.global.dit.upm.es, the EuropeanaRS API is available at **http://europeanars.global.dit.upm.es/api**.  
At this same URL, the main and default method of the EuropeanaRS API to request Learning Object recommendations is available. Other secondary methods of the API are covered in other documents.  

In the following table, the main parameters admitted by the API are described:  

| Param        | Description        | Default Value |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _api_key_ | Public Key (i.e. API Key) of the application accessing the API. Allows to identify the application. **It's a mandatory field**. | _""_ | _YoQ6xkBNhzsGfngbCmAz_ |
| _private_key_ | Private Key of the application accessing the API. Although this key is not required for requesting recommendations, it is necessary for other secondary methods of the API related with user management. See [EuropeanaRS Users API](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-Users-API) for more information. | _""_ | _gGGknfgk2QjtP5fGsmey_ |
| _n_ | The number of recommendations to be generated. The maximum n value will be determined by each EuropeanaRS instance. Default maximum value is 15000. | _10_ | _60_ |
| _query_ | Search terms used to filter Learning Objects to be recommended. | _""_ | _maths_ |
| _lo_profile_ | If a Learning Object Profile is provided, EuropeanaRS will be able to recommend other resources similar to the specified one. See <a href="#los">Learning Object Profiles</a> for more information. | _{}_ | __ |
| _user_profile_ | If a User Profile is provided, EuropeanaRS will be able to personalize the recommendations taking into account that user. See <a href="#users">User Profiles</a> for more information. | _{}_ | __ |
| _settings_ | Several settings exists in order to specify the way in which EuropeanaRS generate the recommendations: source databases to consult, weights, filters, recommendations strategies, etc. See <a href="#settings">Recommendation Settings</a> for more information. | _{}_ | __ |

&nbsp;  

### 
### <a name="los">Learning Object Profiles</a>
### 
A Learning Object Profile represents a Learning Object through a set of metadata fields.  
If a Learning Object Profile is provided to the API in the _lo_profile_ key, EuropeanaRS will be able to recommend other resources similar to the specified one.  
The following table lists all the default available fields for a Learning Object Profile:   

| Field        | Description        |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _resource_type_ | The type of the Learning Object. Possible values are: _"TEXT"_, _"VIDEO"_, _"SOUND"_, _"IMAGE"_ and _"3D"_. | _"TEXT"_ |
| _title_ | The title of the Learning Object. | _"South Wales daily news - 1895-07-30"_ |
| _description_ | The description of the Learning Object. | _"Began with issue for: No. 1 (7 Feb. 1872)."_ |
| _language_ | The language of the Learning Object according to the [ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) standard. | _"en"_ |
| _year_ | The year in which the Learning Object was created. In the case of digitalized resources, this param refers to the year in which the original resource was authored. | _"1895"_ |
| _repository_ | The repository to which the Learning Object belongs. | _"Europeana"_ |
| _id_repository_ | A string containing the identifier of the Learning Object within the scope of the repository indicated in the _repository_ key. | _"/9200385/BibliographicResource_4576"_ |
| _url_ | The URL to access the Learning Object. | _"http://www.europeana.eu/ record/9200385"_ |
| _thumbnail_url_ | A picture or thumbnail to represent the Learning Object. | _"http://www.europeana.eu/ record/9200385.png"_ |
  
&nbsp;  
  
### 
### <a name="users">User Profiles</a>
### 
A User Profile represents a User through a set of metadata fields.  
If a User Profile is provided to the API in the _user_profile_ key, EuropeanaRS will be able to personalize the Learning Object recommendations taking into account that user.  
The following table lists all the default available fields for a User Profile:   

| Field        | Description        |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _language_ | The language of the User according to the [ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) standard. | _"es"_ |
| _los_ | A JSON array (in string format) containing a list of Learning Object Profiles liked or visited by the user in the past. | _'[{"resource_type":"TEXT","title":"South Wales daily news - 1895-07-30","description":"Began with issue for: No. 1 (7 Feb. 1872).","language":"en","year":1895}]'_ |  

&nbsp;   

### 
### <a name="settings">Recommendation Settings</a>
### 
There are several settings that can be specified (or overridden) in order to change the way in which EuropeanaRS generate the recommendations of Learning Objects.  
The use of custom settings allows to obtain suitable recommendations for our specific scenario of use.  
Take into account that the default values of these settings depend on the EuropeanaRS instance to which the recommendations are requested. The settings not specified in the API call will get automatically the default value defined by the instance.  
The following table lists all the settings that can be specified when requesting recommendations to the EuropeanaRS API:   

| Setting        | Description         |  Default value |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _database_ | The database from which request Learning Objects to generate the recommendations. Accepted values: _"EuropeanaRS"_ (internal database of the EuropeanaRS instance), "Europeana" (official Europeana repository), "All". | _"EuropeanaRS"_ | _"Europeana"_ |
| _europeanars__ _database_ | Settings applied when requesting Learning Objects from EuropeanaRS. It's a key-value hash. The key _preselection_size_ specifies the number of Learning Objects to be retrieved by the search engine in the preselection phase.  | _{}_ | _{preselection_size: 500}_ |
| _europeana__ _database_ | Settings applied when requesting Learning Objects from the Europeana official repository. It's a key-value hash. The key _preselection_size_ specifies the number of Learning Objects to be retrieved from Europeana in the preselection phase. The key _query_ is another hash that allows to specify some params of the query performed using the Europeana Search API. Currently, the params _skos_concept_ and _type_ are supported. You can read the [Europeana Search API documentation](http://labs.europeana.eu/api/search) for more information about these params. | _{}_ | _{preselection_size: 500}_ |
| _preselection_filter__ _resource_type_ | Filter Learning Objects by type on the preselection. If _"true"_, only resources of the same type will be recommended when a Learning Object profile is specified. | _"true"_ | _"false"_ |
| _preselection_filter__ _languages_ | Filter Learning Objects by language on the preselection. If _"true"_, only resources with a language matching the User or Learning Object profile will be recommended (in case the profiles are specified). | _"true"_ | _"false"_ |
| _rs_weights_ | Allows to specify custom general weights for the Recommender System. That is, weights for calculating final scores. | _{los_score: 0.4, us_score: 0.4, quality_score: 0.1, popularity_score: 0.1}_ | _-_ |
| _los_weights_ | Allows to specify custom weights for calculating Learning Object Profile Similarity (i.e. similarity between Learning Objects). | _{title: 0.2, description: 0.15, language: 0.5, year: 0.15}_ | _-_ |
| _us_weights_ | Allows to specify custom weights for calculating User Profile Similarity (i.e. similarity between Learning Objects and Users). | _{language:0.5, los:0.5}_ | _-_ |
| _rs_filters_ | Allows to specify custom general filters that operate over final scores. | _{los_score: 0, us_score: 0, quality_score: 0, popularity_score: 0}_ | _{quality_score: 0.1}_ |
| _los_filters_ | Allows to specify custom filters that operate over Learning Object Profile Similarity scores. | _{title: 0, description: 0, language: 0, year: 0}_ | _{title: 0.1}_ |
| _us_filters_ | Allows to specify custom filters that operate over User Profile Similarity scores. | _{language:0, los:0}_ | _{language:1}_ | 

&nbsp;   

## 
## <a name="response">Response Information</a>
## 

Responses are delivered in JSON format. The delivered JSON object has several fields together with an array which contains all the generated recommendations. The following table lists all these fields:  

| Field | General description |
|:-------------:|:-------------:|
| _app_key_ | Public Key of the application that preforms the EuropeanaRS API call. |
| _params_ | The params and settings used for EuropeanaRS to generate the recommendations. Basically, these are the original params sent to the API after parsing and sanitizing. |
| _total_results_ | The total number of delivered recommendations. |
| _results_ | An array containing all the recommendations (i.e. all the Learning Objects to be recommended). |

## 
## <a name="errors">Error on responses</a>
## 

An error during processing of an API call is reported by a relevant HTTP status code.  
The following HTTP status codes are returned:  

| HTTP Status Code | Description |
|:-------------:|:-------------:|
| 200 | The request was executed successfully. |
| 401 | Authentication credentials (_app_key_ and/or _private_key_) were missing or authentication failed. |
| 500 | Internal Server Error. Something has gone wrong, feel free to tell us by [raising an issue](https://github.com/agordillo/EuropeanaRS/issues). |

&nbsp;   

## 
## <a name="results">Understanding the Results</a>
## 

The _results_ field in the response provided by the EuropeanaRS API is an array containing all the all the generated recommendations. Each result is a JSON object representing a Learning Object Profile.  
The <a href="#los">Learning Object Profiles section </a> describes the main fields that can be encountered in a Learning Object Profile. 

&nbsp;

## 
## <a name="users_api">Handling Users</a>
## 

EuropeanaRS provides some utilities for web applications to facilitate them the user management.  
Instead of sending the user profile (through the _user_profile_ key) in each request to the EuropeanaRS API, it's also possible to send just a _user_id_ key with the identifier of the user within the scope of the application performing the request:  

| Param        | Description        | Default Value |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _user_id_ | A string containing the identifier of the user within the scope of the application performing the request. | _-_ | _266_ |  

This approach is only useful if the profile of that user has been previously stored.  
If the key _user_profile_ is provided in combination with the _user_id_ key, EuropeanaRS will store the user profile for future requests. It's also possible for an application to create, update or remove their user profiles using the [EuropeanaRS Users API](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-Users-API).

&nbsp; 
 

## 
## <a name="js">JavaScript library for EuropeanaRS API</a>
##
In order to facilitate third-party web applications to use the EuropeanaRS API a lightweight JavaScript library is provided. By using this JS library, the EuropeanaRS API can be called with a few lines of code. [Here](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API-JavaScript-library) you can read more information about the [EuropeanaRS API JavaScript library](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API-JavaScript-library). 
Furthermore, there is a fully web application example showing how to use the EuropeanaRS API. Next section describes it in detail.  

&nbsp;   

## 
## <a name="example">Web Application Example</a>
## 

EuropeanaRS provides a simple web application as an example of usage of the EuropeanaRS API. This web application consists of a HTML file with some JavaScript (including the [EuropeanaRS API JavaScript library](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API-JavaScript-library)) and CSS code. It is available on the EuropeanaRS repository at [https://github.com/agordillo/EuropeanaRS/blob/master/extras/sampleApp_API/index.html](https://github.com/agordillo/EuropeanaRS/blob/master/extras/sampleApp_API/index.html). To try it, just open the _index.html_ file with a web browser. This application has been developed to orientate and help third-party applications to use the EuropeanaRS API.
&nbsp;  

[[/images/europeanars_demo.png]]  