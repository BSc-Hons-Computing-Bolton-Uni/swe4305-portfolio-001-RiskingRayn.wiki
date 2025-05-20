# <div align="center">
# Project A
# </div>
Project a is a simple playlist project that has songs stored in the playlists, requiring it to have interactions between the two classes. this project dose not have the requirement of storing the data of the classes in a permanent way. however I added an xml file storage system Because I had spere time 
# Design 
## Use Case Diagram 
![Blank diagram (1)](https://github.com/user-attachments/assets/011499b7-bbd7-4f90-827f-a0c06c061814)
| Use Case | Description |
| --- | --- |
|Add song| Add song is one of the fetchers that will be displayed from the main men. allowing the user to add a song of there choosing|
|Add song to library | this is the algorithm that will place the newly added song into the library. |
|display add song error| this will display an error if the user has already got this song in the library. or in the event of incorrect inputs will ask the user to re-enter there values|
|check if song already is already in library| this will simply return true or false depending on weather the song is or is not in the library|
|remove song| this will allow the user to enter the details of a song and remove that song from the library.|
|display remove error| this will display any error that happens during the removal of a song. for example telling the user that the song they are trying to remove is not in the library|
|get sorted song list| this will display all the songs in the library in a sorted order of time added.|
|sort playlist| this is just a check to see if the playlist is sorted. however dose allow extra functionality to be added in the forms of different types of sorts in the future.|
|Return sorted list| this will just get all the values of the items in the library and return them |
|get songs with x play count| this proses will get all the songs that have over a user specified play count.|
|get list of songs with x play count | will get all the songs from the library that have over the specified play count |
|display songs | will just display the songs with the specified play count or grater.|

## Class diagram 
![Untitled Diagram draw.io (3)](https://github.com/user-attachments/assets/4f1ade4a-ab01-4dc5-bb85-032efcc8b344)
## Playlist
The Playlist class simply stores the playlist values such as name song count total length and the song list. in addition the class can also manipulate the Playlist object, adding more songs or removing songs.  
## Song 
the Song class creates the Song object that has attributes such as name, length and artist name. the only value on the song that can be manipulated after the creation of the object is the play count of the song; this is because unless you are the artist you should not be able to change the song. 
## Data
the Data class handles all of the storage for the whole system. Any peace of information that needs to be stored or found this class handles it all. 
## Menu
The Menu class is the only class that the user has direct interaction with. It handles all of the errors that could happen as consequence of the usurers inputs 
## Main
the main is just the starting class, this is where the program will start. if there was anything that needed to be done on launch this is where it would happen. however in this case there is nothing that needs to happen on launch. 
![Blank board](https://github.com/user-attachments/assets/64b99b33-9f9a-4e96-8142-1905cfa7ac9b)
# Coding
the implementation of this program was support to be a is planned above and it was for a period of time. however it became more and more obvious that storing all the data into an xml file format and then reading it back would be a larger task than initially thought. a fall back file was created that had the same Song and Playlist class and kept allot of the menu, however the fall back file did not have a data class as it did not store to an xml file format. Instead this fall back file stored to two array lists (playlists and songs) that where attributes of the menu class. the functionality of the file was the same just without permanent data storage. eventually this fall back file needed to be used. 

allot of the problems with storing to xml file resulted from the resources in java for XML file are not intuitive and seem relatively surface level. in addition they always through errors no mater what witch just had to be ignore as the code would function fine even with the error.

because the original idea did not work out the planning section dose not Mach the program exactly. the only differences are the fact that the Data class no longer exists and there for dose not have any connections to any of the other classes. 

in hindsight the basic structure should have been originally planned and more could have been added at a later date if needed. instead of doing it in revers.

[the file with the video of the code explanation](https://drive.google.com/drive/folders/1c1JB1blsZ_y5bon8dJNQB97WUjbj-ZKI?usp=drive_link)

# Testing

A couple of songs and one playlist have been defined. these where defined in the constructer of the menu class, as seen below
![image](https://github.com/user-attachments/assets/dfeb2d65-096f-475f-a75b-8906854d8727)

## Test 1 Main menu 
The Main menu successfully dose not brake when an incorrect input is entered and loads the right menu when a correct input is entered. 
![image](https://github.com/user-attachments/assets/3a96366e-c575-4435-9366-cbf04527c6eb)

## Test 2 Add Song Menu
The add song menu dose not through any errors on an incorrect input. in addition the program functions as expected when entering a correct value. 
![image](https://github.com/user-attachments/assets/5cb3de0e-4ae6-4bb9-a6cb-1e5efed84283)

## Test 3 add song to library 
this functions as expected. there are no errors on an incorrect input and on a correct input the song is added to the song list.
![image](https://github.com/user-attachments/assets/64d2834d-8d93-4e80-8499-78e26acc29fe)

Showing that the song is added by looking for play count over 1 to show all of the songs. it is at the bottom of this list. 

![image](https://github.com/user-attachments/assets/4f3b1288-6002-4629-9c10-4b8c6caed154)
![image](https://github.com/user-attachments/assets/3390aa32-e5f1-42c6-b818-6203afd92ae0)

## Test 4 add new song to playlist.
this test did now work even though playlis1 should be a playlist the function could not find it. the find playlist function works the same as the functional find song function so to fix the bug I can compere the two functions. 

![image](https://github.com/user-attachments/assets/c13d4d2b-ab09-4a76-ae5c-8d64065cdef2)

it turns out that the error is that playlist1 was never added to the playlists ArrayList and this is why the find playlist function could not find it.  

![image](https://github.com/user-attachments/assets/dfeb2d65-096f-475f-a75b-8906854d8727)
![image](https://github.com/user-attachments/assets/9ddd94aa-7488-4e76-a7a5-04330680c08c)


## Test 5 add existing song to playlist. 
functions properly when an incorrect input is entered. 
![image](https://github.com/user-attachments/assets/0ff46a01-ead2-4c93-9314-974e31da1c8b)

the function works as it should it saves the song to the playlist, however some of the debuging text is still in the code so that needs to be removed. playlist1playlist1 ??
![image](https://github.com/user-attachments/assets/3973d75d-71ca-45d6-bc85-9ec563c2200d)

![image](https://github.com/user-attachments/assets/dfef48ef-a486-480c-ac16-7a06f91e1182)

![image](https://github.com/user-attachments/assets/95888797-b744-4576-8e7f-2d80938c8b80)
removed the problem. 
![image](https://github.com/user-attachments/assets/e6df0ce4-5737-47c2-8ba0-b9e4b4210dfb)

## Test 6 remove song menu 
test passed no unexpected errors throne when unexpected values where entered, and it passed to the right menu. there is a small display problem with the 
second option having a space at the start that needs to be fixed. 

![image](https://github.com/user-attachments/assets/061aa398-43f5-4faa-996b-065bd8fdfb6d)

fixed display problem. 

![image](https://github.com/user-attachments/assets/eebe693d-d803-4497-b97b-b14c34ca036b)


## Test 7 remove song from library 

test passed functions as expected. the user was notified when an incorrect value was entered. and Bones was removed from the song library 

![image](https://github.com/user-attachments/assets/0e724688-766e-4d12-b66b-afd03045d6c1)

![image](https://github.com/user-attachments/assets/2fffabbb-2255-4a41-a690-cb8a76a1e121)

No Bones 

![image](https://github.com/user-attachments/assets/2e05ca18-8825-4464-9797-84c28670d1ac)

## Test 8 remove song from playlist 
this test passed. it did not through an error when an incorrect answer where entered. and when a correct answer was given the song was removed from the playlist.   
![image](https://github.com/user-attachments/assets/4c4a1b55-f5ea-49a4-89c6-93c9695ad37b)

![image](https://github.com/user-attachments/assets/5ca6366c-bd04-46f0-aadf-9b557d4b1bb3)

song removed no Bones. 

![image](https://github.com/user-attachments/assets/7924d82e-eec1-434f-8236-a33f1f08ad8e)


## Test 9 add new playlist
this function works as intended with the small bug of the name of the playlist and the word "has" not having a space between them. Other than that the playlist is added successfully and you can add songs to it.  

![image](https://github.com/user-attachments/assets/b2d2b529-a686-40aa-89f6-86db28b292da)

![image](https://github.com/user-attachments/assets/e1539478-5cce-46a1-b824-e0727c810850)

## Test 10 show all songs in playlist
this test passed the playlist is found and all the songs where displayed in full. no errors where given on incorrect input. 
![image](https://github.com/user-attachments/assets/e98f11e8-9372-4f96-b69d-06d877e5cfcb)

![image](https://github.com/user-attachments/assets/0115a639-cd42-4b37-a6fa-a68723489faf)

## Test 11 show all songs above play count.
no errors where throne when an incorrect value was entered and the code continued as it should when the correct value was input.  

![image](https://github.com/user-attachments/assets/5dce89b8-30c6-4d3c-b0e2-650ec14ede0c)

there was only one song in the library that had under 59,000,000 this was take me to the beach by Imagen Dragons. there for it should not show on this test and it did not, so the code functions as expected.  

![image](https://github.com/user-attachments/assets/2b5e4a5f-dde9-46ce-830c-a40f4f867be8)

## Test 12 Sort playlist
for some reason this functionality was never implemented so that needs to happen before it can be tested. it should not have got to this stage before this was found but apparently it did.  

sort is now there. 

![image](https://github.com/user-attachments/assets/a9360659-cceb-48e8-8d2d-bb6adfa5f7bd)

it functions well giving the playlist ordered alphabetically by song name. and does not through any errors when an unexpected value is input. 

![image](https://github.com/user-attachments/assets/226aa9b0-4cf8-4491-9069-07536f9a20f5)

![image](https://github.com/user-attachments/assets/695cd2d2-9703-44e3-a407-277c99de0a1a)

