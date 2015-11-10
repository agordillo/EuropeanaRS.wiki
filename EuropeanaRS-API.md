##
# Introduction
##  

**EuropeanaRS API** is a web API that allows performing cross-domain requests of Learning Object recommendations based on contextual information, user profiles and customized settings.  
It can be used by third-party applications to obtain recommendations from a EuropanaRS instance.  
This documentation belongs to the **version 1.0** of the EuropeanaRS API.  

## 
## Authentication
## 

The EuropeanaRS API supports a basic authentication mechanism based on a pair of application keys: public key and private key.    
When using the EuropeanaRS API, every call must be provided with a special authentication parameter _api_key_. The value of this parameter should be the public key of the application that tries to use the API.  
Some secondary methods of the API, like the ones belonging to the [EuropeanaRS Users API](), may also require the private key of the application. In these cases, the key should be provided in the _private_key_ parameter. See <a href="#get_api_key">how to get an API Key</a>.

## 
## <a name="get_api_key">How to get an API Key</a>
## 
To get an API Key for a EuropeanaRS instance, sign up is required.  
After that, the user should go to **My Profile > API Keys > Get API Key**.  
Several API Keys can be created with the same user for different applications.


## 
## Query Syntax
## 

The access point of the EuropeanaRS API is **/api**. So, for the Europeana instance http://europeanars.global.dit.upm.es, the EuropeanaRS API is available at **http://europeanars.global.dit.upm.es/api**.  

In the following table, the main parameters admited by the API are described:  

| Param        | Description        | Default Value |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _api_key_ | Public Key (i.e API Key) of the application accesing the API. Allows to identify the application. **It's a mandatory field**. | _""_ | _YoQ6xkBNhzsGfngbCmAz_ |
| _private_key_ | Private Key of the application accesing the API. Although this key is not required for requesting recommendations, it is necessary for other secondary methods of the API related with user management. See [EuropeanaRS Users API]() for more information. | _""_ | _gGGknfgk2QjtP5fGsmey_ |
| _n_ | The number of recommendations to be generated. The maximum n value will be determined by each EuropeanaRS instance. Default maximum value is 15000. | _10_ | _60_ |
| _query_ | Search terms used to filter Learning Objects to be recommended. | _""_ | _maths_ |
| _lo_profile_ | If a Learning Object Profile is provided, EuropeanaRS will be able to recommend other resources similar to the specified resource. See Learning Object Profiles for more information. | _{}_ | __ |
| _user_profile_ | If a User Profile is provided, EuropeanaRS will be able to personalize the recommendations taken into account that user. See User Profiles for more information. | _{}_ | __ |
| _settings_ | Several settings exists in order to specify the way in which EuropeanaRS generate the recommendations: source databases to consult, weights, filters, recommendations strategies, etc. See Recommendation Settings for more information. | _{}_ | __ |

&nbsp;   

## 
## Response Information
## 

Responses are delivered in JSON format. The delivered JSON object has several fields together with an array which contains all the generated recommendations. The following table lists all these fields:  

| Field | General description |
|:-------------:|:-------------:|
| _total_results_ | The total number of recommendations. |
| _results_ | An array containing all the recommendations. |


&nbsp;   

## 
## Understanding the Results
## 

The _results_ field in the response provided by the EuropeanaRS API is an array containing all the all the generated recommendations. Each result is a JSON object representing a Learning Object Profile.  
The following table summarizes the main fields that can be encountered in a Learning Object Profile.  

| Field | General description | Value example |
|:-------------:|:-------------:|:-----:|:-----------:|
| _title_ | Title of the resource. | __ |


&nbsp;   

## 
## Web Application Example
## 

EuropeanaRS provides a simple web application as an example of usage of the EuropeanaRS API. This web application consists of a HTML file with some JavaScript and CSS code. It is available on the EuropeanaRS repository at [https://github.com/agordillo/EuropeanaRS/blob/master/extras/sampleApp_API/index.html](https://github.com/agordillo/EuropeanaRS/blob/master/extras/sampleApp_API/index.html). To try it, just open the _index.html_ file with a web browser. This application has been developed to orientate and help third-party applications to use the EuropeanaRS API.
&nbsp;  

[[/images/europeanars_demo.png]]  