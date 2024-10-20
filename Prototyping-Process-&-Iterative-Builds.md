# Core Concepts
For the COED3500 Website, the main features includes the following: 
* **Login & Multi-User Support:** Students can create unique accounts to distinguish between each other (This also includes support of adding staff)
* **Location-Based Course Sorting & Home Directory:** When students log into the application on campus, the backend automatically calculates the closest tutorial classroom for each course, and the closest distance courses will be displayed first. Students can access their classroom content, i.e. tutorial, lecture and assignment task sheet content in the homepage.
* **Collaborative Interface:** Students are given a Q&A platform where the tutorial sheet, lecture slides or assignment task sheets are displayed on screen and students can directly place questions onto the selected sheets. Other students can respond to questions posted.

## Login & Multi-User Support
The login page follows a general username password system and requires new users to create their accounts. Staff accounts are to be manually inserted into the system. Here is a preview of the finalised login and signup pages:

**Login**
![image](https://github.com/user-attachments/assets/4ccea75a-2e57-4fbf-9fbd-ae2da71b0218)
**Sign Up**
![image](https://github.com/user-attachments/assets/134f5d29-540f-404b-80f1-6c309fe1c744)

The team is aware of data privacy and data security as a concern, so ideally encryptions and/or hashing would make the login system secure and reliable. However, as the prototype is a low fidelity item the team decided not to incorporate encryption but advises that for future implementations of the product it is added.

After the pluralistic walkthrough, some users were not comfortable with the login UI due to the confusing nature of the login and signup buttons being identical, and believed it was harder to distinguish than they thought. Below is a screenshot of the previous version of the login page:
![image](https://github.com/user-attachments/assets/e70e1b47-b15d-4883-8bf1-83df6d01e3fa)

In response, the team decided to give visual priority to the login button and significantly change the signup button so users no longer will accidently click signup instead of login.
**Commit:** [Changes to Login UI](https://github.com/Thoemodachi/DECO3500/commit/06be5efbdc8f20de7b64f38b09594043e0566fd6)

## Location-Based Course Sorting & Home Directory

## Collaborative Interface
