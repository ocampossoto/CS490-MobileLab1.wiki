# Welcome to the CS490-MobileLab1 wiki!

For this assignment we had to Create an Android application with following pages:
1. Welcome page to show the application name and should have two buttons:
* Sign In
* Sign-up

2. When clicking the Sign In button the user should provide authentication details in two ways:
* Manual Login
* Social Login using Facebook or Google or Twitter
* Also implement a Forgot Password Feature

3. When clicking the Sign-Up button, the user:
* Should have a form to take the users basic information.
* Followed by taking the user to the Index Page

4. The Index Page:
* Should have buttons like Go to Home Page, help, settings etc. 


For the first part I went ahead and created a welcome page to greet the user. Using the Constraint Layout, I added the text view saying, "What would you like to do?" and the buttons "Sign Up" and "Sign In". That take the user to the appropriate page. Here is a picture of the page.

![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Welcome_Page.jpg)


***

For the second part I used a relative layout that would use hold two text edits. One for the users email and another for their passwords. Along with two buttons a sign in button and a forgot password button. When adding the social login, I had difficulties aligning the Google, Twitter, and Facebook login buttons. To solve this, I decided to add a constraint layout with those items. To implement the google login I used the instructions given by [Google Sign In for Android](https://developers.google.com/identity/sign-in/android/sign-in). For Twitter login I used the instructions given by [Twitter-kit-Android](https://github.com/twitter/twitter-kit-android/wiki/Getting-Started). Finally, for Facebook I used the instructions given by [Facebook](https://developers.facebook.com/docs/facebook-login/android) and lesson 1 from the class. Here is a picture of the Sign In page: 
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Sign_In_Page.jpg) 

Here is a picture of the Google Sign In: 
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Google_Login.jpg)

Here is a picture of the Twitter Sign In:
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Twitter_Login.jpg)

Here is a picture of the Facebook Sign In:
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Facebook_Sign_In.jpg)

For the forgot password part I decided to just create a reset password request that just lets the user know that an email has been sent to reset their password. Here is a picture of the forgot password page and the result after hitting the button. 
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Forgot_Password_Page.jpg)
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Forgot_Password_Result.jpg)


***

For the Sign-Up page I used a linear layout that is vertical with two horizontal linear layouts. In them I put the text edits for the user to insert their first name, last name, date of birth, email, and password. Along with re-entering their passwords to verify if they entered the correct information. I also provided a back button next to the Sign Up button. Here is a picture of the Sign-Up page:
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Sign_Up_Page.jpg) 


***

For the last part I created the index page with a relative layout and a constraint layout. The page has a text view to greet the user to the home page and three buttons. One button takes the user back to the welcome page. The second button takes them to the help page, and the last one takes the user to the settings page. Since I didn't know what to add for the help and settings page I decided to have a "under construction" message in those pages. Here images of those three pages. 
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Index_Page.jpg)
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Help_Page.jpg)
![](https://github.com/ocampossoto/CS490-MobileLab1/blob/master/Pictures/Settings_Page.jpg)