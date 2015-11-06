##
# Using the EuropeanaRS API (v1.0)
##  

EuropeanaRS API is a web API that allows performing cross-domain requests of Learning Object recommendations based on contextual information, user profiles and customized settings. It can be used by third-party applications to obtain recommendations from a EuropanaRS instance. This documentation belongs to the version 1.0 of the EuropeanaRS API.  

## 
## How to build a query
## 

The acces point of the EuropeanaRS API is **/api**. So, for the Europeana instance http://europeanars.global.dit.upm.es, the EuropeanaRS API is available at **http://europeanars.global.dit.upm.es/api**.  

In the following table, the main parameters admited by the API are described:  

| Param        | Description        | Default Value |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _api_key_ | API Key of the application accesing the API. | _-_ | _YoQ6xkBNhzsGfngbCmAz_ |
| _private_key_ | . | _-_ | __ |
| _n_ | . | _-_ | __ |
| _query_ | . | _-_ | __ |
| _lo_profile_ | . | _-_ | __ |
| _user_profile_ | . | _-_ | __ |
| _settings_ | . | _-_ | __ |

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