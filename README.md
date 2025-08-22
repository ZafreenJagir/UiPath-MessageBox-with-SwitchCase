# Exercise 2 : Welcome message in Message box with IF Condition and Switch case

### NAME : ZAFREEN J
### REGISTER NUMBER : 212223040252

# Aim:
To get a user’s name as input and display a personalized welcome message using a Switch Case activity in UiPath. If the name is "RAM", display "Welcome Mr. Ramachandran"; otherwise, display "Welcome <Given Name>". Different messages can be added for other specific names using the Switch Case.

# Procedure:
Open UiPath Studio and create a new Sequence.

Use an Input Dialog Activity:

Title: Enter Name
Label: Please enter your name

Add a Switch Activity:
TypeArgument: String

Define Cases in Switch:
Case "RAM" → Use a Message Box Activity: "Welcome Mr. Ramachandran"

Default Case → Message Box: "Welcome " + userName

Run the Workflow and test with different names to see the corresponding messages.

# Output:

<img width="757" height="393" alt="image" src="https://github.com/user-attachments/assets/013f246c-b2fa-4c0f-8b22-ff13d00910fa" />





<img width="1126" height="823" alt="image" src="https://github.com/user-attachments/assets/7ebb8862-a479-49bb-a7c6-05c9faeeff9a" />





<img width="1096" height="803" alt="image" src="https://github.com/user-attachments/assets/4a5b4472-689a-44ff-8bfa-1db6beff742d" />





<img width="1023" height="763" alt="image" src="https://github.com/user-attachments/assets/7f0cb9a1-737d-4a61-a3c2-0640066acad7" />


# Result:
The UiPath workflow successfully demonstrates how to take user input and display a personalized message using the Switch Case activity. 


