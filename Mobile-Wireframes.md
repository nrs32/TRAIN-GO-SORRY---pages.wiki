# Mobile Wireframes
## October 2023

I designed mobile! This is the overall flow:

<img width="3145" alt="Mobile Basic Flow" src="https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/d9400fe9-03e3-4e42-8502-5647443a5039">
<br>
<br>
<br>
More details... 
<br>
<br>

**Navigation** 

The 4 main navigation buttons in the header will be at the bottom of the screen for mobile.

**Search Dictionary**

- The search bar will be fixed at the bottom of the screen while the rest of the page is scrollable
- The icon to the right of the search input will make search be full-screen. Clicking in the input should do the same thing, and bring up your keyboard.
- When search is full screen, the search bar is at the top with the list of words below it (taking the screen height only). 
- The list should be fully scrollable with the keyboard up
- We don't want the input to be at the bottom of the screen while typing because the keyboard will cover up the input and that would be annoying.
- When you click on a word to view it, or when you click the collapse icon to the right of the search input, then search should collapse again.
- But will show/hiding the search dropdown mean you constantly lose your spot in the dictionary and can’t find the selected sign without searching for it again? Well, let's make that not happen.

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/f0b7eebb-24cd-4c41-af83-f111bf966be1)

**Study Page**

- Instead of having the list name you are studying in the side panel, it shows at the top of the page.
- The main study layout (buttons/video) are the same as web.
- If you scroll down on the page you can see your study progress and other info (besides the list name which is moved to the top).
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/a4f1849c-e413-4b1c-92bc-e3d3080a30b4)

**Create Lists**

- The "Add" button will remain above the video you are viewing
- The search input behaves the same way as Search for the Search Dictionary page, collapsing and expanding.
- When Search is full-screen, you can multi-select words in the list and choose the "Add x Signs" button at the top of the page
- Add buttons should show a toast that the sign has been added to the list, and the page should not change.
- Clicking on a word or the collapse button to the right of the search input should shows the video for the selected sign again
- A "Review & Save" button is always available (whether Search is collapsed or expanded). This button is fixed to the bottom of the screen and allows users to name and edit the list 
- The review page shows "And More Signs" and "Save" buttons. This is also where you can star/unstar words, remove words from the list, and name the list.

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/e01f3a0b-44ca-4500-ae32-a1b11fe54cca)

**View Lists**

I made a few versions of this page and asked people to vote on which design they liked best, they unanimously chose this one...

- There is no "Study Dictionary" button, this can still be found via the "Study" navigation button.
- The path to the folder you are viewing shows at the top. Possibly horizontally scrollable to keep it to 1-2 lines?
- Folders are displayed first in 2 cols 
- Lists are displayed below folders, also in 2 cols. 2 cols might make list buttons too small on mobile, so we might need to make them take 1 col instead. 
- We should consider how this affects drag and drop functionality on mobile. 
- There is a fab button in the bottom right with a + symbol. Clicking this opens a menu with the option to import a list, create a list, or create a folder. When the menu is opened, the fab icon should change to an X for cancel -- should also be dismissable on blur. 
- When a list is selected, the fab button disappears and is replaced with a button that says "Study x lists" and a "Cancel" button. On Study, you are taken to the study page. On cancel all lists are deselected, and the fab re-appears.

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/aa1590b3-c368-44c5-8266-3154bc3df28e)

For fun, another design idea was that all the buttons are always available at the top (except Search Dictionary):

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/67497eb2-f641-4527-8fd4-b019c782003b)

And another had the fab button as well, but the "Study x Lists" was always visible and worked like the web version:

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/c7020533-7c07-4044-94e6-28e5ee05dc36)

**Splash Page**

These are some things I drew and then duplicated to create the Splash Page drawings. I didn't really need to draw this page, it was pretty straightforward, but it was fun. 

The main difference is that TRAIN GO SORRY becomes TGS on mobile, and the features of the app are in 2 cols.

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/127222e6-b062-41fe-8de0-8a115a35cf0e)
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/33417fa2-e8db-41cd-ada4-45594df06043)

**Settings/Profile**

This is the settings/profile page. I just took the content in the middle of the web page and made it full-screen for mobile.

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/5f3d2cb3-e62e-4972-9a2e-a3a92ebac547)


