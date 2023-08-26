# Upgrade 12 & Accessibility
## Janurary 2022

**Update Angular and Firebase**
- migrate angular from 10 to 12
- migrate to firebase from 8 to 9
- replace tslint with eslint
- migrate from ts 3 to ts 4
- other dependency updates
- small changes like spacing and semicolons and removing un-needed code

**Improve Accessibility, Best Practices, and SEO**
- Fix use of exists on firebase documents to include the () so it actually works
- Add simple Content Security Policy
- Make login popup only appear on splash page for initial load (not dictionary or other pages)
- Add rel="noreferrer" to links so referer is not leaked to targets and the new browser context cannot access TGS
- Add alts to images
- Improve link text for datamuse link
- Add aria-labels to ion-checkboxes; video search bar; ion-progress-bars on study page
- Add aria-labels to study page ion-inputionic 