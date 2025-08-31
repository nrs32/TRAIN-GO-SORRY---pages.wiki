# Dedicated Video Page, Upgrade 20
## June & August 2025

Highlights are upgrading from Angular 17 to 20 (wow, that was a lot!), and adding a dedicated video page for signs, which I hope improves TGS SEO.

### Technical
- Upgraded **Ionic to version 8**, and adjusted theming and dark mode for new requirements.
- Removed Cordova in favor of Capacitor; removed Protractor
- **Upgraded Angular from 17 to 20**, allowing:
  - Faster load times and improved app responsiveness for a smoother experience.
  - Enhanced support for modern browsers and web standards.
  - Resolved 2 critical, 13 high, 21 moderate, and 20 low vulnerabilities. There are currently **0 vulnerabilities** in the app. 
- Updated browserlistrc support
- Upgraded to Angular’s new control-flow syntax (`*ngIf` → `@if`).
- Made all components `standalone: false` for now
- Updated FontAwesome icon styling to address pkg updates
- Implemented Firebase updates such as using `provideAuth` instead of `getAuth` and wrapping `docData` in `runInInjectionContext`
- `"skipLibCheck": true` is a temporary fix to hide an [ionic issue](https://github.com/ionic-team/ionic-framework/issues/30650). It will be reverted once the issue is resolved.

### ASL Videos
- Created a dedicated video page to display ASL signs and no other content
- Updated existing sign links to direct to the dedicated video page

https://github.com/user-attachments/assets/7426c3d5-0ec1-453e-ac3d-f625ab9903be


- Added Mnemonics and other notes like LEXICALIZED or INITIALIZED to 14 signs. 
- Added thumbnails for all ASL videos [primarily for SEO]
- Updated video site map with video details and tags for SEO
- Improved index.html and fixed robots.txt for SEO

### Accessibility
- Updated the "About Us" page to use semantic html and removed the "See more" button from screen readers since they will automatially read all the text.