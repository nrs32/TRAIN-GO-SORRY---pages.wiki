# Retrospective + Demo
## April 2021

# Vision, Overview, and Design Norms
TRAIN GO SORRY<sup>[**1**](#titleFootnote)</sup> <a name="backTitle"></a> (TGS) is a free, receptive American Sign Language (ASL) study tool. The purpose of this tool is to provide ASL students with a way to test their ability to recognize signs and improve their receptive skills.

We provide a web-based platform for ASL students to build lists of ASL signs they wish to study from a dictionary of sign videos we provide. A student can choose to study one or more lists at a time. While studying, TGS will show a random video from the list(s) of words the student chose to study. The student must identify the sign in the video by inputting the name of the sign in GLOSS. ASL GLOSS is a written approximation of ASL where each sign has a designated label (written in all caps) along with other notes about how something is to be signed. 

Once the user submits their guess, they are told if their answer is correct or incorrect. If the student is incorrect, they may choose to continue to the next word or try again. Their overall success and progress is shown on the page.
This allows students to test their ability to recognize signs and allows them to improve their receptive ASL skills.

**Design Norms:**

**Cultural Appropriateness** - Technology should alleviate burdens while still preserving what is good. Technology used in education must be appropriate to the setting and should fit the culture in which it is being used.

(TGS should improve studying for students without taking away from the language or harming their learning success. This app should not be offensive or detrimental to Deaf culture, and should help users engage with the D/deaf community.)

**Aesthetic Norm** - “Good designs will have it all—aesthetic pleasure, art, creativity—and at the same time be usable, workable, and enjoyable.”<sup>[**2**](#designNormFootnote)</sup><a name="backDesignNorm"></a>


(TGS was designed with the express goal of being pleasing to the eye as well as fitting in with design conventions across other modern websites. Overall, aesthetics was taken into consideration from before the first line of code was written all the way through the end of the work.)

**Transparency** - Technology should provide clear and honest information. Users are not misled or confused by technical designs.

(Signs show in TGS should be accurate, match their labels, and include relevant details (such as “this sign is considared signed english”) so that users are not misled or confused about a sign’s meaning or uses. We are also transparent about the data we have to get from users and what we do with it.)

# Background / Research Review
There are many American Sign Language (ASL) dictionaries and study tools that allow a user to look up a word and see its sign<sup>[**3**](#otherStudyTools)</sup><a name="backOtherTools"></a>
, but there are limited tools for users to identify a sign from a video. This is problematic for learners because any person learning a new language must be able to communicate both expressively and receptively. This means that people must be able to speak/sign the language (expressive), in addition to understanding others when they speak/sign the language (receptive). ASL dictionaries provide videos with the name of the sign already visible, so users are not able to guess what is being signed in order to practice their receptive skills. Without proper receptive learning tools, it is more difficult for a person to learn on their own. 

For example, imagine yourself waving to someone. When you do this, you see the back of your hand waving on the right (or left) side of you. Now imagine someone else waving to you. This time you see the palm of their hand waving on the left (or right) side of you. When you are signing in ASL, you see a different view of your hands (palm-orientation) and the left and right sides of your view (visual-spatial plane) are flipped compared to watching someone else sign. For this reason, understanding what someone else is signing can be confusing.

This is where TGS comes in.

**Research Review**
Our project is not focused on research, but we mentioned that we were interested in providing a tool that could help answer: “What are the most commonly studied signs, and how long does it take for the average student to learn them? Which signs take longest for students to learn?” 

At this point, we do not collect information about the studying habits of our users. We do create ways for them to study words they repeatedly get wrong, or star words for separate study, but we do not store this information anywhere. If we did, the questions we posed may be answerable, but we do not think it would be valuable for us to do this. Instead, by allowing each individual to focus on their own trouble words, while collecting the minimum amount of data we need to provide a useful app, we are reducing the amount of personal information available on users over the internet while still providing a tool that helps users develop their ASL skills. 

# Design, Implementation, and Testing
**Design**
To create the front-end, we used Ionic with Angular and TypeScript. In the future, we may want to support a mobile version of this web app. We think that using Ionic may make that process simpler because it has built-in features that support cross-platform and mobile development. We also used Ionic components that help build a clean and simple front-end that works predictably. 

The app is designed for high school and college students (or any ASL student, but primarily this age range) to be able to easily and usefully study ASL vocabulary. Nikita wireframed a page or feature (focusing on both aesthetics and ease of use). As a group, we then tweaked the design and considered changes to improve the useability and draw attention to the main uses and goals of the app.

**Implementation**
First semester we focused on core functionality: being able to search an ASL dictionary; being able to create a list with words from that dictionary; being able to view and manage created lists; and being able to study those lists. 

The first half of second semester we focused on furthering the main functionality; connecting the main features to a firebase backend; allowing account creation and login; adding accurate definitions to every word in the dictionary (just under 2,000 words); adding helpful text throughout the app where previously there was placeholder text. 

The second half of second semester we focused on additional features and small details: adding a logo favicon; handling synonyms when studying (both signs with more than one meaning, or English words with the same meaning); letting users star words they want to study alone; letting users study only the words they got wrong; suggesting spelling suggestions for close guesses; allowing lists ot be organized into folders by drag and drop; allow users to share lists with others; allowing users to quiz themselves on the entire dictionary; adding a help page; and responding to user feedback to improve ease of use.

**Testing**
This app was heavily tested through interaction. Although automated tests save time and ensure that new features do not break old ones, tests also require a lot of time to write. Given our time constraint of two semesters (while also taking other classes and working jobs), we focused most on testing while we worked and continually testing previous work manually. We have a list of intended functionality, built over time, in our Trello board, which verbosely describes how things should work. This allowed us to achieve all of our deadlines and also add additional features which greatly benefited the students who tested our app. 

Each component has a spec file in which tests are written. Although we do not have many tests, we did build automated tests to ensure communication to our database would work correctly.

Lastly, we were able to connect with ~40 Northview High School students, as well as a small handful of other users including college students. These users provided in-depth feedback about our app through a series of specific and general questions such as: “Can you add 5 words to a new list all at once;” “Was this easy or difficult;” “Comments / Questions / Suggestions?”

This feedback pointed us to some areas of the site that needed improvement, and we were able to improve them. It also pointed out many of the things we did well. No bugs were discovered in this process as they had been previously caught and fixed.

# Results / Discussion
Based on the feedback from ASL students at Northview High School (and a small sample from other students), the app achieves our main goals of being useful to study with, easy to use, and aesthetically pleasing. Additionally, it has added value over similar tools (e.g. SigningSavvy or Handspeak). 

Below are representative quotes from our user feedback about the overall response to the app (spelling mistakes and typos have been corrected):

> “I really liked this app and **would use it over SigningSavvy.**”

> “I liked it a lot and I think **it’s going to help me a lot.**”

> “I like this one better; it doesn't have ads and it doesn’t reload your page every time you open a new page on the app [like SigningSavvy and Handspeak].”

> “I like it better than some because it is **easier to search.**”

> “It runs much smoother than other sites I have used and lets you save words to study later which is awesome!”

> “I haven't used Quizlet in-depth but **I loved how the study part of this app works.**”

> “I think it is **comparable to Quizlet.**”

> “It's very **easy to study.**”

> “It was **very helpful.**”

> “Very **easy to use.**”

> “The app is very nice. I can see that it was well thought of. **It has everything I would want to study with.** Great app!”

> “This website was very well put together.”

> “**Looks amazing!!**”

> “It is **very aesthetically pleasing.**”

> “It is very interactive and **easy to use.**”

> “It's very well structured and looks nice, I like it.”

> “Simple which is good.”

> “Love the colors.”

> “**I wish every help page was this helpful!**”

> “**Very intuitive.**”

> “It is a great tool to **learn the words quickly and efficiently.**”

We were also able to achieve all of our goals for the main features of the app described under “implementation,” as well as additional features. Additional features include: 
- List sharing (e.g., a teacher can create a list and share it with their students.)
- Providing spelling suggestions for close spellings so studying does not get penalized by poor spelling
- Dragging and dropping lists into folders for better organization
- Allowing words to be starred for filtered study

# Conclusion: Future Work and Implications
Overall we are very pleased with how TGS has turned out. Future work will mostly consist of management, adding more words to the dictionary, and possibly adding some bonus features. Additionally, building awareness of the app will also be crucial to actually making a difference with this tool.

TGS has huge potential to help ASL students learn vocabulary receptively so that they can better communicate with others by mastering vocabulary. It also has potential to see more use than other ASL tools, which may be harmful to the existing study tools built for profit.

# Acknowledgments
**Dr. Victor Norman:** project advisor. Professor Norman is a Computer Science professor at Calvin University in Grand Rapids, Michigan. He supervises TGS to make sure it stays on track and approves the developers' weekly plans. He is also a great resource when the developers have questions about how best to implement something or need other advice.

**Keisha Thomas:** ASL contact. Mrs. Thomas is Nikita’s former ASL teacher. She is currently a second-grade teacher for deaf, hard of hearing, and hearing students at West Oakview Elementary School in Grand Rapids, Michigan. She has helped review TGS for accuracy and shared the tool with other ASL interpreters. Mrs. Thomas also connected us to ASL students at Northview High School so that they could study with the tool and provide feedback on their experience.

**Marie DeRegnaucourt & Her ASL Students:** reviewers. Ms. DeRegnaucourt and her 2021 ASL students at Northview High School reviewed our app while it was in progress. Their time and feedback allowed us to improve the app for future users.

**Datamuse:** lexical search service. We use Datamuse in our app to provide most of our word definitions. We also use it to enable us to suggest guesses that are close in spelling or phonetically close to a user's guess so that students are not penalized for poor spelling or typos while studying. You can visit Datamuse here.

# References
Some of the sources we used for development include:
-   [Drag and Drop \| Angular
    Material](https://www.google.com/url?q=https://material.angular.io/cdk/drag-drop/overview&sa=D&source=editors&ust=1693443593075964&usg=AOvVaw1Dh8xe_7v8rTKgwvBybsVt)
-   [UI Components - Ionic Documentation
    (ionicframework.com)](https://www.google.com/url?q=https://ionicframework.com/docs/components&sa=D&source=editors&ust=1693443593076228&usg=AOvVaw3ShACJ8IVoqc_Yfz7haKdt)
-   [Ionic - Cross-Platform Mobile App Development
    (ionicframework.com)](https://www.google.com/url?q=https://ionicframework.com/&sa=D&source=editors&ust=1693443593076497&usg=AOvVaw0er11QO9DDR0mkU1TexLrQ)
-   Building Mobile app With Ionic - Josh Morony (resource from
    Calvin)
-   Datamuse (see Acknowledgements)

------------------------------------------------------------------------

<a name="titleFootnote">1</a>: **About The Title:** We chose to title our app using a name that would resonate with users. TRAIN GO SORRY is one of the first American Sign Language (ASL) idioms that ASL students learn. It is very popular with students and represents the fun of learning ASL and it is also a milestone in becoming a more advanced signer, which we hope our app will help with. So this title fits the app because of its relation to learning, while also promoting the credibility of the tool because only a person with strong knowledge of ASL would choose such a title. [go back to where you left off](#backTitle)

<a name="designNormFootnote">2</a>: Derek C. Schuurman, “Shaping a Digital World: Faith, Culture and Computer Technology,” in *Shaping a Digital World: Faith, Culture and Computer Technology* (Westmont: InterVarsity Press, 2015), p. 89. [go back to where you left off](#backDesignNorm)

<a name="otherStudyTools">3</a>: Signing Savvy is an ASL dictionary that allows users to create and study word lists by getting a random video of a word in that list, but Signing Savvy falls short in three main ways. First, users can not try again or skip a word while studying, and they can not see their overall progress or success. Second, users can not make their own lists or input guesses unless they buy a membership. Third, users can only study one list at a time, but cumulative study is crucial to learning. [go back to where you left off](#backOtherTools)
