**Product Name:** The Weather and Sunsets

**Team Members:** Nathan Brown, Daniel Jones, Triton Pitassi

## Setup Information

1.  Visit the github repository for the project: [https://github.com/nateyb93/SoftEngPlaceolder](https://github.com/nateyb93/SoftEngPlaceolder)
2. Click on the button marked "Download zip" located in the bottom right corner of the repository page.
3. Unzip the file, 'weatherandsunset-master.zip' downloaded in the previous step at a location of your choice. In the remainder of this test suite, the chosen location shall be referred to as ~.

## Tests

**Test Case Number:** Z-0-00

**Author:** Triton Pitassi

**Name:** Pick and show the date

**Purpose:** When successful, this test demonstrates that the user can choose a date and that the text box shows the chosen date. 

**Precondition:** The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

**Steps:** 

1. Open the file ~/public/index.html in the Google Chrome Browser. A text box should be shown near the top-center of the page. A calendar-picker button should be next to it on the right. 
2. Click the calendar-picker button. A small calendar should be displayed.
3. Click any date on the calendar.
4. The date should show up in the text box to the left of the calendar-picker button.

**Postcondition:** The text box is populated with the date chosen by the user. Affirm that this is the date that the user picked.     

----------------------------------------------------------------------------

**Test Case Number:** Z-0-01

**Author:** Triton Pitassi

**Name:** Get one days basic data

**Purpose:** When successful, this test demonstrates that the user can get data for the given date. 

**Precondition:** The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

**Steps:**

1. Open the file ~/public/index.html in the Google Chrome Browser. A text box should be shown near the top-center of the page. A calendar-picker button should be next to it on the right. To the right of that there should be a "submit" button. 
2. Click the calendar-picker button. A small calendar should be displayed.
3. Click find and click February 8, 2015 on the calendar.
4. The date should show up in the text box to the left of the calendar-picker button.
5. Click the "submit" button. the area below the text box should be populated with data for the date picked:

* Max Temp: 57
* Min Temp: 46
* Precipitation: 0.09 in

**Postcondition:** The browser displays the basic data for February 8, 2015. Affirm that the data is correct and that it appears below the text box on the page. 
