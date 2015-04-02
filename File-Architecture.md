####Clients  
* LinkedInClient 
* YelpClient
* LocationClient

####Activities  
* LoginActivity
* SettingsActivity
* LunchTimeActivity     [Ready To Lunch between 11:45 AM and Noon]
* NotLunchTimeActivity  [It is outside the above time frame]
* LunchingActivity      [User has decided to EatUp today]
* NotLunchingActivity   [User has decided not to Eat Up today]
* MatchActivity
* ChatActivity
* RateActivity
* RateConfirmActivity
* ProfileActivity
* HistoryActivity

####Models  
* Profile
 * pictureURL
 * name
 * industry
 * settings
 * history
 * latitude
 * longitude
* Message
 * user
 * body
* Settings
  * frequency  
   * distance
* History
  * pairedUser
   * rating

####Adapters
* RestaurantArrayAdapter (Populating listview with restaurant matches)  
* ProfileMatchAdapter (How we will populate match info)  
* HistoryAdapter (For match history)
* ChatListAdapter (To populate chat activity)

####Miscellaneous 
* EatUpApplication (where we can call getRestClient())
