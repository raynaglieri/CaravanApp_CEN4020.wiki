## Integrated Google Firebase
## Integrated Google Maps
## Create and Login to an Account
## Multi-user support
## Create Travel Parties
- A user may create and view parties they create (as a leader)
- A user may view the party lobbies which they are following (as a follower) 
- Leaders may invite users to a party that they have created by providing a username. Upon verification of the provided username in Firebase, the invitee will receive a notification in their inbox.
- Users may join existing parties (as a follower) by providing the application a party key and party password.
## Launch a Journey
- Select start location  
- Select destination
- A leader may launch a party into "journey" mode if all users who follow the party have successfully selected and entered the party lobby. This verification is done via Firebase. 
## In Journey Features
- When a user sets a start and stop location for the trip, the start and stop pins will now be visible on the map.
- A party member's location is viewable to all other party members with the Google Places API on the Google Maps interface.
- Stop request markers for rest stops, gas stations, and restaurants will appear on the map with the Google Places API on the Google Maps interface. 
- Allows followers to enter a journey that has been launched
## User Interface
- On the login screen, there are register and login buttons 
- On the welcome screen, there are option to start a party, join a party, view the followed parties, leave a party and more.
- There buttons to suggest food stops, gas stops, and rest stops. When you click the icon, you can enter a location using the google location search function. When a choice is made, the pin will show up on map. 

