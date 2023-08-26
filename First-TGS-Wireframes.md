# First TGS Wireframes
## September 8, 2020
Okay, I designed the ASL app. I created a detailed flow showing how all the pages are connected and what they do.

This page shows the overall flow of most of the app screens.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/24612165-cfdc-44db-9d00-62bff371b9f6)

This is an idea of what the Home page could look like. It would look the same whether you are logged in or not.

On the left is a searchable list of signs. The middle col shows a default sign or the currently selected sign along with details. Details can be used to specify the meaning of the sign (e.g. CUT as in to cut something with scissors vs. CUT as in an injury).
On the right are the options to create a new list, view/study your lists, or study the entire dictionary.

In the top right is the log-in button.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/9eff9272-47dc-4542-aca8-1827359b9317)

If the user is not logged in and clicks on login, create new list, or view/study lists, the login modal will appear. From here the user can log in or create an account to continue.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/4a0ac34d-5c56-4d5d-9c57-42d72e03fbcf)

Once logged in, the login button in the top right corner will change to show the user name or email.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/c96580d2-1c3d-4d74-8468-e666f022f8cd)

When an item in the sign list is hovered over it will change color
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/ed9134b2-8829-46ed-a2e4-20c2210f8d64)

On right-click, the option to add the word to a new or existing list will become available as a popup. Users who are not logged in should either not have this option, or be asked to log in/create an account before continuing.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/a0c12094-123b-4f56-a01d-bc2a7157ede9)

Create new list will change color on hover.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/a4a04950-dec7-4bb9-9268-b51958f93f5c)

This is the create new list page.

In the middle col, the option to add a sign will appear as a button.

When the Add button is clicked, the currently selected sign will be added to the list on the right. Maybe the user can also right-click to add the word to their list without first viewing it?

Each item in the list on the right has a button to remove the word.
The list name will be editable on click.

On create, the list will be saved to the user's lists and they will be taken to the view/study lists page.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/e4dff32c-7535-4c20-90af-0ca2a9097506)

Some signs have numerous variations. The user should be able to see the list of variations for a given word and add some or all of the variations to their list.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/2799ce0e-2593-40b0-b7d3-165b7ef4c1b1)

View/Study lists should change color on hover.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/1f1bf57e-da08-40f9-9b71-0af0782cc7f8)

This is the page for viewing, editing, and studying lists.

A list can be selected by clicking in the top left corner of the list. In this drawing, the user has selected the first 3 lists to study. The study button should be disabled if the user has not made any selections.

The option to create a list is also available as the first tile on this page.

Each list is editable by clicking in the top right of a list tile.

When study is clicked, the user should be taken to the study page.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/30905d54-065b-471c-9fa2-e8b6a12747ad)

The study page should display the progress, number correct, and number incorrect on the left.

There is also an option to save progress if the user would like to leave and pick up where they left off.

A video will play with the option to enter an answer. The answer will be checked on enter or by clicking Answer.

The user can also choose Reveal Answer if they do not know what the answer is, or choose Skip and Come Back to try a different sign and be asked the skipped sign again later on in their studying.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/31f52a4a-6d32-41ff-b17b-7d1d33d5beac)

If the submitted answer is correct, a toast-like pop-up should appear notifying the user and the next video should appear.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/6687146f-9a92-4a34-bea4-e778a6aab2b9)

If the submitted answer is incorrect, a toast-like pop-up should appear telling the user to try again. The video will not change until they get it right or choose Reveal Answer or Skip & Come Back.
![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/d9e24578-1e1e-4d0d-9c47-d02a403f29e7)

These are the HEX codes for the colors I chose.

![image](https://github.com/nrs32/TRAIN-GO-SORRY---pages/assets/38587739/acef5d6d-b872-4a37-844b-dc46b9beaa8c)