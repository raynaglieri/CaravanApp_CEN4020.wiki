# User Stories
## Avid Traveler
* As an avid traveler, I can see where my friends are who are supposed to be following me on the interstate.
1. Integrate: Google Maps API in order to maintain Latitude and Longitude for participating travelers.
2. Implement: Firebase Realtime Database to track Latitude and Longitude locations of the travelers. (Partially Implemented)
3. Visually update Google Map (refresh) in realtime (upon location change) on a per-user basis for all participants to monitor.
4. Design: UI with XML that effectively communicates this to users, using a Map View, Location Markers, and User graphical icons.
5. Deploy: Tests that check user-respective Latitude and Longitude positions, in order to ensure that the locations are being updated effectively on a user-to-user basis. This can be done by creating dummy Lat/Long positions that constantly update at random.

## Party Leader, Party Follower
* Being a group leader, I can view the current followers of my party and invite existing users to my party so that they may participate in the journey I have created.
1. Integrate: Inbox functionality via Firebase for invite-receiving users.
2. Implement: Response mechanism for the receiver to respond and be added to the pool of party followers.
3. Design: Lobby interface for followers to interact via Firebase chat system. Management interface for leader to manage party.
4. Add functionality to add/remove users to the party via party key (as leader)
5. Add lobby-based functionality to see who is in the party (for both leader and follower)
6. Add chat functionality for user's in party lobby
7. Deploy: Tests that ensure non-duplicates of a user in a party, as well as tests that ensure followers have only one active lobby at a time, which effectively allows users to only be a part of one launched journey at a time.
8. As a member of a travel group, I want to see the start and stop locations on the map. 
9. If we take any detours, I would like to see the pins on the map as well. 
10. I would like to have location updates on the map. 