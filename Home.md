Welcome to the project-toolbox-OS wiki!

You can follow this document like a step for the best use of the program.
You have all features into the README.md

All project development is [here](https://github.com/czantoine/project-toolbox-OS)

All tests have been done on a new session without specific configuration

***

We create student and teacher group automatically. Why ? Because it's more easy to send or manage all teacher or student. But you can create a new group for teacher or student.

teacher_user teacher A
student_user student A
  
***

# STEP 1

Copy or clone this project all file in your directory administrator.

> execute toolbox_admin.sh

You have access for all panel administration to manage everything

![](https://i.ibb.co/8xp7kt7/Capture-d-e-cran-2020-11-15-a-14-31-53.png)

Enter 11 for make good installation

![](https://i.ibb.co/MCvJRjR/Capture-d-e-cran-2020-11-15-a-14-40-10.png)

Enter 4
Update your system

Enter 1
Install ssh fast, active and check fast ! 

![](https://i.ibb.co/yWC4sJ1/Capture-d-e-cran-2020-11-15-a-14-43-40.png)

Enter 2 
Install gnulot fast ! 

Enter 3
Install ssmtp to send email

Enter 5
Check file with you ip address. Your file with on dir file_system -> .numserver you can edit him

![](https://i.ibb.co/3yF7Bc5/Capture-d-e-cran-2020-11-15-a-14-59-28.png)

# STEP 2

Create a new student, here we have two way

## First way is manually

Enter 1

Add new student user

Enter username
toto

Enter email
rwf29170@eoopy.com

Enter group
T

Set password for this student

What is the new password
pass

## Second way automatic with .csv

Enter 2 and enjoy ! 
You can edit this file student.csv
`# username:email:group:password`

![](https://i.ibb.co/svkVqCZ/Capture-d-e-cran-2020-11-15-a-15-30-12.png)

We can check directory have been created : 

`cd /home/`

`drwxr-xr-x  2 patrick T            4096 Nov 15 15:40 patrick`

`drwxr-xr-x  2 stan    Y            4096 Nov 15 15:40 stan`

`drwxr-xr-x  2 test    T            4096 Nov 15 15:40 test`

And the email have been send : 

![](https://i.ibb.co/Mfc48DF/Capture-d-e-cran-2020-11-15-a-15-35-06.png)

![](https://i.ibb.co/dWysgZZ/Capture-d-e-cran-2020-11-15-a-16-05-37.png)

# STEP 3 

Create a new teacher, here we have two way

It's same thing that STEP 2

## First way is manually

Enter 2

## Second way automatic with .csv

Enter 4 and enjoy ! You can edit this file teacher.csv # username:email:group:password

Check new directory 

![](https://i.ibb.co/WFXpb1z/unknown.png)

# STEP 4

Create new semester automatic 
Enter 5 and enjoy ! 
Enter le group you want add all semester 

Check directory into /home/patrick for example

![](https://i.ibb.co/3cgY2zj/Capture-d-e-cran-2020-11-15-a-16-46-11.png)

Check right apply for semester and other file under S1-S2

![](https://i.ibb.co/VQkKXH9/unknown.png)

# STEP 5

Create a new semester directory for teacher, here we have two way

## First way is manually

Enter 6

Teacher can access in new home and create a new semester of admin. 

![](https://i.ibb.co/jWfjcRq/unknown.png)

Check tree 

![](https://i.ibb.co/N9cT067/unknown.png)

## Second way automatic with .csv

Enter 7 and enjoy ! We use semester.csv

![](https://i.ibb.co/6HThBRz/unknown.png)

# STEP 6

Enter 8

You can manage group and owner here. 

![](https://i.ibb.co/V9ZyGWW/unknown.png)

This part is very important because if you have any problems with access denied, you can manage and fix problem here.

Enter 1

You can check all user student. 

![](https://i.ibb.co/B6FvwjK/unknown.png)

If you want check specific group

![](https://i.ibb.co/LPJV5z0/unknown.png)

We have change directory S1 with a new owner

![](https://i.ibb.co/31f8R0t/unknown.png)

You can do this for a specific file or directory. 

Enter 4 

Create a new group and associated him on the user like you want 

![](https://i.ibb.co/BVYkxgr/unknown.png)

We check group with a new associated owner : 

![](https://i.ibb.co/NVzrYq5/unknown.png)

If you press 3 it's same thing like 2 but with group associated. 

# STEP 9 

Enter 9

You can set the time of running program like you want : 

![](https://i.ibb.co/t3FJTDT/Capture-d-e-cran-2020-11-16-a-11-22-14.png)

This program check all grade file for all student and compare the question_remark.txt of teacher.

If we have a different file then the program copy a new question or remark's student in file teacher. Program send a email automatically at the teacher. 

From toolboxefrei's mailbox

![](https://i.ibb.co/SN03Rmj/Capture-d-e-cran-2020-11-16-a-11-25-17.png)

# STEP 10 

Enter 10 

It's the same thing of STEP 9 but we used a grade_back.conf for the teacher and grade.conf for the student.The program conpare grade.info into course with grade.conf if a new grade have been added. The program check the email of student into .email and send him a email. 

From toolboxefrei's mailbox received a email.

![](https://i.ibb.co/SN03Rmj/Capture-d-e-cran-2020-11-16-a-11-25-17.png)

