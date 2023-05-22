1. **<span dir="">Introduction:</span>**

   <span dir="">The application maintains a consistent color theme, drawing inspiration from the hue of red bean, and utilizes a light background to minimize eye strain and establish a cohesive visual identity. The Dongle font is employed, albeit being relatively small in size, necessitating the use of a font size of 36px for most of the application's content to ensure clarity and legibility. In order to enhance accessibility and facilitate interaction across various screen sizes, clear navigation bar and prominently-sized icons and buttons are provided. Furthermore, the application is built upon a simplified template to ensure a user-friendly experience devoid of confusion.</span>
2. <span dir="">Landing Page:</span>

   <span dir="">The application's landing page features a concise introduction followed by a prominently displayed login button, facilitating user access to their account via Gmail authentication. Upon scrolling down, users are presented with additional information about the application, including its features, inspirational quotes, the number of users who have placed their trust in the application, and testimonials. Once successfully logged in via Gmail, users are redirected to the "All Courses" screen. It is important to note that the content and layout of the "All Courses" view may vary depending on the user's role as either a lecturer or a student.</span>
3. Lecturer view:
   1. Profile:

      <span dir="">The lecturer's profile page presents a comprehensive overview of their personal information, including their profile picture, full name, email, and faculty affiliation. Additionally, the page displays a list of all courses that the lecturer has taught or is currently teaching. Notably, the faculty information is an optional field that can be edited independently through the use of the "Edit" button located beneath the user's avatar.</span>
   2. Edit Profile:

      <span dir="">On the profile edit page, users are presented with the same set of information as displayed on the profile page. Notably, the faculty section allows users to input or delete their faculty information. Upon completing the modifications, users have the option to save the edited information by clicking the "Save" button. This action ensures that the changes made are preserved and updated in the user's profile. Conversely, users also have the choice to discard the changes by selecting the "Cancel" button. By clicking this button, any edits made will be disregarded, and the profile information will remain unchanged.</span>
   3. All Courses:

      <span dir="">On the "All Courses" page, a search bar is provided to enable lecturers to search for specific courses they wish to find. Adjacent to the search bar, the "Create" button allows lecturers to create their own classes. Upon entering the course name and clicking the "Create" button, the page will redirect to the "Course Detail" screen, providing comprehensive information about the selected course.</span>

      <span dir="">Below the search bar and "Create" button, the courses are listed in the form of "Course Cards." Each card displays the name of the course, the number of participants enrolled, and the associated major and intake of students. By clicking on a specific course card, users are redirected to the "Course Detail" screen, which offers more detailed information about the selected course.</span>
   4. Courses Detail:

      <span dir="">The "Course Detail" screen provides a comprehensive view of all the relevant details pertaining to the selected course. This screen features a dedicated navigation bar that offers different sections, including "General," "Participants," "Grades," and "Exercises," allowing users to easily access specific information within the course.</span>

      <span dir="">The "General" section encompasses essential information such as the course description, syllabus, schedule, and any additional resources related to the course. It provides an overview of the course's objectives, topics covered, and any relevant announcements or updates.</span>

      <span dir="">In the "Participants" section, users can find a list of students enrolled in the course. This section may include details such as their names, email addresses.</span>

      <span dir="">The "Grades" section provides a breakdown of the grading system used in the course. It may display the weightage of various assessments or assignments, along with the corresponding grading criteria. This section allows instructors and students to monitor and track their performance throughout the course.</span>

      <span dir="">Lastly, the "Exercises" section is dedicated to course-related activities or exercises. </span>

      <span dir="">The navigation bar enables users to easily switch between these sections, allowing for efficient navigation and retrieval of specific course information on the "Course Detail" screen.</span>
      1. General:

         <span dir="">Within the "General" section of the course detail page, there is a button labeled "Announce something." When this button is clicked, a popup window appears, allowing the user to create and post an announcement. The popup window includes fields for the announcement title, due date (if applicable), the content of the announcement, and the option to attach a file if necessary.</span>

         <span dir="">Adjacent to the announcement creation pop-up, on the right-hand side, there is a small box that displays a randomly generated class code. This class code serves as a unique identifier for the course and facilitates student enrollment.</span>
      2. Exercise:

         <span dir="">Within the "Exercises" section, there is a button labeled "Create" specifically designed for lecturers to create exercises for their courses. Clicking on this button triggers a pop-up window where lecturers can input exercise details such as the exercise description, due date and any accompanying materials or resources. </span>

         <span dir="">Upon entering all the required fields, clicking the "Post" button will add the exercise below the "Create" button, making it visible to students. By clicking on the exercise,  lecturers will be redirected to the "Exercise Detail" screen.</span>
      3. Participants:

         <span dir="">The "Participants" section displays information about the course participants, including the lecturer's name and the total number of participants, as well as the participants' names.The names of individual participants are listed alongside an envelope icon, which, when clicked, facilitates direct communication via email.</span>

         <span dir="">Moreover, by clicking on a participant's name, users are redirected to the respective individual's profile page.</span>
      4. Grade:

         <span dir="">In the "Grades" section, a database table is utilized to present the grading information of students' exercise scores. The first column of the table displays the names of the participants and their "Overall Grade," showcasing the average score of each student across all exercises. The table incorporates sorting capabilities, enabling the lecturer to arrange the data based on either the scores or the alphabetical order of the names.</span>

         <span dir="">Adjacent to the participants' names, there is a "Total Exercises" column that indicates the number of exercises completed by each student out of the total number of exercises available.</span>

         <span dir="">The table further includes a dedicated section for exercise scores. As the lecturer adds new exercises, additional columns dynamically appear within this section, accommodating the new exercise scores for each student.</span>
   5. Exercise Detail:

      <span dir="">In the "Exercise Detail" screen, the top left corner displays the name of the course to indicate which course the exercise belongs to. Below that, the exercise name is shown, accompanied by two buttons allowing the lecturer to delete or edit the exercise properties. These properties include the due date, maximum points, exercise information, and any associated files.</span>

      <span dir="">Within this screen, the lecturer can access essential statistics related to the exercise. The total number of submissions received is displayed compared to the total number of students assigned to the exercise. Additionally, the average score achieved by students for this exercise is provided.</span>

      <span dir="">The screen also features a table that presents detailed information about student submissions. The table includes columns for student name, ID, submission time, submission status (color-coded based on whether it was on time, late, or missing), submitted files, and student grades. The status colors may vary, with black representing on-time submissions, yellow indicating late submissions, and Bordeaux indicating that the deadline has passed and the student has not submitted the exercise yet.</span>

      <span dir="">Below this table, an additional edit button is provided, allowing the lecturer to make adjustments to the grades assigned to individual students.</span>
4. Students view:
   1. Profile:

      <span dir="">The student profile screen bears similarities to the lecturer profile but with distinct differences in the information displayed. It includes the student's profile picture, full name, student ID, major, intake, email, and phone number. It's worth noting that the information regarding major, intake, email, and phone number is not automatically populated but requires the student to enter the details themselves. This can be done through the use of an "Edit" button located beneath the user's avatar. This functionality empowers students to update their profile information as needed, ensuring the accuracy and customization of their personal details.</span>
   2. Edit Profile:
   3. All Courses:

      <span dir="">Upon selecting the "Courses" option from the navigation bar, students will be redirected to the "All Courses" screen. This screen shares a similar template with the lecturer view, but includes certain distinct properties catering specifically to students. Positioned next to the search bar is a "Sort" button, allowing students to arrange the displayed courses based on criteria such as course name, lecturer name, or semester. Adjacent to the "Sort" button is the "Join Course" button, enabling students to enroll in a course by entering the class code. Upon clicking the "Join" button, a pop-up window appears, prompting students to input the class code and confirm their enrollment.</span>

      <span dir="">Similar to the lecturer view, course cards are utilized to present the courses. These course cards display the course name, the respective lecturer, and the semester of the course. By selecting a course card, students are redirected to the corresponding "Course Detail" screen.</span>
   4. Lecturers:

      <span dir="">When the user taps on the "Lecturer" option on the navigation bar, they are redirected to the "Lecturer" screen. On this screen, all the names of the lecturers are displayed, divided by their faculty. Each name is accompanied by an envelope button. When the user clicks on a lecturer's name, they are redirected to the corresponding lecturer's profile page. Clicking on the envelope button displays the lecturer's email address.</span>
   5. Courses Detail:

      <span dir="">When a user clicks on a course card, they will be redirected to the course-specific screen. This screen features its own navigation bar, which includes different sections: "General," "Participants," and "Exercise."</span>

      <span dir="">In the "General" section, users can view and access all course announcements, providing them with important updates and information related to the course.</span>

      <span dir="">The "Participants" section displays relevant details about the course participants, including the lecturer's name and contact information. It also lists the names of all the participants enrolled in the course, along with options to contact them.</span>

      <span dir="">The "Exercise" section presents a comprehensive overview of all the exercises or assignments available within the course.</span>
      1. General:

         <span dir="">In the "General" section of the course detail screen, all course announcements are displayed. If the announcement pertains to an exercise, clicking on it will redirect the student to the exercise detail screen.</span>
      2. Participants:

         <span dir="">The "Participants" section maintains consistency across both the student and lecturer views. It displays the names of all participants enrolled in the course, including the lecturer, and provides their respective contact information for easy communication.</span>
      3. Exercise:

         <span dir="">In the exercise section, there are individual blocks that contain the name of the exercise, its due date, a checkbox that is ticked when the exercise is submitted, and the grade received for the exercise (if any, otherwise it will display "N/A"). Clicking on the exercise block will redirect the student to the exercise detail screen.</span>
5. Exercise Detail:

   <span dir="">In the exercise detail screen, located at the top left corner, the course name and lecturer's name are displayed to indicate the course to which the exercise belongs. Below that, the exercise name, maximum points, due date, and exercise information are provided. Any associated files related to the exercise are also included in this section.</span>

   <span dir="">Adjacent to the exercise details, there is a box where students can upload their work. By clicking on the upload icon button, students can select and upload their files into the system. Upon submission, the uploaded file will appear in the designated box, indicating that it has been successfully saved.</span>

   <span dir="">Towards the bottom of the screen, a feedback box is available. If a grade has been assigned for the exercise, it will be displayed here. Additionally, the lecturer may provide feedback regarding the student's exercise, which will also be shown in this section if applicable.</span>