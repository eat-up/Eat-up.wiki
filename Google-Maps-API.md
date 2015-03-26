# Guide to Google Maps API

Google Maps API: https://developers.google.com/maps/documentation/android/start#getting_the_google_maps_android_api_v2

We need to make sure we can extract the following things:

* Location of all users

With this data, we can query the Yelp API to get back restaurant matches and see what other users are nearby.

* Required Permissions: 
	-<uses-permission android:name="android.permission.INTERNET"/>
	-<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
	-<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
	-<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
	-<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />  


### Notes

Here is a link explaining how to find last/current location: https://developer.android.com/training/location/retrieve-current.html