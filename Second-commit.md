Here is the Second commit and the changes made with regards to the first-commit.

1.) In the first commit the data retrieved from the database are in decimal numbers for example Temperature 23.456 degrees celsius and I do not want this for the users, so I used the javascript ES6 toFixed() method to correct this and weather values are now in approximations.

2.) Also in the first commit the key-value pair data displayed on screen such as temperature:23.3, pressure:22.5 etc. is not a good user interface, so I decided to hide these pre-text by using the React.js Conditional rendering  , what this means is that until a user input information into the form on the screen and click the Find Weather button, no weather data will be displayed.

3.) There is update on the styling as well, as you can see the the main weather condition(Temperature) is displayed boldly and positioned to the center of the screen, while other weather conditions such as (feels-like, humidity,) are pinned to the left of the screen nicely.
