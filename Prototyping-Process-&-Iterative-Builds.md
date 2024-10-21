# Core Concepts
For the COED3500 Website, the main features includes the following: 
* **Login & Multi-User Support:** Students can create unique accounts to distinguish between each other (This also includes support of adding staff)
* **Location-Based Course Sorting & Home Directory:** When students log into the application on campus, the backend automatically calculates the closest tutorial classroom for each course, and the closest distance courses will be displayed first. Students can access their classroom content, i.e. tutorial, lecture and assignment task sheet content in the homepage.
* **Collaborative Interface:** Students are given a Q&A platform where the tutorial sheet, lecture slides or assignment task sheets are displayed on screen and students can directly place questions onto the selected sheets. Other students can respond to questions posted.

To watch the full functionality of the features, click this video: [Click Me](https://www.youtube.com/watch?v=KJoRz-eURx8)

Raw URL: https://www.youtube.com/watch?v=KJoRz-eURx8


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
![image](https://github.com/user-attachments/assets/fc0c850a-24e5-4f50-8cd0-e1d978b31e49)

**Commit:** [Changes to Login UI](https://github.com/Thoemodachi/DECO3500/commit/06be5efbdc8f20de7b64f38b09594043e0566fd6)

Raw URL: https://github.com/Thoemodachi/DECO3500/commit/06be5efbdc8f20de7b64f38b09594043e0566fd6

## Location-Based Course Sorting & Home Directory
When students are studying in classrooms, the most relevant course will be displayed first and all other courses are displayed from least to longest distances away from the student's location. When the user is off-campus, courses are displayed in no certain order.
![image](https://github.com/user-attachments/assets/d6e52725-54f0-42e9-a78b-82d381b899b5)

Initial Plan:

After the Pluralistic Walkthrough, we learned that users were not happy with the UI not being visually responsive. Before hand, navigating through the files in the home page was very stagnant due to the lack of response from clicking each button. Users found that it was unclear what they were selecting and which type of file they were selecting, i.e. there is the Learning Resources and Assessments tab and students were having trouble remembering which tab they were on without visual indicators they already selected an option. To view the old navigation system, go to the repository code and navigate to main -> video showcases, and watch draft_multiuser.m4v. Otherwise, here are screenshots of the old UI:
![image](https://github.com/user-attachments/assets/60437679-857d-4db4-a303-9b71614a1074)

In response, the final iteration added responsive buttons and some shades of colours were changed to distinguish different categories, notably Learning Resources and Assessments tabs. Whenever users navigate through the folders, the currently selected folder will have a boldening to identify the currently selected folder, also selecting Learning Resources or Assessments change colour when selected. These changes ensure students know when and what they select whenever they click anything on the home page:
![image](https://github.com/user-attachments/assets/53f84d05-838d-4504-9bac-5d3f47e7586c)
**Commit:** [Changes to Home Page](https://github.com/Thoemodachi/DECO3500/commit/347adcde0f873ac6e53cfe76258e783ea0d9879b)

Raw URL: https://github.com/Thoemodachi/DECO3500/commit/347adcde0f873ac6e53cfe76258e783ea0d9879b

## Collaborative Interface
this is main, this went under multiple functional changes
