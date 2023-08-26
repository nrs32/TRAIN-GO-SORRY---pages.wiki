# Virtual Scroll
## March 2021

- User can star words on the create-list page. Changes to whether a sign is starred should save even if that was the only change made while editing the list. Changes to whether a sign is starred should not cause the list being created to scroll back up to the top.
- User can study 1+ lists and be taken to the study page.
- On the study page they have the option to study starred or study all when they first enter the page. Studying starred should only show starred signs, studying all should show all signs.
- If the user chooses to study starred and there are no starred, they should have the option to study all or return to the view list page. Both options should work.
- If the user chooses to study all and there no terms in the list, they should be told this and asked to return to the view list page.
- While studying, videos can be changed from starred to unstarred by clicking the star in the top corner of the video. 
- While studying starred, if a video is unstarred, the video should remain and the user should still be quizzed on that sign for that round.
- At the end of study, the user can choose to study starred or study all again. If they studied starred the option to study starred should be tertiary and should say Again at the end. If they studied all, that option should be tertiary and say again at the end. The other option should be primary.
- If they study again and switch from studying starred to studying all, they should be quizzed on all signs. 
- If they study again and switch from studying all to studying starred, they should be quizzed on starred only.
- If they switch to study starred instead of all, but there are no starred signs, they should be asked to choose to study all or go to the view list page.
- If the user unstarred terms and chooses to study starred again, the newly unstarred terms should not appear.
- If the user unstarred terms and therefore studying starred will no longer have any starred terms, they should be told to choose to study all or go to the view list page.
- If the user stars terms while studying, and then chooses to study starred, all newly starred terms should also be available.
- There is an option to "restart & study starred" or "restart & study all" at the bottom of the progress column. If the user is studying starred, study all should show, if the user is studying all, study starred should show. 
- When the user chooses to restart & study starred, their studying progress should restart and they should only be quizzed on starred terms only.
- When the user chooses to restart & study all, their studying progress should restart and they should be quizzed on all terms.
- If a user is studying the entire dictionary, they should be taken right into studying without being asked to choose to study starred or study all.
- If a user is studying the entire dictionary, the option to study starred should not appear at the end of studying. 
- If a user is studying the entire dictionary, the option to restart & study starred or restart & study all should not appear.
- If the user is studying the entire dictionary, the option to star should not be available on the video on the study page.
- Progress, correct, and incorrect should all be accurate during each mode of study.
- Adding signs to a new or existing list in sign popover should still work and default to unstarred.
- When signs are starred or unstarred on the create list page the change should be updated in firebase on list Save.
- When signs are starred or unstarred during study, firebase db should be immediately updated to reflect this.
- Update the star icon so it is more obvious when a vid is starred
![image](https://user-images.githubusercontent.com/38587739/110867194-610dd800-8294-11eb-8d6f-71965d4b6f82.png)