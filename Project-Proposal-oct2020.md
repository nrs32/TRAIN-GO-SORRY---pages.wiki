# Senior Project Proposal 2
## October 2020
Department of Computer Science, Calvin University

Title: TRAIN GO SORRY (an ASL study tool)

About the title: TRAIN GO SORRY is one of the first American Sign Language (ASL) idioms that ASL students learn. It is very popular with students and represents the fun of learning ASL and it is also a milestone in becoming a more advanced signer, which we hope our app with help with. So this title fits the app because of its relation to learning, and it also promotes the credibility of the tool because only a person with strong knowledge of ASL would choose such a title.

Authors: Daniel Kuiper, Nikita Sietsema, Jason Pruim

Date: October 1, 2020

Mentor: Professor Norman

Honors Project: N/A

## Vision and General Overview of Proposal
### Background and Problem
There are many American Sign Language (ASL) dictionaries and study tools that allow a user to look up a word and see its sign, but there are limited tools for receptive learning - where the user is given a sign and has to identify its translation. This is a problem because in order to learn ASL or any language, a student must be able to quiz themselves on what they know. Without proper receptive learning tools, it is more difficult for a person to learn on their own.

### Brief Description of Solution Being Provided
The solution is to provide a tool that allows users to make custom lists of words they want to quiz themselves on and let them study those lists receptively by identifying the signs being shown. Our idea is to build a web app that has a dictionary of sign videos that users can add to their own custom lists of videos to study from later. When quizzing themselves, they will be shown videos from their list in a random order and will need to identify the English or GLOSS equivalent by typing it in correctly. ASL GLOSS is a written approximation of ASL where each sign has a designated label (written in all caps) along with other notes about how something is to be signed. This will allow people to test their ability to recognize signs and allow them to improve their receptive ASL skills.

#### Further details:
Nikita is creating our dictionary of sign videos by signing them herself, and we have about 600 videos right now. They are not currently open source. If the videos are small enough (since they are very short) we can store them locally but otherwise we will use a database or other service to store the videos, which we will embed in our web app without a complex video player. The videos will be shown when the user looks up a word in the dictionary and when they are quizzing one of their lists.

Our current plan is to have a user type (in GLOSS) the correct name of the sign in the video without any multiple choice or hints. This may require a ‘lenient’ answer checker that accepts close answers. We’ll keep track of how many the user gets right and wrong, and we’ll allow the user to review words that they got wrong and study them again.

### Your Interest and Qualifications
Daniel has little knowledge of ASL but does have an interest in developing tools to help people learn or create things, and is excited to see what he can discover along the way. With his limited ASL experience, he could be a good test user. With his CS experience at Calvin, he has the capability to contribute to the coding and design of the tool. In particular, he has experience developing an app for Android and is currently taking Web Development, which are both relevant to this project.

Nikita has 4 years of ASL experience and has been an ASL student herself. A tool like this would have been helpful to study with as a student, and being able to build an easy to use tool for current ASL students would be a great opportunity. American Sign Language is a beautiful language and it will be exciting to create a tool to help people practice, maintain, and even grow their vocabulary receptively. Nikita has been working in web development as an intern since freshman year, and the skills and knowledge from this experience (as well as CS courses at Calvin) will be extremely beneficial in developing this app.

Jason has very minimal knowledge of ASL besides numbers and letters. His family members have spent some time learning the language. He believes that it is important to understand one another and be better equipped to interact with others. Also, Jason does have coding experience with ionic and javascript.

### Review of Relevant Design Norms
We will discuss this in the future.

## Mentor Selection, Expert User and Collaboration
We reached out to Professor Norman to be our CS faculty mentor as he is experienced in web-development.

We have also connected with Nikita’s former ASL teacher at Northview High School, Kiesha Thomas. She currently teaches 2nd grade deaf, hard of hearing, and hearing students. She and other ASL interpreters at West Oakview Elementary may be interested in reviewing and testing the app. We may also be able to connect with high school ASL students/classes in Northview High School for user testing.

## Research Question
We don’t have an in-depth research question. We know that receptive study is essential for language learning and are seeking to provide that for people learning ASL.

## Development Approach
We’ve outlined a number of benchmarks in Trello to guide our development.

We’re building a web app in Ionic. Our first goal is to create a prototype app of static pages that will outline the current scope of the app, then we’ll add functionality from there.

Our next goal will be to make a decision on video storage and create a searchable dictionary of our sign videos with the GLOSS equivalent as the keys. The dictionary at this point will just show the video of the sign that was searched. (Users should also be able to browse/scroll the dictionary)

After the dictionary, we’ll implement custom list creation. This will eventually be linked with a user’s account for the creation of private lists, but for now will be stored locally, and will probably just reference the dictionary.

Next we will implement list quizzing, where we’ll display random videos from the list, keep track of which ones the user got right and wrong (or skipped), and allow the user to go back over the words they got wrong afterwards.

So far, everything above represents our core functionality. Additional goals beyond that will be: Improving answer recognition to be more lenient, creating user accounts, allowing a user to make a list public for others to search and study, allowing a user to quiz themselves from the dictionary, keeping track of words a user is struggling with.

## Quality Assurance
### Critical Delivery Dates
Oct. 1: Project Proposal due

Dec. 1: Progress Report (in CS 295)

Dec. 15: Draft project website and status report due

May 1: Final Presentation (in CS 295)

May 15: Final Deliverables due

### Reviews
We don’t have much of a plan for this yet. It would make sense to do some review of our progress with Professor Norman before each of the major deliverables, and it would be good to do some user testing as well when we have our main functionality (do this with Kiesha Thomas and her students?). These would likely be done online because of Covid-19.

It would also be good to have an ASL expert review our dictionary and approve its quality.

### Testing
Testing is essential for ensuring that our code works as intended and doesn’t break when we add to it. Test-driven development is a useful approach because it forces us to stay focused on exactly what functionality we expect from a feature, and tells us whether we have achieved that functionality before we move on to something else.

We’ll know that our project is a success if our core functionality works as intended without bugs. Due to time constraints, we do not plan on building automated testing for everything we build. Instead, we will manually test our code before we create a pull request or approve other’s pull requests. Since we are using an agile process, we will thoroughly perform manual testing repeatedly. Additionally, we plan to spend one hour each testing each other’s code and making sure everything still works about every two weeks.

Sometimes we may notice a bug or strange behavior. This will be documented in Trello so that we can ensure the bug does not reappear in the future. Obviously, a bug should also be fixed when it is found. We will also specify the intended behavior of different components and pages so that we can ensure this intended behavior is occurring.

We may be able to use a class of High School students from Northview High School as test users who can practice studying with our app and provide feedback so we can improve the app and provide a better user experience.

## Resources
Might need minimal (<$20/month) funds for video storage via firebase/something else, and possibly a domain name to host our website.

## Risk Analysis
"Do you have a dependency on others completing work for your project to be a success?"

We will depend on Prof. Norman and our user testers for quality but not the content or coding of our project. Seems unlikely to be a problem.
We will reach out to other mentors and students at Calvin if these issues come up.

"Is there any doubt about the availability of financial resources?"

No.

"Do you have a dependency on an expert user to provide advice and who may not always be available at critical times?"

We have an expert user but are not dependent on them for the functionality of our app, but rather for quality testing which is planned in advance. Should not be a problem.

"If success depends on testing by an outside source, are there any barriers to completing testing?"

Since it is a web app, online user testing should not be too much of a hindrance, but it is still not ideal.
We can use screen share and ask the user to explain their thought process when navigating the app.

"Will this project involve new skills for you?"
It will involve learning some new tools and languages but is not outside of what is already expected from  a CS major.

"Will there be anything preventing you from investing at least twenty hours a week on this at a minimum?"

Nothing outside of the ordinary. We just need to keep up with the work.
Commit to meeting with Prof Norman every week and reporting the work we did and the work we plan to do.

"Is there any potential of physical resources you have listed of not being available?"

No.