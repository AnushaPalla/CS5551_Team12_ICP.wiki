Name: Anusha Palla

Class Id: 38

Team number:12

ICP team: 12-2
 
ICP 2 question :  Display weather details of the city like temperature and weather condition for next 5 hours.

**Objective**
 
Display Weather condition for Five hours of a particular city by passing state code and city name.

**Approach**

By using API of weather ,retrieve the data in Angular JS and pass the value of state and  particular city , display the weather conditions by using angular module and controller.

**Input**

State code and City Name.

**Output**

Displays Weather conditions and temperatures for five hours in a particular city as user requested.

**Code Explanation**

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-2/Documentation/styling.JPG)

In the above code the basic styling part is done like background image ,colour, height, width and padding.

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-2/Documentation/alignment.JPG)

Here in this part bootstrap is used to design/style  Html templates like buttons ,forms.It is mainly used for Faster development of pages. Allignment is done to the center by using align and created  two labels by using label tags.

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-2/Documentation/loop.JPG)

In the above code the looping is done to print the five hours weather conditions and temperature by using ng-repeat and limit is set to 5 hours. The button "show weather" is created, when the button is clicked the getweather function is called , in this function it gets/retrieves the value of city and state by getElementbyId and displays output to console 

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-2/Documentation/API.JPG)

In the above code API is used wunderground.com api which contains the weather conditions and temperatures.

**Output/Conclusion**
![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-2/Documentation/output1.JPG)
![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-2/Documentation/output.JPG)

