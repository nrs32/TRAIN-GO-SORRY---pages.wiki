# Upgrade 16, Drag and Drop & Misc Improvements
## August 2023

**Upgrade Angular and Ionic**
- migrate angular from 12 to 16
- migrate ionic from 5 to 7
- migrate ts from 4 to 5
- other dependency updates
- Fix 9 critical, 35 high, 12 moderate, and 1 low vulnerability
- Improve authentication security

**View List Improvements**
- Increase the click area for the buttons in the button pane for lists so buttons are easier to click/tap
- if a user clicks inside the button pane for lists, but not on a button, do nothing (instead of going to the create list page)
- fix dark mode images under features on the splash page (was showing the light mode versions when the user was not logged in and the device default was dark mode)

**Drag and Drop Changes**
- Create Folder button and Create List button should not change color on hover during drag and drop
- Items should not be dropped into the last dropzone they were over if the element is not currently at that dropzone
- If the dragged element is moved to be over nothing, it should return to where it was (folders should be draggable and return to where they were if they are not over a folder/path on mouse release)
- The lists container should not change color like a dropzone because lists can not be ordered, only returned to where they were

**Misc Improvements/Additions**
- add contact email on help page
- add some additional mnemonics for signs
- add link to GitHub Wiki with GitHub logo (visible dark/light mode) in the About Us modal
- adjust use of ion-label with inputs to address new ion warnings/standards
- adjust ion toasts to use iconName property instead of custom HTML and remove local icon svgs we don't use
- disable picture in picture because it interferes with the copy video button and seems unlikely to be useful for a 3 second video
- adjust remember me functionality which was working inconsistently
- The profile page can be accessed without a password, but updating the email or password, and deleting the account, will all require the current password to be entered
