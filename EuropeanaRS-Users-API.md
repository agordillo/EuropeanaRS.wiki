##
## EuropeanaRS Users API (1.0)
##  

1. <a href="#introduction">Introduction</a>
2. <a href="#methods">Methods and Query Syntax</a>
3. <a href="#feedback">Feedback</a>
4. <a href="#js">JavaScript library for EuropeanaRS API</a>
5. <a href="#example">Example</a>
  

##
# <a name="introduction">Introduction</a>
##  

The **EuropeanaRS Users API** is a web API that allows **third-party applications** to create, update and delete **user profiles** in a EuropeanaRS instance. This way, when the applications use the [EuropeanaRS API](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API) they can identify the user in the API calls just by sending its identifier instead of sending the whole user profile. This API also allows to update user profiles based on the feedback given by the users.  

The reader is supposed to be familiarized with the EuropeanaRS API. If not, we strongly recommended to read the [EuropeanaRS API documentation](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API) with special emphasis in the [user handling](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API#users_api) section. Authentication mechanisms, process to obtain the necessary API keys and basic information and concepts are already described in this guide.    

This documentation belongs to the **version 1.0** of the EuropeanaRS API.  


##
# <a name="methods">Methods and Query Syntax</a>
##  

The access point of the EuropeanaRS Users API is **/api/app_users**. So, for the Europeana instance http://europeanars.global.dit.upm.es, the EuropeanaRS Users API is available at **http://europeanars.global.dit.upm.es/api/app_users**.    
Basically, it's a REST API which allows applications to create, update and delete user profiles.  
The following methods are available:   

| Method        | Description        | Params |
|:-------------:|:-------------:|:-----|
| _POST /api/app_users/_ | Create a user profile. | _user_id_: specifies the identifier of the user within the scope of the calling application.<br/> _user_profile_: contains the profile of the user to be saved. See [User Profiles](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API#users) for more information about the fields that conform a user profile. |
| _PUT /api/app_users/:id_ | Update the user profile of the user with identifier _:id_. | _user_id_: specifies the identifier of the user within the scope of the calling application.<br/> _user_profile_: if provided, the existing user profile will be updated with the new content.<br/> _feedback_: update the existing user profile based on user feedback. See <a href="#feedback">Feedback</a> for details.<br/> If both _user_profile_ and _feedback_ are provided, first the user profile is updated/replaced with the new contents from _user_profile_, and after that the user profile is updated again based on the feedback. |
| _DELETE /api/app_users/:id_ | Delete the user profile of the user with identifier _:id_. | _user_id_: specifies the identifier of the user within the scope of the calling application.|

##
# <a name="feedback">Feedback</a>
## 
A Feedback object represents the feedback that a user gives to the recommender system through a set of metadata fields. This feedback can be implicit or explicit, it doesn't matter from the point of view of the API, the application will be in charge of generating it.    
If a Feedback object is provided in the _feedback_ key when updating a user profile through the EuropeanaRS Users API, EuropeanaRS will update the user profile based on this feedback and therefore it will be able to personalize the Learning Object recommendations taking into account that feedback.  
A Feedback object is an array containing a list of feedback inputs. A feedback input usually consists in an action carried out by the user. The following table lists all the default available fields for a Feedback input:   

| Field        | Description        |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _action_ | The action carried out by the user. The current version supports the following values: _"Accepted"_ and _"Rejected"_. | _"Accepted"_ |
| _lo_profile_ | If exists, the profile of the Learning Object related with the action specified in _action_. | _{"resource_type":"TEXT","title":"South Wales daily news - 1895-07-30"}_ |  

For instance, if a user accepts a recommendation of a photograph of Madrid, the following feedback can be sent to the EuropeanaRS instance in order to enhance future recommendations: _[{action:"Accepted", lo_profile:{"resource_type":"IMAGE","title":"Madrid - Cibeles - 1982."}]_. The more data we provide, the better will be the future recommendations.  

&nbsp;

## 
## <a name="js">JavaScript library for EuropeanaRS API</a>
##
In order to facilitate third-party web applications to use the EuropeanaRS Users API a lightweight JavaScript library is provided. By using this JS library, the EuropeanaRS Users API can be called with a few lines of code. [Here](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API-JavaScript-library) you can read more information about the [EuropeanaRS API JavaScript library](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API-JavaScript-library).  

&nbsp;   

## 
## <a name="example">Example</a>
## 

EuropeanaRS provides a simple example of usage of the EuropeanaRS Users API. This example uses the [EuropeanaRS API JavaScript library](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API-JavaScript-library). It is available on the EuropeanaRS repository at [https://github.com/agordillo/EuropeanaRS/blob/master/extras/sampleApp_API/jsAPI_userAPI.html](https://github.com/agordillo/EuropeanaRS/blob/master/extras/sampleApp_API/jsAPI_userAPI.html). To try it, just open the file with a web browser. This application has been developed to orientate and help third-party applications to use the EuropeanaRS Users API.
&nbsp;  