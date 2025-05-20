# Marking System
# Design
## Use case diagram
![image](https://github.com/user-attachments/assets/618ba455-fe2c-4a58-880e-4802c3816e02)

| Use Case | Description |
| --- | --- |
|Main menu | the Main menu functions as the home screen for the user all of the functions will return to this menu when finished. it allows the user to pick witch menu they want to go to next|
|Add new Student menu| this menu asks the user all of the relevant information that is needed to add a student such as name and age. this menu then will give the relevant information to a function that will create the and add the student to the students list.|
|Add new module menu| the add new module menu asks the user to enter all of the relevant information to create a module. once the menu has this information it will send it to a method that creates and adds the module to modules.|
|Inspect student menu| the Inspect student menu will simply as the user to give the name of the student they want the information of. then the menu will call a method that will find and print out all of the relevant information about that student.|
|check module grades menu| the check module grades menu will as the user to enter the name of a module. After this the a method will be called that will find the module and return it as a class at this, then an average will be calculated for all of the students that take that module. |
|edit student menu| The edit student menu allows the user to pick different ways that they can edit a student these are remove, edit name, edit age and enrol student. then it will send the user to the appropriate menu|
|remove student| remove student menu will simply ask for the name of a student and then call a method that will remove the student from the students array list. |
|edit name menu| the edit name menu will ask the user to enter the current name of the student, find the student, then ask the user for the new name of the student and replace the old one.|
|edit age menu| the edit age menu will ask for the name of the student, find the student, then ask the user to enter the new age of the student. then the student age will be replaced|
|Enrol student menu| the enrol student menu will ask the user to enter the name of the student, then call a function to find the student. after this it will ask the user for the name of the module calling a function to find it. finally it will call a function that will add the module to the student.|
## Class diagram 
![image](https://github.com/user-attachments/assets/745119ff-f888-46a5-a936-c07d70a5ed46)
## class processes.
|Class name | Process name| Description |
| --- | --- | --- |
|Student| getters | the getter are all of the processes that allow the attributes to be retrieved there is one for each attribute.|
|Student| setters | the setters are all of the processes that allow the attributes to be modified there is one for each attribute.|
|Student| print all | this is a prosses that will just write all of the values of that class to the console.|
|Student| calculate grade average | this will just return the average mark of that student across all of there modules and grades.|
|Module| getters | the getter are all of the processes that allow the attributes to be retrieved there is one for each attribute.|
|Module| setters | the setters are all of the processes that allow the attributes to be modified there is one for each attribute.|
|Module| print all | this is a prosses that will just write all of the values of that class to the console.|
|Main| main | the main loop of the program |
|Menu| Main menu | the starting point for all of the menus. this will work like a home page for a website allowing the user to access any other menu from this page|
|Menu| get answer string| This prosses is so that all of the error checking for a correct input is done in the correct. this one will check for string inputs. if an incorrect value is entered it will iterate it's self until a correct answer is input. |
|Menu| get answer integer | This prosses is so that all of the error checking for a correct input is done in the correct. this one will check for integer inputs. if an incorrect value is entered it will iterate it's self until a correct answer is input. |
|Menu| get answer float | This prosses is so that all of the error checking for a correct input is done in the correct. this one will check for float inputs. if an incorrect value is entered it will iterate it's self until a correct answer is input. |
|Menu| add new student menu| allows the user to enter all of the relevant inflammation and then adds the student to the students attribute|
|Menu| add new module menu | this menu will just ask the user for all of the information to create a module and then create it and add it to the moduls attribute |
|Menu| Inspect student menu| this menu will ask for the name of the student that the user wants to search for. and then it will find the student and print out all of the print all from the student class.|
|Menu| edit student menu | this menu allows the user to pick how they would like to edit a Student. and then direct them to the correct menu|
|Menu| check module grades menu | this menu will allow the user to enter the name of a module. then it will get the average of the grades for that module across all student who have grades in that module.|
|Menu| enrol student menu |this menu will allow the user to enter the name of a student and module. it will then find both the student and module and then enrol the student into the module.|
|Menu| find student| this is a menu that will find a student so that it doesn't have to be done in all of the menus that need to find a student. |
|Menu| find module| this is a menu that will find a module so that it doesn't need to be done in all of the other menus separately|
# Coding
the programming for this project went allot smother than Project A. the majority of this code was done in one days worth of work. the code function properly and no way to brake it was found. there is a more detailed explanation in the folder linked below. 
[link to the file with the code explanation video in](https://drive.google.com/drive/folders/1c1JB1blsZ_y5bon8dJNQB97WUjbj-ZKI?usp=drive_link)
# Testing
Due to the structure of the code it was not the most appropriate to unit test it. because of this this project has been tested the old fashion way by running through the code peace by peace. 
## Test 1 Main Menu
valid inputs are 1,2,3,4,5. test went as expected with no bugs
![image](https://github.com/user-attachments/assets/7de9ce4e-e48d-4762-b4ad-b0229ba431ea)

## Test 2 add Student menu
test went as expected with no bugs
![image](https://github.com/user-attachments/assets/35dfe93f-6b52-4a0e-8b5c-0a743927bae2)
![image](https://github.com/user-attachments/assets/299636c2-3dc0-4ce9-97b1-840e44c9ae39)

## Test 3 add module menu 
test went as expected with no bugs
![image](https://github.com/user-attachments/assets/82f20156-4572-4b7e-be3d-cbf9597d8708)
![image](https://github.com/user-attachments/assets/20c6860e-2501-4444-9899-a225717d114d)

## test 4 inspect Student menu
the first test failed, no errors where given however it did not find the correct person. testing this more times showed that it always gives the last person in the in the students ArrayList 

![image](https://github.com/user-attachments/assets/3d32f668-7f8e-4f9a-a6f9-ce67f4c15bfd)

the problem is this != sine should be .equals

![image](https://github.com/user-attachments/assets/4f83180d-672c-4787-bb1f-0a41b1e97673)

![image](https://github.com/user-attachments/assets/c80bb1e1-18da-47d5-81bc-208d1cfb8f2f)

this should work now. 

![image](https://github.com/user-attachments/assets/4d86419a-12d6-4c21-b207-a92e4954f35f)

now it is finding the correct student and it dose not give errors when an incorrect option is input.  
## test 5 check module grades menu
at the moment there is only one student on this module with a 49 so the avrage should be 49  

![image](https://github.com/user-attachments/assets/9f2d990e-5f35-4ba1-9996-9e9619a6cffa)

it worked we got the right value now to test incorect inputs. 

![image](https://github.com/user-attachments/assets/da2d1b04-b6a3-470a-867e-8ae1200d26e3)

Adding an other grade to prove it works when moltipul students are taking the module

![image](https://github.com/user-attachments/assets/8aa363a7-a479-452b-9dd1-7029441b7b7d)

## Test 6 edit Student menu
in this test the menu worked just fine just the display of the menu needed to be more readable, split onto separated lines. this is as simple as adding \n to the end of each of the text lines in the menu. 

![image](https://github.com/user-attachments/assets/20f7fd0a-3c97-45b8-847b-63e1bbbaddf2)

the fix to the problem. 

![image](https://github.com/user-attachments/assets/5249241d-5a18-403d-95bb-c26c94913c7c)
![image](https://github.com/user-attachments/assets/8cfbc1e6-3af3-48f9-927c-aa4fdd143183)

retest

![image](https://github.com/user-attachments/assets/775f7fc6-70c2-4439-a81e-c2bd9aa8b2cc)

now the menu looks good and works as expected. 
## Test 7 add grade menu
this test passes as expected, it did not give any errors and it added the grade to the student. 

![image](https://github.com/user-attachments/assets/3ec9a3ce-d6e2-469e-bb6f-5ff492793d60)

![image](https://github.com/user-attachments/assets/fd2e63bd-5e9f-49da-8dca-d4601460577b)

## Test 8 edit name menu
this test passed as expected, it chainged the name of the Student and did not give any bugs. 

![image](https://github.com/user-attachments/assets/ecdcd623-3fbe-488f-8b28-8a3000fec55d)
![image](https://github.com/user-attachments/assets/347193f4-32f2-423d-8c17-8ea52fbb3881)

## Test 9 edit age menu
this test passed as expected, no errors and it changed the age of Bob 
![image](https://github.com/user-attachments/assets/b5cb0f66-4426-4858-b4e9-8dc550e788b9)
![image](https://github.com/user-attachments/assets/e6a5e874-c931-4d5d-920a-cfbef9ca75e8)

## Test 10 enroll student menu
this test passed as expected, no errors and it enrolled Bob onto the Module.
![image](https://github.com/user-attachments/assets/4acfe8be-499e-43f3-bec4-62ebdd0a3792)
![image](https://github.com/user-attachments/assets/93a267f1-93eb-420c-a668-0caf3a94021a)

## test 11 remove student menu
there is not much to test for this one as there is no user input. but it dose indeed delete the Student from the ArrayList. 

![image](https://github.com/user-attachments/assets/9ff35374-0084-4f69-bdcb-7b84304f30d1)
