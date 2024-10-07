# **Idea Brainstorming**(Based on [Stand Up 1 ‐ Conducting Interviews and Proposing Solution](https://github.com/Thoemodachi/DECO3500/wiki/Stand-Up-1-%E2%80%90-Conducting-Interviews-and-Proposing-Solution)) :
* **Theodore Kim**:

Summary: A web application supported by blackboard, where you can watch uni lectures but on the side of teh screen you have a timestamp-based (in real time aligned with each minute of the lecture) discussion board for each second of the lecture (example: python lecture talks about how to make basic functions at minute 10:30, you can ask: I dont understand what a parameter is), and other students/staff can answer the questions. Each question is linked to a timestamp on the lecture, and after maybe 30 seconds the question disappears. This idea aims to increase understanding of online lectures, targeted towards students who cannot attend physical or online lectures on the day of the recordings. Why? They miss out on asking questions in class due to being absent.

* **Xuanrui Zhou**:

A application can track and manage procrastination, this application can automatically statistics the time and study progress and will also automatically send to your study group that everyone can see your study progress.(It means if you want to make your data beautiful, you have no other way except force yourself you study hard)
Example: You can set your entertainment application use time no more than 2 hours a day, if you use  entertainment application like instrgram reached 2 hours, it will first automatically lock down all the entertainment application on your phone (don’t worry about some application that maybe as entertainment but we use it for study, we can set our black and white name list). Then if you really want to use it, you can ask for unlock, then you can continue to use. But at the end of the day, like 22:00, this application will automatically statistics the study process data and send to your study groups(a group of learners who learning basically same thing or same major), So you can’t fake the data and lie yourself you learn many things but in fact you spend a day on entertainment.
Aim: This application aims to force people to study hard adn manage procrastination by monitoring time spent on entertainment applications, help reduce it and also taking advantage of people’s desire to show off good-looking and perfect data in front of others and force them to face themselves real work status and results by automatically statistics study data and study process to publish on study groups(these data can’t be changed by users)

* **Wengan Li**:

AI-based personalized programming learning platform: 
This platform leverages artificial intelligence to create a customized learning experience for students based on their individual needs, interests, and skill levels in programming. It offers a dynamic, adaptive learning path that adjusts in real-time, ensuring students are neither overwhelmed by advanced concepts nor held back by basic material.
> * Key features:
> > 1. Personalized learning paths: Upon registration, assess students' programming skill levels, areas of interest, learning styles, and goals through questionnaires, tests, or AI analytics. Based on this info, create a personalized learning path for each user/student.
> > 2. Smart Recommendations.
> > 3. Instant Feedback and Guidance.
> > 4. Project-Based Learning.
> > 5. Learning Analytics.
> > 6. Virtual Mentorship.
> > 7. Collaborative Learning (social): The platform encourages students to engage with one another through an integrated online learning community. Collaboration is a key aspect of effective learning, especially in programming, where teamwork, problem-solving, and peer learning are vital to developing skills. The community aspect allows students to not only learn from AI-generated resources but also to benefit from the collective knowledge and experiences of their peers.

* **Kun-En Hsieh**:

Create a collaborative learning platform for each course, where students can discuss the challenges they encounter and share solutions. Contribution points will be recorded, and the more a student contributes, the more they will have opportunities to learn with peers who have similar levels of contribution, thereby enhancing their motivation to study.

* **Tsung-Yao Chang**:

Based on my interview results, respondents often feel confused when reading learning materials or assignment guidelines. They hope to have a more direct and immediate way to discuss with peers or teaching assistants, not limited to discussion forums (e.g., ED).
My vision is to create an interactive whiteboard that displays course content, where users can mark specific areas of confusion, such as sentences, and raise questions. Other students or teaching assistants in the class can intuitively locate these marked issues and engage in discussions with each other.


***

# **Concept**:
According to Tsung-Yao Chang’s idea:

Developing an interactive, real-time collaborative tool that displays course content, allowing students to actively engage with learning materials. Users can mark specific areas of confusion, such as particular sentences or sections, and raise questions directly within the document. Other students and teaching assistants in the same class can quickly identify these highlighted issues and participate in discussions, facilitating a more collaborative and supportive learning environment.

* **Features**:
1. PDF file is in the middle of screen, should be the PDF with task sheet, tutorial sheet, etc
2. Post-it notes to ask questions, users can answer underneath
3. Hotbar for tools; can add post-it notes (to ask questions)
4. Linked to blackboard
* **Justification**:
> 1. Some people are not up to date with work (Work or procrastination [not attending lectures or too lazy])
> 2. **Benefits of this solution**:
> > a. Can annotate all course content with questions + answers, so whenever students look at any lecture, tutorial or assignment resources, many of the FAQ will be accessible.

> > b. Most of the time, questions are asked in ed discussion board, but with a visually annotated document, you can specify and locate the exact section of documents that needs elaboration.
> 3. **Limitations**: 
> Accuracy of responses will vary depending on who is actually answering the questions on shared documents
> There is a big assumption that many users will ask AND answer questions, if there are too many questions and noone answers, the system is flawed.

***

# **Target Audience**:
Students in the UQ EAIT Faculty primarily use the Blackboard platform to access course materials and have concerns about the content of the documents.

***

# **User Feedback of the Concept**: 
1. **Question Management and Prioritization**
> * Question Prioritization: Implement a ranking system for important or common questions to help users navigate.
> * Upvoting and Prioritization: Allow users to upvote common or urgent questions to prioritize responses.
> * Check for Duplicate Questions: Before adding new questions, check for similar ones to avoid redundancy.
2. **Quality Control and Responses**
> * Quality Control of Answers: Introduce an endorsement or rating system (like Stack Overflow) to upvote or validate high-quality answers.
> * Differentiating Staff and Peer Responses: Clearly show staff endorsements of peer answers to validate contributions.
> * Scheduled Sessions with Staff: Schedule Q&A sessions where staff or TAs review and answer questions within a set timeframe.
3. **Notification System**
> * Response Notifications: Add notifications for when questions are answered or updated.
> * Topic Update Alerts: Inform users of updates related to the topics they’ve marked.
4. **Question Categorization and Tagging**
> * Categories and Tags: Let users categorize or tag questions to improve searchability and usability.
> * Search and Tagging Functionality: Implement a search bar and tag system to help users find relevant questions quickly.
5. **Collaboration Features**
> * Collaboration Mode: Enable real-time document editing and annotation for group projects or study sessions.
> * Real-time Collaboration on Post-its: Ensure live updates on post-its and responses, with version control for tracking changes.
6. **Visual and Organizational Enhancements**
> * Post-it Customization: Allow users to change the color, size, and placement of post-its for better visual organization.
> * Visual Media Support: Enable users to upload images or diagrams, useful for subjects needing visual explanations.
7. **User Experience Enhancements**
> * Anonymity Option: Provide anonymous posting options to encourage more participation.
> * Dark Mode and Accessibility: Add features like dark mode and adjustable font sizes for better user experience and accessibility.
> * Gamification: Introduce badges or rewards to incentivize active participation in asking and answering questions.
8. **Integration with University Resources**
> * Integration with UQ Resources: Embed links to lecture slides, readings, or assignments directly in post-its for quick reference.
> * Integration with LMS: Connect with UQ’s Learning Management System (e.g., Blackboard) for seamless access to course materials.
9. **Additional Features**
> * Community Guidelines: Encourage respectful and thoughtful collaboration by establishing clear community guidelines.
> * Progress Tracking: Track which questions students have asked or answered to provide a sense of accomplishment.

