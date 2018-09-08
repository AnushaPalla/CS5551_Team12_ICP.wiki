Name : Anusha Palla

Class ID : 38

UMKC Email-ID : apgmc@mail.umkc.edu

Team Number : 12

ICP3 question: Display calories and  weight using Nutritionix api and text to speech using watson api.

**Objective**

Display Calories and weight of particular item and convert the food item entered into speech.

**Approach**

 using watson api for text to speech conversion and Nutritionix api for calories and serving weight.

**Input**

 Enter the food item.

**output**

Display calories weight and text to speech conversion.

**code explanation**

styling -- Used Bootstrap for styling like the container, jumbotron and form-tag elements 

buttons--Created two buttons one for calories and other one for audio.When clicked on calories button getcaloriesinfo function is called,when clicked on audio button getaudioinfo function is called.
![Styling](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP_3/Documentation/styling.JPG)

API fetching -- Used to fetch the json strings from the API.

Here I created Api with my own credentials for both Nutritionix and watson api.
From Nutritionix api calories and serving weight is retrieved.Here as hits is an array so we mentioned hits[0].thus calories and weights are retrieved and stored dynamically.

![API fetching](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP_3/Documentation/nutritionix%20api.JPG)
**Conclusion**
**output screen-1**
![Screen-1](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP_3/Documentation/output1.JPG)

**output screen-2**
![Screen-2](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP_3/Documentation/output2.JPG)

**output-screen-3**
![screen-3](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP_3/Documentation/output3.JPG)