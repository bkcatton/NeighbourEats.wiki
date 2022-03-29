### Introductions (15-20 sec): tell the audience your name & your background! 

Hi everyone, we're the group behind NeighbourEats. My name is Albert and I'm here with my teammates Ben and Christian. We are three UBC grads transitioning into software development. 

### Inspiration for the project (30-45 sec): the user story, pitch

For our project, we wanted to build an app that would allow neighbours to buy and sell homecooked food to each other. Specifically, we wanted to create a feature that would allow users to specify the cultural style of a dish, to help users connect users more easily with the dish they're looking for.
So imagine you move to a new city and you miss your grandma's home-cooked Taiwanese meals. You feel like restaurants just aren't quite the same. 
Using our interactive map, you can easily find a replacement grandma in your new city selling her own home-cooked Taiwanese dishes, so you can still get access to your favourite dishes away from home.

### Walk-through of the main features (120-150 sec): tech stack, challenges

On our browse page, you can easily search for different dishes, sort by different fields, and also filter vendors by their distance away from you, how far you're willing to walk to get to a dish. Our map lets you browse and visually see all the different dishes being sold, and each dish's cultural style represented by the country's flag. My teammate Ben will now do a walkthrough of how users would use NeighbourEats.
 
**Log in as user 3 - make sure buyer mode is on**

in demo:
1. search by distance first
1. sort by rating
1. search by Taiwan
1. Select the dish with the lowest price

**In cart:**
* Remove a dish
* Pay in cart using stripe demo card info
* go to previous order
* add a review


**Switch to vendor mode - as current logged in user**

* go to current orders

**Switch to User 13**

* add a new dish
* show on the map

### Tech Stack
* Our app is built with React, Node, and express / postgres. Our styling was done using the Material UI library. Our app's features were built around the google maps API, which we used to render a map, fetch geocoordinates for addresses, and locate where ever you are in the world. 

### Challenges We Faced
One challenge that we faced was when we were setting up the map on our browse page, the map was not loading. This confused all of us, because looking at the header responses we were getting all the status codes we needed, but when looking in the console, there were internal server errors. It turned out that google maps as a whole was down. This not only gave us a great opportunity to learn about troubleshooting and debugging, but also taught us a valuable lesson we cannot rely on external resources 100% of the time. When we develop this app further, we will integrate a failsafe method of making our app functional without the google maps API. We were able to mitigate most of the common challenges when developing an application by pair programming throughout the entire project, clear communication, and planning out extensively before writing any code, using State Management Diagrams, ERD's, Route Planning and Wireframing, referring to these documents whenever starting anything new.


### TeamWork
* Pair programmed entire project so everyone could learn all aspects of the project

### Further developments (30-60 sec): in the future, we'd like to explore x and y, etc.
* ~~only load options within view window of map~~
* ~~better options for uploading images~~
* ~~more features for user interaction (messages, exact pickup locations etc)~~
* have a backup in place for if the google maps api goes down
