# Notes on LinkedIn API

LinkedIn API: https://developer.linkedin.com/docs/rest-api

Let's put down all the information we need to easily use the LinkedIn API.

We need to make sure we can extract the following things:  
* Profile picture 
* 1st degree connections
* 2nd degree connections [Field to look at: distance]

### Important Notes  
Cannot compile list of 2nd degree connections  
We could match people based on groups they are in, similar professions, are maybe just distance
Can we create our own identifier for LinkedIn Users? Maybe based off email addresses?

### Useful Links:
Here is the REST API console you can play with to see what response the API call is sending out: https://apigee.com/console/linkedin

To access extra information not found in standard call, check out the section "Requesting Additional Profile Fields" : https://developer.linkedin.com/docs/signin-with-linkedin

Basic Profile Fields: https://developer.linkedin.com/docs/fields/basic-profile

More detailed information about accessing profile information: https://developer-programs.linkedin.com/documents/field-selectors