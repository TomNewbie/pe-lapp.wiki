### Functional Requirements (in the form of user stories): 

## As a Student, I can:

1. Join Course
2. Submit solution
3. Track course progress

## As a Lecturer, I can:

1. Create new Course
2. Modify Course
3. Track student activities
4. Evaluate student performace
5. Upload exercise
6. Modify exercise
7. Delete exercise
8. Upload materials
9. Modify materials
10. Modify grade


## As a User (Student and Lecturer), I can:

1. Log in
2. Log out
3. Find contact information
4. Send message
5. Display my Course
6. Search Course






## Use case

![usecase6](uploads/c52166966fbcc9b6f9ba5d7c5bc2044f/usecase6.png)

### Actor: Lecturer

#### 1. Create Course:

| Use Case ID       | Create Course_1    |
| ----------------- | ------------------ |
| Use Case Name     | Create Course      |
| Created By        | Minh Quan          |
| Date Created      | 28/02/2023         |
| Last Updated By   | Quan Nguyen Le Anh |
| Date Last Updated | 05/03/2023         |

| Actors               | Lecturer                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------------- | 
| Description          | Lecturer creates course for students to join                                                       |
| Trigger              | Lecturer clicks the “Create Course” button                                                         |
| Preconditions        | The lecturer is logged in to the site with their account.                                          |
|                      | The lecturer has the necessary permissions to create a course.                                     |
|                      | The lecturer has all the necessary information and materials to create the course.                 |
| Postconditions       | The course is created and published on the site.                                                   |
|                      | The lecturer can edit or update the course information at any time.                                |
|                      | The lecturer can delete the course if necessary.                                                   |
| Priority             | high                                                                                               |
| Normal Flow          | 1. The lecturer navigates to the "Create Course" page.                                             |
|                      | 2. The lecturer fills in the required information for the course, including the course             | title, description, objectives, and materials. |
|                      | 3. The lecturer adds a course image or video to make the course more attractive to                 | potential students.                            |
|                      | 4. The lecturer saves the course information.                                                      |
|                      | 5. The course is now published and available for students to join.                                 |
| Alternative Flows    | Alternative Flow 1: The lecturer cancels the creation of the new course                            |
|                      | 1. The lecturer decides to cancel the creation of the new course                                   |
|                      | 2. The lecturer clicks the “Cancel” button                                                         |
|                      | 3. Confirmation box is shown                                                                       |
|                      | 4. The creation of the new course is canceled and the lecturer is redirected back to the home page |
| Exceptions           | The lecturer encounters an error when creating the new course.                                     |
|                      | 1. An error occurs while creating the course (such as missing information or invalid data)         |
|                      | 2. The system prompts the lecturer to correct the errors before publishing the new course.         |
| Special Requirements |                                                                                                    |
| Notes and Issues     |                


![create-course](uploads/3793321231b6537ad03c33ecfec5ddb2/create-course.png)


#### 2. Modify Course:

| Use Case ID       | Modify Course_2      |
| ----------------- | -------------------- |
| Use Case Name     | Modify Course        |
| Created By        | Minh Quan            |
| Date Created      | 28/02/2023           |
| Last Updated By   | Nguyen Le Hoang Dang |
| Date Last Updated | 28/03/2023           |

| Actors               | Lecturer                                                                                                                                            |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description          | Lecturer modifies the Course to reflect changes in the course content, structure, or schedule                                                       |
| Trigger              | Lecturer clicks the “Modify Course” button                                                                                                          |
| Preconditions        | The lecturer must be logged in to the learning system.                                                                                              |
|                      | The lecturer must have permission to modify the course.                                                                                             |
| Postconditions       | The course has been modified to reflect the lecturer's changes, or remains unchanged if modifications were not saved.                               |
|                      | Students enrolled in the course can access the updated course information.                                                                          |
| Priority             | medium                                                                                                                                              |
| Normal Flow          | 1. The lecturer selects the course they wish to modify from the list of courses available to them.                                                  |
|                      | 2. The lecturer navigates to the course editing interface within the learning system.                                                               |
|                      | 3. The lecturer makes the necessary changes to the course content, structure, or schedule, using the editing tools provided by the learning system. |
|                      | 4. The lecturer saves the changes to the course.                                                                                                    |
|                      | 5. The learning system confirms that the changes have been saved and updates the course information accordingly.                                    |
| Alternative Flows    | Alternate Scenario 1: lecturer cancels course modifications.                                                                                        |
|                      | 1. The lecturer decides not to make the changes to the course after all.                                                                            |
|                      | 2. The lecturer navigates away from the course editing interface without saving any changes.                                                        |
|                      | 3. The learning system confirms that no changes were made to the course.                                                                            |
| Exceptions           | Lectuer encounters an error when trying to modify the course.                                                                                       |
|                      | 1. The lecturer receives an error message when attempting to save changes to the course.                                                            |
|                      | 2. The learning system provides the lecturer with information about the error and suggestions for resolving it.                                     |
|                      | 3. The lecturer makes the necessary changes to resolve the error and tries again to save the modifications to the course.                           |
| Special Requirements |                                                                                                                                                     |
| Notes and Issues     |                                                                                                                                                     |



![modify-course](uploads/e2c6c5edc15df96a6d989c4c6fe8984b/modify-course.png)


#### 3. Upload materials

| Use Case ID       | Upload materials_3   |
| ----------------- | -------------------- |
| Use Case Name     | Upload materials     |
| Created By        | Minh Quan            |
| Date Created      | 28/02/2023           |
| Last Updated By   | Nguyen Le Hoang Dang |
| Date Last Updated | 05/03/2023           |

| Actors               | Lecturer                                                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Description          | Lecturer can upload materials to the Course                                                                                    |
| Trigger              | Lecturer clicks the “Upload Material” button                                                                                   |
| Preconditions        | The lecturer must be logged in to the learning system.                                                                         |
|                      | The lecturer must have permission to upload materials.                                                                         |
|                      | The course is already existed.                                                                                                 |
| Postconditions       | The material has been uploaded to the learning system and can be accessed by the lecturer and students enrolled in the course. |
| Priority             | high                                                                                                                           |
| Normal Flow          | 1. The lecturer selects the course they wish to upload materials for from the list of courses available to them.               |
|                      | 2. The lecturer navigates to the materials upload interface within the learning system.                                        |
|                      | 3. The lecturer selects the type of material they wish to upload (e.g., document, video, audio).                               |
|                      | 4. The lecturer selects the file they wish to upload from their computer or other device.                                      |
|                      | 5. The lecturer adds a title and description for the material.                                                                 |
|                      | 6. The lecturer clicks the "upload" button.                                                                                    |
|                      | 7. The learning system confirms that the file has been uploaded.                                                               |
| Alternative Flows    | Alternate Scenario 1: lecturer cancels material upload.                                                                        |
|                      | 1. The lecturer decides not to upload the material after all.                                                                  |
|                      | 2. The lecturer navigates away from the materials upload interface without uploading any files.                                |
|                      | 3. The learning system confirms that no files were uploaded.                                                                   |
| Exceptions           | Lecturer encounters an error when trying to upload materials.                                                                  |
|                      | 1. The lecturer receives an error message when attempting to upload the file.                                                  |
|                      | 2. The learning system provides the lecturer with information about the error and suggestions for resolving it.                |
|                      | 3. The lecturer makes the necessary changes to resolve the error and tries again to upload the file.                           |
| Special Requirements |                                                                                                                                |
| Notes and Issues     |                                                                                                                                |

For uploading materials and modifying materials requirement, the sequence diagrams are similar to modifying course requirements, so I don’t draw those.

#### 4. Modify Material:

| Use Case ID       | Modify Material_4    |
| ----------------- | -------------------- |
| Use Case Name     | Modify Material      |
| Created By        | Minh Quan            |
| Date Created      | 28/02/2023           |
| Last Updated By   | Nguyen Le Hoang Dang |
| Date Last Updated | 05/03/2023           |

| Actors               | Lecturer                                                                                                                    |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Description          | Lecturer can modify the materials that he/she has uploaded before                                                           |
| Trigger              | Lecturer clicks the “Modify” button                                                                                         |
| Preconditions        | There exists a material in the first place                                                                                  |
|                      | The lecturer must be logged in to the learning system.                                                                      |
|                      | The lecturer must have permission to modify materials.                                                                      |
| Postconditions       | The materials are modified and updated so that all students can see them                                                    |
|                      | The lecturer can update the link to the material in the course content or share it with students via another method.        |
| Priority             | high                                                                                                                        |
| Normal Flow          | 1. The lecturer selects the course they wish to modify materials for from the list of courses available to them.            |
|                      | 2. The lecturer navigates to the materials editing interface within the learning system.                                    |
|                      | 3. The lecturer selects the material they wish to modify.                                                                   |
|                      | 4. The lecturer makes the necessary changes to the material using the editing tools provided by the learning system.        |
|                      | 5. The lecturer saves the changes to the material.                                                                          |
|                      | 6. The learning system confirms that the changes have been saved and updates the material information accordingly.          |
| Alternative Flows    | Alternate Scenario 1: Lecturer cancels material modifications.                                                              |
|                      | 1. The lecturer decides not to make changes to the material after all.                                                      |
|                      | 2. The lecturer navigates away from the materials editing interface without saving any changes.                             |
|                      | 3. The learning system confirms that no changes were made to the material.                                                  |
| Exceptions           | Lecturer encounters an error when trying to modify materials.                                                               |
|                      | 1. The lecturer receives an error message when attempting to save changes to the material.                                  |
|                      | 2. The learning system provides the lecturer with information about the error and suggestions for resolving it.             |
|                      | 3. The lecturer makes the necessary changes to resolve the error and tries again to save the modifications to the material. |
| Special Requirements |                                                                                                                             |
| Notes and Issues     |                                                                                                                             |

For uploading materials and modifying materials requirement, the sequence diagrams are similar to modifying course requirements, so I don’t draw those.

#### 5. Track Students’ Activities:

| Use Case ID       | Track Students’ Activities_5 |
| ----------------- | ---------------------------- |
| Use Case Name     | Track Students’ Activities   |
| Created By        | Minh Quan                    |
| Date Created      | 28/02/2023                   |
| Last Updated By   | Quan Tran Nguyen Minh        |
| Date Last Updated | 07/04/2023                   |

| Actors               | Lecturer                                                                                                                                 |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Description          | Lecturer can track student’s activities by seeing whether student submits exercise on time or late or not do homework                    |
| Trigger              | Lecturer clicks the “Track Activities” button                                                                                            |
| Preconditions        | There must be a table called “Submission” table in Database, which holds information about: Student’s id, Submitted file, Submitted Time |
| Postconditions       | Lecturer knows who submits exercise on time, and who submits exercise late and who did not do homework                                   |
| Priority             | high                                                                                                                                     |
| Normal Flow          | 1. Teacher clicks the “Track Activities” button                                                                                          |
|                      | 2. The system gets the ID of Students who have already submitted Exercise from Database                                                  |
|                      | 3. The system gets submitted time of that Student from Database                                                                          |
|                      | 4. The System gets the Due Time of the Exercise from Database                                                                            |
|                      | 5. The System compares the Submitted Time and Due Time                                                                                   |
|                      | 6. The System creates a table to list ID, Student’s name, Submission Status (On time, Late, Not Submit)                                  |
| Alternative Flows    |                                                                                                                                          |
| Exceptions           | At step 2, if no ID, then label that Student to be “Not Submit”                                                                          |
|                      | At step 5, if Submitted Time <= Due Time, then label that Student to be “On Time”                                                        |
|                      | At step 5, if Submitted Time > Due Time, then label that Student to be “Late”                                                            |
| Special Requirements |                                                                                                                                          |
| Notes and Issues     |                                                                                                                                          |


![track-activity__1_](uploads/36256479f618fa21c5c282611052b6dc/track-activity__1_.jpeg)


#### 6. Upload exercise

| Use Case ID       | Upload exercise_6     |
| ----------------- | --------------------- |
| Use Case Name     | Upload exercise       |
| Created By        | Minh Quan             |
| Date Created      | 28/02/2023            |
| Last Updated By   | Quan Tran Nguyen Minh |
| Date Last Updated | 07/04/2023            |

| Actors               | Lecturer                                                                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description          | Lecturer uploads exercise to the Course                                                                                                                        |
| Trigger              | Lecturer clicks the “Upload Exercise” button                                                                                                                   |
| Preconditions        | There exists a Course                                                                                                                                          |
| Postconditions       | Exercises are uploaded to the Course and stored in Database (with the Exercise file and die time for submission) and students are informed of the new Exercise |
| Priority             | high                                                                                                                                                           |
| Normal Flow          | 1. Lecturer clicks the “Upload Exercise” button                                                                                                                |
|                      | 2. Lecturer chooses the Exercise file to upload                                                                                                                |
|                      | 3. Lecturer enters the due time for the Exercise submission                                                                                                    |
|                      | 4. The system stores the Exercise file and due time to Database                                                                                                |
|                      | 5. The system notifies Lecturers that the Exercise is uploaded successfully                                                                                    |
|                      | 6. The system notifies Students that there is a new Exercise with a due time                                                                                   |
| Alternative Flows    |                                                                                                                                                                |
| Exceptions           | At step 2, if there is no file, then show a pop-up to notify lecturer, then end                                                                                |
| Special Requirements |                                                                                                                                                                |
| Notes and Issues     |                                                                                                                                                                |


![upload-exercise__1_](uploads/4705c5f6442c89e49f39c7d7bab78b5f/upload-exercise__1_.jpeg)


#### 7. Delete Exercise:

| Use Case ID       | Delete Exercise_7  |
| ----------------- | ------------------ |
| Use Case Name     | Delete Exercise    |
| Created By        | Minh Quan          |
| Date Created      | 28/02/2023         |
| Last Updated By   | Quan Nguyen Le Anh |
| Date Last Updated | 05/03/2023         |

| Actors               | Lecturer                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| Description          | Lecturer can delete the exercises if they are irrelevant                                                  |
| Trigger              | Lecturer clicks the “Delete Exercise” button                                                              |
| Preconditions        | The lecturer is logged in to the site with their account.                                                 |
|                      | The lecturer has the necessary permissions to delete exercises in a course.                               |
|                      | The course containing the exercise and the exercise to be deleted has already been created and published. |
| Postconditions       | The exercise is deleted from the Course                                                                   |
| Priority             | medium                                                                                                    |
| Normal Flow          | 1. The lecturer navigates to the course page containing the exercise they wish to delete.                 |
|                      | 2. The lecturer clicks on the "Delete Exercise" button for the specific exercise they want to delete.     |
|                      | 3. The system displays a confirmation dialog box, asking the lecturer to confirm the deletion.            |
|                      | 4. The lecturer confirms the deletion.                                                                    |
|                      | 5. The system deletes the exercise and notifies the lecturer of the successful deletion.                  |
| Alternative Flows    | Alternative Flow 1: Cancel deletion                                                                       |
|                      | 1. The lecturer decides to cancel the exercise deletion                                                   |
|                      | 2. The lecturer clicks the “Cancel” button                                                                |
|                      | 3. The exercise is not deleted                                                                            |
| Exceptions           | The lecturer encounters an error when deleting.                                                           |
|                      | An error occurs while deleting the exercise                                                               |
|                      | The system informs the lecturer of the error and provides guidance on how to proceed.                     |
| Special Requirements |                                                                                                           |
| Notes and Issues     |                                                                                                           |


![delete-exercise](uploads/b7be760b5c76233d2c26f4b1200f2912/delete-exercise.png)


#### 8. Modify Exercise:

| Use Case ID       | Modify Exercise_8  |
| ----------------- | ------------------ |
| Use Case Name     | Modify Exercise    |
| Created By        | Minh Quan          |
| Date Created      | 28/02/2023         |
| Last Updated By   | Quan Nguyen Le Anh |
| Date Last Updated | 05/03/2023         |

| Actors               | Lecturer                                                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Description          | Lecturer makes changes to the existing exercise                                                                              |
| Trigger              | Lecturer clicks the “Modify Exercise” button                                                                                 |
| Preconditions        | The lecturer is logged in to the site with their account.                                                                    |
|                      | The lecturer has the necessary permissions to modify exercises in a course.                                                  |
|                      | The course containing the exercise and the exercise to be modified has already been created and published.                   |
| Postconditions       | The exercise is modified and updated                                                                                         |
| Priority             | medium                                                                                                                       |
| Normal Flow          | 1. The lecturer navigates to the course page containing the exercise they wish to modify.                                    |
|                      | 2. The lecturer clicks on the "Edit Exercise" button for the specific exercise they want to modify.                          |
|                      | 3. The system displays the existing exercise information (such as the exercise prompt, instructions, sample solution, etc.). |
|                      | 4. The lecturer modifies the exercise information as desired.                                                                |
|                      | 5. The lecturer saves the modified exercise information.                                                                     |
|                      | 6. The system updates the exercise information and notifies the lecturer of the successful modification.                     |
| Alternative Flows    | Alternative Flow 1: Cancel modification                                                                                      |
|                      | 1. The lecturer decides to cancel the exercise modification                                                                  |
|                      | 2. The lecturer clicks the “Cancel” button                                                                                   |
|                      | 3. Confirmation box is shown                                                                                                 |
|                      | 4. The modification is not saved                                                                                             |
| Exceptions           | The lecturer encounters an error when modifying.                                                                             |
|                      | 1. An error occurs while modifying the exercise (such as missing information or invalid data)                                |
|                      | 2. The system prompts the lecturer to correct the errors before submitting the modification.                                 |
| Special Requirements |                                                                                                                              |
| Notes and Issues     |                                                                                                                              |



![modify-exercise](uploads/cf4249e4b7d215a8481ce1e3e0f72a5e/modify-exercise.png)


#### 9. Modify grade

| Use Case ID       | Modify grade_9 |
| ----------------- | -------------------------------- |
| Use Case Name     | Modify Grade |
| Created By        |  Khanh Linh|
| Date Created      | 14/04/2023                       |
| Last Updated By   |  Khanh Linh |
| Date Last Updated | 14/04/2023                        |

| Actors |Lecturer  |
| ----------------- | -------------------------------- |
| Description          | Lecturer can grade students’ exercise |
| Trigger              | Lecturer clicks the “Edit” button in the Exercise tab in the course page|
| Preconditions        | The Lecturer must be logged in to the learning system.|
||The Lecturer must have permission to edit grades.|
||The exercise already existed.|
||The grade that has never been edited will be N/A |
| Postconditions |The grade has been modified to reflect the lecturer's changes, or remains unchanged if modifications were not saved.  |
| Priority             | high                                                                                                              |
| Normal Flow          | 1. The lecturer clicks the "Edit" button to directly edit the “Grade” column of the record table|
|                      | 2.  The lecturer enters grade for all students in the record table |
|                      | 3. The lecturer click “Save” to save changes|
| Alternative Flows    | Alternate Flow 1: Lecturer cancels grade modifications    |
|                      | 1. The lecturer decides not to make changes to the grade after all  |
|                      |2. The lecturer navigates away from the grade editing interface without saving any changes  |
|                      | 3.The learning system confirms that no changes were made to the grade |
|                      |Alternate Flow 2: Lecturer saves grade modifications |
|                      | 1. The grade is returned red if below the average |
| Exceptions           |          The lecturer encounters an error when modifying. |
|                      |1. An error occurs while modifying the grade (such as invalid data) |
|                      |2. The system prompts the lecturer to correct the errors before submitting the modification. |
| Special Requirements |                                                                                                                   |
| Notes and Issues     |                                                                                                                   |



![modify-grade](uploads/6d563c2fbfafbbd08d369283c10200e1/modify-grade.png)




### Actor: Lecturer and Student

#### 10. Log in

| Use Case ID       | Log in_10    |
| ----------------- | ------------ |
| Use Case Name     | Log in       |
| Created By        | Minh Quan    |
| Date Created      | 28/02/2023   |
| Last Updated By   | Tho Phan Chi |
| Date Last Updated | 07/03/2023   |

| Actors               | Lecturer, Student                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| Description          | Lecturer/Student logs in to the system using his/her account                                       |
| Trigger              | Lecturer/Student clicks the “Log in” button                                                        |
| Preconditions        | Lecturer/Student has already created an account                                                    |
| Postconditions       | Lecturer/Student logs in successfully and go to the Lecturer’s / Student’s view/interface          |
| Priority             | high                                                                                               |
| Normal Flow          | 1. Lecturer/Student clicks the “Log in” button                                                     |
|                      | 2. Another screen appear and direct user to Google login page (OAuth)                              |
|                      | 3. User will login the Google account                                                              |
|                      | 4. After login successfully, it will return back to the system and notify that successfully log in |
| Alternative Flows    |                                                                                                    |
| Exceptions           |                                                                                                    |
| Special Requirements |                                                                                                    |
| Notes and Issues     |                                                                                                    |



![log-in](uploads/ab61137d1d883775b51845cb2c682991/log-in.jpg)


#### 11. Log out

| Use Case ID       | Log out_11       |
| ----------------- | ------------     |
| Use Case Name     | Log out          |
| Created By        | Minh Quan        |
| Date Created      | 28/02/2023       |
| Last Updated By   | Thong Hoang Minh |
| Date Last Updated | 11/04/2023       |

| Actors               | Lecturer, Student                                              |
| -------------------- | -------------------------------------------------------------- |
| Description          | Lecturer/Student logs out off the account after finishing work |
| Trigger              | Lecturer/Student clicks the “Log out” button                   |
| Preconditions        |                                                                |
| Postconditions       | Lecturer/Student successfully logs out                         |
| Priority             | high                                                           |
| Normal Flow          | 1. Lecturer/Student clicks the “Log out” button                |
|                      | 2. Server notify browser to remove login token from user       |
|                      | 3. Redirect user to the main page                              |
| Alternative Flows    |                                                                |
| Exceptions           |                                                                |
| Special Requirements |                                                                |
| Notes and Issues     |                                                                |



![log-out](uploads/2f72ed80e430c6516aee063c8067c294/log-out.png)


#### 12. Send message
|Use Case ID| Send message_12 |
|----------|--------| 
|Use Case Name|  Send message |
|Created By| Minh Quan |
|Date Created| 06/03/2023 |
|Last Updated By|  Minh Quan|
|Date Last Updated|  07/04/2023|

| Actors               | User (Lecturer or Student)                                                                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description          | Users, including both Lecturer and Student, can discuss to each other via email, which can be searched on the system                                                        |
| Trigger              | User clicks the “Send message” button                                                                                                                                       |
| Preconditions        | User must log in to the system already                                                                                                                                      |
|                      | Emails of all users must be stored in Database                                                                                                                              |
|                      | There exists a student posing a question                                                                                                                                    |
| Postconditions       | Sender and Receiver will be notified about the message status (delivered)                                                                                                   |
| Priority             | high                                                                                                                                                                        |
| Normal Flow          | 1. User selects a Receiver by clicking on a name on the Member List                                                                                                         |
|                      | 2. The system displays the gmail tab with the email of the Receiver                                                                                                         |
|                      | 3. User writes message contents                                                                                                                                             |
|                      | 4. User clicks “Send Message” button                                                                                                                                        |
|                      | 5. The gmail delivers the message and notifies Sender when the message is delivered successfully                                                                            |
|                      | 6. The gmail notifies Receiver that there is a new message                                                                                                                  |
| Alternative Flows    | At step 3,                                                                                                                                                                  |
|                      | 3.1. Sender clicks “Attachment”                                                                                                                                             |
|                      | 3.2. Sender selects a media (audio, images)                                                                                                                                 |
|                      | Continue to step 4 as in the Normal Flow                                                                                                                                    |
| Exceptions           | At step 3.2, if there is no media, show a pop-up to notify Sender, then end                                                                                                 |
|                      | At step 3.2, if the file type (pdf, mp3, wav…) of the selected media is not supported by the gmail (example: .zip file type), then show a pop-up to notify Sender, then end |
|                      | At step 3.2, if the file size is larger than the allowable file size on gmail, then show a pop-up to notify Sender, then end                                                |
| Special Requirements |                                                                                                                                                                             |
| Notes and Issues     |                                                                                                                                                                             |



#### 13. Find contact information

| Use Case ID       | Find contact information_13 |
| ----------------- | --------------------------- |
| Use Case Name     | Leave Course                |
| Created By        | Thanh Le Hoang Kim          |
| Date Created      | 05/03/2023                  |
| Last Updated By   | Thanh Le Hoang Kim          |
| Date Last Updated | 05/03/2023                  |

| Actors               | Student / Lecturer                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| Description          | Students and lecturers can find the email of people they want to reach.                                      |
| Trigger              | Student/lecturer click the button search on the All course interface                                         |
| Preconditions        | The student and lecturer have registered in the system                                                       |
| Postconditions       | The lecturer/student can know the email of the people they search                                            |
| Priority             | high                                                                                                         |
| Normal Flow          | 1. Actor enters the name of people they want to search                                                       |
|                      | 2. Student click on the Search icon or click “Enter”                                                         |
|                      | 3. All profiles of people having the input name appear, but in full name, full position, lecturer or student |
|                      | 4. The actor click on the desired profile                                                                    |
|                      | 5. The actor can copy the email to send email via Google Mail or other email providers                       |
| Alternative Flows    | 1.1 Actor enter name but with typo                                                                           |
|                      | 1.2 Return to step 3 but with name having the similar pattern as the input name                              |
| Exceptions           | 1.1 Actor enter name does not exist on the system                                                            |
|                      | 1.2 The system show a popup ‘Can not find this name’, the actor click OK                                     |
|                      | Return to step 1                                                                                             |
| Special Requirements | We can apply typeahead to suggest name for the actors                                                        |
| Notes and Issues     |                                                                                                              |

The sequence for send message and find contact


![send-message](uploads/ba4f26908d0f8f0cba0359b394b7ecc0/send-message.jpeg)


### Actor: Student

#### 14. Register Course

| Use Case ID       | Attend Course_14 |
| ----------------- | ---------------- |
| Use Case Name     | Attend Course    |
| Created By        | Minh Quan        |
| Date Created      | 28/02/2023       |
| Last Updated By   | Thong Hoang Minh |
| Date Last Updated | 11/04/2023       |

| Actors               | Student                                                                                        |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| Description          | Student can register Course available                                                          |
| Trigger              | Student clicks the “Register to a Course” button                                               |
| Preconditions        |                                                                                                |
| Postconditions       | Student successfully joins the Course and access to all the materials, exercises in the Course |
| Priority             | high                                                                                           |
| Normal Flow          | 1. Student clicks the “Courses” button                                                         |
|                      | 2. The system will show all the course                                                         |
|                      | 3. Student click "Join course" button                                                          |
|                      | 4. Student enter course code                                                                   |
|                      | 5. The system notify "Success" and return course                                               |
| Exceptions           | At step 4: The course not found                                                                |
|                      | 4.1: System notify that course not found                                                       |
| Special Requirements |                                                                                                |
| Notes and Issues     |                                                                                                |


![register-course](uploads/74e6191019c70b40d33741b1df244e3f/register-course.png)


#### 15. Track Course Progress

| Use Case ID       | Track Course_15    |
| ----------------- | ------------------ |
| Use Case Name     | Track Course       |
| Created By        | Minh Quan          |
| Date Created      | 28/02/2023         |
| Last Updated By   | Thanh Le Hoang Kim |
| Date Last Updated | 05/03/2023         |

| Actors               | Student                                                                                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description          | Student can track his/her own progress to see how much of the course he/                                                                                 | she | has accomlished |
| Trigger              | Student clicks the “Progress” button on each course page                                                                                                 |
| Preconditions        | Student has already registered for that course                                                                                                           |
| Postconditions       | The students know how much time they spent on the course, how many percent did they finish the exercise, and how many points they got on each exercise … |
| Priority             | high                                                                                                                                                     |
| Normal Flow          | 1. Student searches for the course he/she registered                                                                                                     |
|                      | 2. Student clicks on that Course to go to the Course                                                                                                     |
|                      | 3. Student clicks the “Progress” button                                                                                                                  |
|                      | 4. The Progress of ABC course interface appears                                                                                                          |
| Alternative Flows    | Step 4 If the student has passed the course, there will be a section “Congratulate!” and the total grade                                                 |
|                      | Step 4 If the student want to print the progress they can click on Print button.                                                                         |
| Exceptions           |                                                                                                                                                          |
| Special Requirements | Only student and the lecturer of the course know the course progress of the student                                                                      |
| Notes and Issues     |                                                                                                                                                          |


![track_course](uploads/9b1523e7fd292c61499f6d2c0cbfc9d2/track_course.jpg)


#### 16. Submit Exercise

| Use Case ID       | Submit Exercise_16    |
| ----------------- | --------------------- |
| Use Case Name     | Submit Exercise       |
| Created By        | Minh Quan             |
| Date Created      | 28/02/2023            |
| Last Updated By   | Quynh Pham Nguyen Dan |
| Date Last Updated | 07/03/2023            |

| Actors               | Student                                                                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Description          | Student can submit exercise on the Course                                                                                                     |
| Trigger              | Student clicks the “Submit Exercise” button which located on the right hand side of each exercise                                             |
| Preconditions        | The exercise has been uploaded by the lecturer                                                                                                |
| Postconditions       | Student has successfully submitted the exercise                                                                                               |
|                      | The lecturer can see the submitted file on the system                                                                                         |
| Priority             | high                                                                                                                                          |
| Normal Flow          | 1. Student clicks the “Submit Exercise” button                                                                                                |
|                      | 2. A pop up appear, which shows the media to choose                                                                                           |
|                      | 3. The student choose media to upload                                                                                                         |
|                      | 4. Student clicks on the “Submit” button to submit                                                                                            |
| Alternative Flows    |                                                                                                                                               |
| Exceptions           | At step 3, if the capacity of the selected media exceeds the allowable capacity of the system, then show a pop-up to notify student, then end |
|                      | At step 2 No media exist, A popup appear to notify student, then end                                                                          |
| Special Requirements | The file format can be image, audio, video, pdf                                                                                               |
| Notes and Issues     |                                                                                                                                               |


![submit-exercise](uploads/648622b2fa40bafc8301eade8ab6bc3d/submit-exercise.jpg)



### Non-Functional Requirements:

1. Users must log in using the email the school provided.
2. The user's profile must not exceed 50 characters.
3. System must secure the user's information.
4. The loading time of each page must be less than 10 seconds.
5. The website must be online 24/7 and accessible to everyone who has the website link.
6. User interface must be consistent on all devices.
7. Messages shared between users should be encrypted to maintain privacy.








