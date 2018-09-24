Name: Anusha Palla

Class Id: 38

Team number:12

ICP team: 12-2

**ICP 5 question**

Display user’s current location with a marker on the map along with Latitude and longitude details.

**Objective**

Display Users current location with latitude and longitude details.

**Approach**

By using Maps SDK for Android ,retrieve the current location of user and display latitude and longitude of that location.

**Input**

Google Map api .To create google map api go to Google developers account and then click on get started and then select appropriate api and enable the api.

**Output**

Display Users current location with latitude and longitude details.

**Code Explanation**

Creation of api:  Here in this code snippet go to https://developers.google.com/maps and go to Maps SDK for andriod api.Next enable the API.

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-5/Documentation/API%20key.JPG)

Notification: In this code sample if the location permission is not enabled it displays a pop up message as enable the location.Once the location is enabled it takes the current location of user.

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-5/Documentation/Enable%20location%20icp5.JPG)

Marker:  In this below code addmarker method is used to add the marker(single location on map) on users current location and when cliked on marker it displays the latitude and longitude.

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-5/Documentation/Latlong.JPG)

Including Api: In manifest file Api value is given using Google maps api , this api value is mentioned in google_maps_key.xml file in string with name google_maps_key.

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-5/Documentation/google%20maps%20api.JPG)

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-5/Documentation/map%20api%20icp5.JPG)

**Output/Conclusion**

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-5/Documentation/icp%205.JPG)

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-5/Documentation/IMG-1793.JPG)



