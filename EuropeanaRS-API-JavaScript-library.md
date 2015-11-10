##
## EuropeanaRS API JavaScript library (1.0)
##  

**EuropeanaRS API JavaScript library** is a lightweight JavaScript library provided to facilitate third-party web applications the usage of the [EuropeanaRS API](https://github.com/agordillo/EuropeanaRS/wiki/EuropeanaRS-API), which allows performing cross-domain requests of Learning Object recommendations based on contextual information, user profiles and customized settings.  
This documentation belongs to the version **1.0** of the EuropeanaRS API JavaScript library.  

##
## <a name="download">1. Import the JavaScript library</a>
## 

The javascript library is available at [https://github.com/agordillo/EuropeanaRS/blob/master/extras/europeanars_v1.js](https://github.com/agordillo/EuropeanaRS/blob/master/extras/europeanars_v1.js). We recommend to download it and import it in your html page from a local file: 

```html
<script src="/js/europeanars_v1.js"></script>
``` 

##
## <a name="init">2. Initialize the library</a>
## 

Then we have to initialize the library calling the _init_ method, and providing the API_KEY (i.e. public key) and PRIVATE_KEY of our application, and the API_URL (i.e. the API endpoint of the EuropeanaRS instance we want to use).

```html
<script type="text/javascript">
  EuropeanaRS_API.init({debug: true, API_KEY: "demonstration", PRIVATE_KEY: "demonstration", API_URL: "http://localhost:3000/api/"});
</script>
``` 

##
## <a name="build_data">3. Build the data for the API call</a>
## 

Before calling the API for requesting recommendations, we should build the data.

```javascript
    var data = {};
    data["n"] = 20; //Request 20 Learning Objects (LOs)

    //Request similar LOs to the following:
    data["lo_profile"] = {};
    data["lo_profile"]["resource_type"] = "TEXT";
    data["lo_profile"]["title"] = "South Wales daily news - 1895-07-30";

    //Personalize the recommendations for the following user:
    data["user_profile"] = {};
    data["user_profile"]["language"] = "en";
    var liked_los = [...];
    data["user_profile"]["los"] = JSON.stringify(liked_los);

    //Use the following settings for the system:
    data["settings"] = {};

    data["settings"]["preselection_size"] = 300;
    data["settings"]["preselection_filter_languages"] = "false";

    //Specify general weights
    //The sum of all weights must be 1. Otherwise can lead to unpredictable behaviours.
    data["settings"]["rs_weights"] = {};
    data["settings"]["rs_weights"]["los_score"] = 0.4;
    data["settings"]["rs_weights"]["us_score"] = 0.4;
    data["settings"]["rs_weights"]["quality_score"] = 0.1;
    data["settings"]["rs_weights"]["popularity_score"] = 0.1;
``` 

##
## <a name="call_api">4. Call the API</a>
## 

Finally, call the API with the data previously built.

```javascript
    EuropeanaRS_API.callAPI(data,function(response){
      //On success
    }, function(error){
      //On error
    });
``` 

