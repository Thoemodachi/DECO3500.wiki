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

For Future Implementation, Real-Time Multi-User functionality can be achieved with the use of websockets in JavaScript (It was attempted but failed to fully implement, hence simulated). Encryption of Data is also another addition that would make the product reliable.

## Location-Based Course Sorting & Home Directory
When students are studying in classrooms, the most relevant course will be displayed first and all other courses are displayed from least to longest distances away from the student's location. When the user is off-campus, courses are displayed in no certain order.
![image](https://github.com/user-attachments/assets/d6e52725-54f0-42e9-a78b-82d381b899b5)

The initial design of the home page and navigation system was carried through. After the Simulated Evaluation/Observation, users had difficulty navigating course content, hence location-based course sorting was implemented. **Commit:** [Location-Based Course Sorting](https://github.com/Thoemodachi/DECO3500/commit/224e8425b467cbee88a24f4a334c148fe0f3b39d)

Raw URL: https://github.com/Thoemodachi/DECO3500/commit/224e8425b467cbee88a24f4a334c148fe0f3b39d

**Initial Plan:**
![image](https://github.com/user-attachments/assets/ecffec99-b722-4c41-a1ab-e2f718eee28b)

After the Pluralistic Walkthrough, we learned that users were not happy with the UI not being visually responsive. Before hand, navigating through the files in the home page was very stagnant due to the lack of response from clicking each button. Users found that it was unclear what they were selecting and which type of file they were selecting, i.e. there is the Learning Resources and Assessments tab and students were having trouble remembering which tab they were on without visual indicators they already selected an option. To view the old navigation system, go to the repository code and navigate to main -> video showcases, and watch draft_multiuser.m4v. Otherwise, here are screenshots of the old UI:
![image](https://github.com/user-attachments/assets/60437679-857d-4db4-a303-9b71614a1074)

In response, the final iteration added responsive buttons and some shades of colours were changed to distinguish different categories, notably Learning Resources and Assessments tabs. Whenever users navigate through the folders, the currently selected folder will have a boldening to identify the currently selected folder, also selecting Learning Resources or Assessments change colour when selected. These changes ensure students know when and what they select whenever they click anything on the home page:
![image](https://github.com/user-attachments/assets/53f84d05-838d-4504-9bac-5d3f47e7586c)
**Commit:** [Changes to Home Page](https://github.com/Thoemodachi/DECO3500/commit/347adcde0f873ac6e53cfe76258e783ea0d9879b)

Raw URL: https://github.com/Thoemodachi/DECO3500/commit/347adcde0f873ac6e53cfe76258e783ea0d9879b

## Collaborative Interface
Initial Idea: We wanted a whiteboard to draw and annotate all over tutorial sheets, lecture slides and assignment task sheets.
![image](https://github.com/user-attachments/assets/9ad8729e-42cf-4afb-8326-6ac03545c0b1)

The idea was developed, and users could draw simple drawings and add questions for each respective drawing:
![image](https://github.com/user-attachments/assets/f08b3f40-ff16-4d7c-8159-0b8c48f0787e)

**Commit:** [First Iteration of Prototype](https://github.com/Thoemodachi/DECO3500/commit/f0e2bcb947545a804fcdd2bab6ff824e7c150a29)

Raw URL: https://github.com/Thoemodachi/DECO3500/commit/f0e2bcb947545a804fcdd2bab6ff824e7c150a29

Although the prototype was mostly functional, throughout the Simulated Evaluation/Observation, students did not find the drawing system useful and intuitive. It was also found students would mainly use the drawing tool to identify a general area of the content they circle as the area of question. Many UI changes were necessary too, as mentioned in the observation notes.

**Changes made from 1st Iteration of Prototype:**

* Larger PDF Rendering: the PDF displayed for each work sheet was too small. **Commit:** https://github.com/Thoemodachi/DECO3500/commit/d8de32adcfc4e1deaed72c1bc74bced9939797e9
* Swapped drawing system to marker system: markers would be a simpler system for students to learn and understand **Commit:** https://github.com/Thoemodachi/DECO3500/commit/a852d3cd74c94bd8611ba7b059f0faa3d82a540d
* Hide Button Moved: originally was located too far away from comment filtering feature, moved to be directly next to filters. **Commit:** https://github.com/Thoemodachi/DECO3500/commit/743e65e1f903301179652027dc830a621626edad
* Tutorial: to improve navigation as a whole, an optional tutorial pops up when signing in for the first time. **Commit:** https://github.com/Thoemodachi/DECO3500/commit/3163446fd46da855948e05c362fa031d2a4aa605

Here is a screenshot from draft_showcase.m4v found in main -> video showcases in the repository, showing the outcome of applying the first changes (The PDF adjustment is not seen in this screenshot):
![image](https://github.com/user-attachments/assets/50555205-10bb-49c0-b14a-04dd8ab82fc6)


**PDF Size Adjustment:**
![image](https://github.com/user-attachments/assets/5f15ae7e-ba3c-47a4-be98-bb285e54f69d)


**Changes made to 2nd Iteration**
After conducting the Pluralistic Walkthrough, the marker system found success compared to the previous whiteboard drawing system. However, the following changes were requested by users:
* Changing colours when selecting categories: markers should indicate specific categories and should change if I change the category. **Commit:** https://github.com/Thoemodachi/DECO3500/commit/6e9f5972c447764440b6ec7c62111f255e469e60
* Upvoting System: Students can upvote replies that they like, and the best answers will appear first. (Simulated: https://youtu.be/KJoRz-eURx8?t=108)

Final Look at the Collaboration Aspect:

**Commenting System**
![image](https://github.com/user-attachments/assets/567f2ab6-f457-4bb9-888e-15778840a45b)

**Multi-User Interaction:**
[![Watch the video](https://img.youtube.com/vi/KJoRz-eURx8/0.jpg)](https://youtu.be/KJoRz-eURx8?t=57)

Raw URL: https://youtu.be/KJoRz-eURx8?t=57

# Future Directions:
Some ideas to better the prototype for future iterations includes:
* Further research into improving the Q&A filtering system: further evaluating what additional categories students may want
* Q&A Downvoting: if a student's answer is not correct or someone disagrees, how will students effectively highlight concerns?
* Course Search Bar: allow for manual search of courses for students not working on campus
* Support for Past Paper Collaboration: UQAttic is famously known for collaboration for exam preparation, allow for integrated exam support.
