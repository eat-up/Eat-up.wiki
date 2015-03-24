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
 * Profile picture
 * Name
 * Industry
 * Settings
   * Frequency  
    * Distance to travel  
 * Match History
   * Paired User
    * Rating
* Message
 * User
 * Body

####Adapters
* RestaurantArrayAdapter (Populating listview with restaurant matches)  
* ProfileMatchAdapter (How we will populate match info)  
* HistoryAdapter (For match history)
* ChatListAdapter

####Miscellaneous 
* EatUpApplication (where we can call getRestClient())
