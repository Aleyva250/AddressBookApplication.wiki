A1) This system is called AdressBookApplication. As the name entails, this application is an address book that is filled with info we or our users entered. For this application, we are able to add entries, remove entries, read current listing (including specified listing based on last names), and are able to search entries based on last names. We are even able to load or create new text files to store and view the address information when needed.

**Current Issues:** My main issue is that no matter what method I call, my program will always ask from which file the User wish to edit. Even though this could be used to edit different files while running the code, it is not similar to what the professor showed in her screenshots. Where no matter what method she calls (other than "Loading from File" method), the program is not constantly telling the User which file they want to manipulate. My other issue is that I am unable to organize my entries by numbers (ex: 1:Bill Smith, 2: John Doe). This presents the issue where I cannot remove entries by asking the User which number they want to remove if two or more entries have the same last name (ex: 1:Bill Smith, 2:Jen Smith). However I worked around this issue by having the user first enter the last name of the entry they want to remove and then have the user type the first name of the entry they wish to delete.

**What Works:** Other than the constant need to enter the text file the user wants to edit, all my methods for my Menu class works. For "Loading From File" method I am able to swap out files and tell the user if the file already exists or if a new one is created. For "Addition" method I am able to write new entries to text file specified by the user without having the file be completely overwritten. For "Removal" method, I am able to removed a specified entries, however I implemented it different from the professor's example. While the professor used numbers to dictate data entry, I implemented it where the user would first look by last name(same as the professor), but they would have to type the first name of the entry they wish to delete. For "Find" method, I am able to search entries based on last names if it has or at least the beginning contains the same letter(s) as the user input. For "Listing" method, I am able to view all the entries in any specified text file. For "quit" method, I am able to end the Menu loop.

A2) List of Classes:
* AddressBookApplication:
* AddressBook:
* AddressEntry:
* Menu:



