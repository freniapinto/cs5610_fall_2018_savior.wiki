# The Google Place API (Documentation link ): 
https://developers.google.com/places/web-service/search#PlaceSearchRequests) will be used to populate Want to Donate Blood? Hitting the Google endpoint will populate all the Blood donation centres near the location of the user.

# The Search Criteria:
For this submission, we have implemented the location search functionality. In this scenario, it allows the user to find out the blood banks around him/her. For that, the user clicks on the Blood Banks Near Me option and enters the location for which he wants to see the nearby blood banks. Depending on the location entered, the results are displayed. Thus the location becomes the search criteria. For different locations, different results will be displayed.

# Summary Results:
Depending on the entered location in the text box, the Google Place API returns a list of blood banks in the entered location. The displayed result is directly fetched from the API. The location that is entered by the user is used to hit the API and fetch the results. A lot of metadata comes along with the blood bank address, and we chose to display the address of the blood banks in the results.

# Details Results:
Once the user gets to know about all the blood banks near him/her, the user can find out more details about the blood bank by clicking on any of the displayed results. When the user clicks on the address of one of the blood banks, the details page gives the following details of the blood bank:
1. Name of the blood bank
2. Ratings so far for that bank
3. Contact number
4. Address
5. Operating Hours


# Demo Video
[Prototype Video](https://drive.google.com/file/d/1QkcFh9g1KE72F5Auj8bpVrWsORxlpdyW/view?usp=sharing)

