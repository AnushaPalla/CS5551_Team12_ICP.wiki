Name : Anusha Palla

Class ID : 38

UMKC Email-ID : apgmc@mail.umkc.edu

Team Number : 12

ICP4 question:Login to app bye entering login details and enter the text to translate to different languages.

**Objective**

Display the text that is translated from source language to destination language as specified by the user.


**Input**

Enter the Login details.

**output**

Display the translated text.

**code explanation**

.Login Code
![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-4/Documentation/Logincredentials.JPG?raw=true)

In the above code I have mentioned the user name as Anusha and password as Rocking.Intent connects one activity with another activity and here when correct login details are entered and clicked on login ,it  redirects from LoginActivity to TranslateActivity.

.Traslate_page
![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-4/Documentation/Translatepage.JPG?raw=true)

Here in this part I mentioned few languages along with their short names and created a drop down list to select languages.Used hashmap to store items in key value pairs.

.logout
![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-4/Documentation/Redirect_logout.JPG)

Once the text is translated and clicked on logout button it is again redirecting to login page.

**Conclusion**

Output screen 1:

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-4/Documentation/main%20page.png)
Output screen 2:

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-4/Documentation/loginpage.png)
Output screen 3:

![](https://github.com/AnushaPalla/CS5551_Team12_ICP/blob/master/ICP-4/Documentation/Translator%20page.png)

Reference:
https://developer.android.com/


Difference Between implicit and explicit intents?

Implicit Intents :Implicit Intents  only specifies action to be performed.It is used within the same activity.
Explicit Intents:To switch from one activity to another activity explicit intents are used.

Do the android apps have main() ?

Android apps do not have main() function.Generally for Android apps they have many  entry points.
