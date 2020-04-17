# Questions
## 1) What can we do on a computer than we can’t do on a printed board?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Computers provide us with many benefits compared to printed boards. For example, on a computer screen, we can create many custom visually appealing animations. We can also cater to colorblind individuals and provide additional mechanisms to aid them in playing the game. Also, times like now, where a pandemic is forcing all of us to perform social distancing, computers allow us to play with friends and family while keeping a safe distance from them. Finally, on a computer we can play connect 4 against a bot, allowing the game to become a 1 player game if desired.
## 2) What is a computerized opponent? What are its objectives?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A computerized opponent, is an opponent which is not controlled by another human. A computerized opponent's objective, however, is not the same as a human's objective. When a human plays connect 4 their objective is always to win. For a computerized opponent, this is not always the case. A computerized opponent's objective is to play at the difficulty level specified. In the case of the highest difficulty, this converges with a human's objective and the computer's objective becomes to win the game. However, at lower difficulty levels, the computer's objective is to play at the level specified. A good computerized opponent is one where it can play exactly at these difficulty levels, for example, a bad computerized opponent would always make the optimal move on the easiest difficulty, while a good computerized opponent would only do this on the highest difficulty.
## 3) What design choices exist for the Interface components? 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; HTML and CSS provide us with many design choices for interface components. For example, when starting a game, we could either have a simple button, or we could use CSS to style the button and change its color, font, and size, we could even change these options depending on which browser the user is using to better fit their needs, or we could choose to not even have a button and just begin once the second name is set. These options are not only limited to button options, but they also exist for all types of interfaces that HTML provides. Using them a web developer can customize a website for all different devices and user needs.
## 4) What does exception handling mean in a GUI system?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; In a GUI system exception handling is not only focusing on ensuring that programmed behavior does not malfunction but is also heavily focused on handling unexpected user input. For example, this includes programming logic for users clicking on unexpected aspects of the game (for example pressing start game in the middle of a game) and ensuring that all text boxes are validated to ensure that they are filled with expected data and if not, error messages are displayed.
## 5) Do we require a command-line interface for debugging purposes?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Yes, having a command-line interface is mandatory for debugging, as there are many functionalities and edge cases which may be very difficult to test using the GUI, only testing them using the GUI would increase development time exponentially. However, a command-line interface would allow everything to be tested individually without the GUI, speeding up the debugging process, and exposing faults in the code earlier.
## 6) What are Model-View-Controller and Model-View-ViewModel? Are either applicable?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Model-View-Controller and Model-View-ViewModel are two methods of handling separation of concern. In Model-View-Controller, there are 3 components that each function fits into, Model, View, and Controller. Model functions represent data structures, View functions represent displaying data, and Controller creates and interacts with data and then passes it to View functions to display. Model-View-ViewModel is very similar, with the difference being that the ViewModel layer contains functions that represent the state of the data rather than controlling the data. With Model-View-ViewModel it is common for a 4th category to exist, named the binder, which assists in filling in the role that the controller plays in the Model-View-Controller model. In our case, our project uses the Model-View-Controller model. Our View is the HTML files we have, which contain all of our visualizations, our model is our data structure and how we represent disks, games, players, etc, and our controller is a combination of the rust and javascript code which control the user's experience.
# Major Innovations
## 1) Moving the application to webassembly with Rust
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Our first major innovation was moving the application over from using the MEAN stack to using Rust and webassembly instead. This involved moving away from node JS and other aspects of the MEAN stack and replacing the functionality with Rust and Webassembly instead.
## 2) Adding letters to the connect 4 disks
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Our second major innovation was providing users who suffer from colorblindness a method of still being able to play. To do this we have now labeled each disk with an R for Red and a Y for Yellow in connect 4 so that they can still play.
## 3) Adding a difficulty slider
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; We have also added a difficulty slider, this allows players to play at various different levels of difficulty, ranging from easy, to normal, to hard.
## 4) Using an online API based database (https://jsonbin.io/)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; We have opted to use an online API based database. This allows our application to be run from several different servers at once while maintaining a shared database.
# Design Rationale
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; We decided to move the web application away from the MEAN stack and into webassembly using RUST, this is to ensure that we have a fast, reliable, and safe method of execution, while reducing the possibility of errors in the code. We also decided to move to an online database, we did this for 2 reasons. Firstly to allow multiple servers to run at once, and secondly, to provide fault tolerance, if one server crashes/dies, our data will not be compromised.
# Known Errors, Faults, Defects, etc.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Currently the only known fault is that if a user clicks twice in quick succession on the connect 4 board in human vs human mode, an animation error will occur and the first piece dropped will not be displayed. This defect was also present in the original solution provided. Also our toot otto computer logic could be improved upon.
# Remaining MEAN stack code
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The only remaining MEAN stack code is the drawing of the game board and pieces. 

# User Manual
### Steps
1. Download/clone the project either from github or the zip provided as submission
2. Navigate to the project directory and run the command:  **$ wasm-pack build**
3. Navigate to the www directory and run the command:  **$ npm install**
4. Still in the www directory run the command:  **$ npm run start **
5. Navigate to **localhost:8080** in your preferred web browser
6. Enjoy the good times playing your favorite games Connect4 or Toot&Otto

# Video
[![Connect4/Toot-Otto Demonstration Video](https://img.youtube.com/vi/rBwjQoU-GxU/0.jpg)](https://www.youtube.com/watch?v=rBwjQoU-GxU)
