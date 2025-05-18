# Marking System
# Design
## Use case diagram
## Class diagram 
# Testing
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
## Test 8 edit name menu
## Test 9 edit age menu
## Test 10 enroll student menu
## test 11 remove student menu