**Product Name:** ForSet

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

1. Open the file ~/public/index.html in the Google Chrome Browser. A text box should be shown near the top-center of the page. 
2. Click the text box. A small calendar should be displayed below the text box.
3. Click any date on the calendar.
4. The date should show up in the original text box.

**Postcondition:** The text box is populated with the date chosen by the user. Affirm that this is the date that the user picked.     

----------------------------------------------------------------------------

**Test Case Number:** Z-0-01

**Author:** Triton Pitassi

**Name:** Get the current weather conditions for this location

**Purpose:** When successful, this test demonstrates that the user can get data for the current time and location

**Precondition:** The computer is turned on and has an active connection to a network.

**Steps:**

1. Open the file ~/public/index.html in any browser. The current conditions should be displayed.

* Current City
* Image of weather conditions
* Text description of weather conditions
* Current temperature (displayed twice as a placeholder for data)

**Postcondition:** The browser displays the basic data for the current time and location.
