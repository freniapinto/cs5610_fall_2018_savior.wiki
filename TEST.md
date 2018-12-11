# Types of users:
### 1. Admin
### 2. Donor 
###    a. Anonymous user (not logged in)
###    b. Registered user
### 3. Blood Bank representative

# Features to test once the donor logs in (Logged in user):

**1. Blood Banks Near Me:**
* Once you click on this option, enter the name of the city in the location text box for which you want to see the nearby blood banks. Eg: boston
* Once location is entered, press the enter key to see the results.
* The results include a list of Blood Bank Names.
* On clicking one of the result rows, you will be redirected to another page which includes additional details of the Blood Bank like Address, Contact details, operating hours and so on. 

**2. Donors Near Me:**
* Once you click on this option, enter the name of the city in the location text box for which you want to see the nearby donors. Note: Start the name with a capital letter unlike the previous case. Eg: Boston
* If you want to filter out the results based on one or more blood types, click on the filter icon and check the boxes against the blood types you want to filter with
* Once you are done selecting the blood types, click on submit to see the results.
* If you do not wish to filter, just enter the city name and press Enter, and list of all types of donors for that city will be displayed.
* The result list is expandable.
* When the list first renders, it displays….
* To view further details, click on the row and the row will expand to show more information like…..

**3. Blood Stocks:**
* Enter the name of a city in the location text box just like how you did it for Donors Near me.
* Once location is entered, press the Enter key to view the results.
* This result list is also expandable
* In the collapsed form, the results include Blood Stock Name, …..
* In order to view more details, click on the row for it to expand.
* Expanded list includes further details like…..

**4. Community**
      This feature allow you to access all the posts posted by various user.

**5. The bottom panel:** provides a quick navigation to Profile, Home Screen, Favorites and creating a Post
**a. Favorite**
The user can mark Donation centers/ blood bank near them as Favorite by clicking on the "heart" icon . All the marked favorites are available from the bottom panel.


**b. Home**
* This is the index page of the application. If at all you are viewing any of the other three options, this button allows you to come back to the Home page.

**c. Create a new Post**
* This button is used for posting a new thread on the community page.
* When this button is clicked, a form loads up asking for information pertaining to the thread.
* This form includes: title, description, …..

**d. User Profile**
* This feature allows you to view your profile.
* The profile distinguishes between donors and blood bank members.


# Features NOT available to the Anonymous User (Not logged in):
The anonymous user can also perform the above tasks except the following mentioned below:
**1. Mark as Favorite**
**2. Create a new post**
**3. Cannot click on result rows of Donors Near Me and Blood Stocks so as to expand and view additional details.**


