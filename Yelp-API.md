# Guide to Yelp API

Yelp API: https://www.yelp.com/developers/documentation

We need to feed the Yelp API a location. From there, we can have the Yelp API give us its results.

We need to make sure we can extract the following things:

* Hours open (to make sure we don't suggest something that might be closed on that day)
* Restaurants
* Locations (Addresses)
* Categories

### Optional

* Phone number
* Menu
* more?

### Notes

We are required to pass location parameters through the Yelp API. One way we can find restaurants close to both people is by getting their coordinates (latitude and longitude), finding the midpoint between them and querying these coordinates through the Yelp API. 
