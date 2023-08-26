# Misc Bug Fixes
## March 2021

- add loading for remember me so that app has time to log them in and get their data before they navigate to other pages
- Suggest users view the app on a larger device when the screen starts to get too small (approx. 690px). The warning will typically appear on phones, and not on tablets or computers.
- allow opening a folder with double click
- make "New Folder" be placeholder text so that we can edit folder names without having to delete the "New Folder" text
- Data is loaded corrected on create account, login, and remember me automatic login
- folder path shows correctly on first entering app and when opening a folder
- Folders can be created and renamed without error and appear on the view-list page
- folders can be opened without error and subfolders can be made
- lists can be made without error and appear when re-ending the view-list page
- User info should be stored in session storage so that they can refresh ANY page without being asked to login and without any error about the page not being accessible. This means a user can also refresh the splash page, for example, and they should still be logged in in the top right corner after the loading icon disappears.
- On the view list page, if a user (WITH or WITHOUT remember me) refreshes the page, they should see a loading icon while their data is loaded. They should not be told they need to login or that the page is not accessible.
- On the view list page (w/ or w/o remember me), occasionally, the subscriber for data does not subscribe in time due to refresh and re-login timing. This means the data never gets updated and we either load forever or get an error. Instead, we should try to re-subscribe in user-service up to 4 times. After 4 tries, if we still do not any data, we should show the user an error. **Note**: I have never gotten the error myself. ~75% of the time loading works perfectly on the first try. The rest of the time it has worked for me by the second try, so I never see the error (except the one I print in the console).
- On create list page (w/ or w/o remember me), same thing as view lists. Try to fetch data 10 times then give error. I have never gotten the error, and it usually works on attempt 1 or 2.
- On study page (w/ or w/o remember me), same thing as view lists. Try to fetch data 10 times then give error. I have never gotten the error, and it usually works on attempt 1 or 2, but one time it took 6 tries.
- If the user does not have remember me and closes the tab, then opens the app in a new tab, they should not be logged in.

**Login Issue Fixes:**
- Per some user suggestions, show a snackbar on login and logout
- This PR fixes the bug where you can enter the `view-lists` or `create-list/new/0` URLs while not logged in and then close out of the redirect modals and still remain on the non-functional page. Instead, when a user is not allowed to access those pages, they will automatically be redirected to the splash-page and then given the warning. 
- This PR should fix all issues listed in [this trello story](https://trello.com/c/4A6V4WQ1/333-login-problems) The main issue is described above.