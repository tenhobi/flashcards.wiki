# Technology selection

We have chosen very untypical technologies for our project. Let's talk a little bit about each technology selection and why we think this is the right technology to use.

## Logic and UI of mobile & web apps

Most people write separate "native" apps for mobile and web applications. At a first look, it might seems like a good desision—it's native, so speedy, right? In fact, the need to write not 2, but 3 or more applications, because Android and iOS has a different native technologies limits the process of developing apps even more. Now you have to write 3 *native* apps for your project. This is simply nonsense.

Another look at this difficulty is a "modern approach" with technologies around webview, as is Cordova project, React Native, Xamarin and much more. This seems very interesting and at a first look, you have all benefits from the web world plus you don't have to write 3 apps for 1 project. But, and this is a huge but, you still work in the browser. The browser slowes your application because of this browser layer and even now in 2018 there is a lot of people with old mobiles which cannot handle those browser mobile apps as well.

We like [Flutter](https://flutter.io), because it's super easy to develop apps with, it's super fast and everything works the same on each mobile device—no difference between Android version 5 or newer and iOS version 8 or newer—and this is huge! Flutter is Google's mobile framework focused on UI. I have to say the truth—you cannot controll the mobile API dirrectly, but you can use so-called [platform channels](https://flutter.io/platform-channels) to provide the functionality or data from the native platform language. So no harm. The technology is enjoable, easy to develop with and that's why we have chosen it.

For web application, we have chosen the Dart version of Angular, [AngularDart](https://webdev.dartlang.org/angular). The main benefit is that it's written in Dart, which works well with our chosen mobile framework, so we could do a neat tricks as is sharing a logic (we assume around 70 % of the code) between the mobile and the web. Also Google uses AngularDart for their's big and critical applications like AdWords and AdSense, so it's kind of assurance the project will not be shut down right away.

Both AngularDart and Flutter works on top of [Dart language](https://www.dartlang.org), which is a modern languages developed by Google with delightful flexible tools. The biggest benefit for us is that you just write the code and you don't have to figure out a ton of bugs, it's just work as expected.

## Database

We have chosen the approach with no server, so creating some regular database would be probably kinda unpleasantly. Because we use another tools from Google, we wanted to try out also one another, [Firebase's Cloud Firestore](https://firebase.google.com/docs/firestore). Cloud Firestore ("the new, scalable, flexible database from Firebase and Google Cloud Platform") is indirect successor, or maybe we should say brother, of [Firebase's Realtime Database](https://firebase.google.com/docs/database). It has a new, more intuitive data model and also features richer, faster queries and scales better than the Realtime Database.

## Project & task management

From the beggining, this project was supposed to be open-sourced, so our instant choice was [GitHub](https://github.com). GitHub provides the best platform for open-source projects, because it's widely used, has great tools for collaboration such as issues, pull requests, wiki, support for 3rd party apps and much more.

We use issues for task management so we don't have to work with another tool. GitHub's issues supports assigning (even to multiple users), labels, milestones and can be closed using commits or pull requests simply by typing magic words like `fixes #7`, `closes #7` etc.

Each issue can have subtasks inside of it, represented as a list of checkboxes, which works nice with global statistics of how much is done.

Another options was [GitLab](https://about.gitlab.com) or [Bitbucket](https://bitbucket.org). GitLab is a really balanced opponent, but some of it's features are prohibited for non-paying users. Bitbucket has free plan only up to 5 users. Disadvantages of both platforms wouldn't be so bad for us, but GitHub is a standard for open-source repositories and it's free, so why not use it.

## Comunication

Every team need a platform to comunicate, and the mail, phones or face-to-face meetings are not the way you should go.

Currently there is a really famous app for communication called [Slack](https://slack.com), but it's a lot focused at "pay-to-win" style, so we couldn't do group calls, group video calls etc. And the reason that almost every company uses it to communicate is just not enough. Because of this disadvantages we have chosen to try out [Discord](https://discordapp.com), the communication platform mainly focused at gamers, and it works perfectly for us. Discord is very similar to Slack with a difference that Discord is completely free—video calls, screen sharing, groups etc. included.

# Analysis of alternative applications

... [#3](https://github.com/tenhobi/flashcards/issues/3)

## Memrise

## Tinycards

## Quizlet

## Duolingo

# Analysis of business processes

... [#13](https://github.com/tenhobi/flashcards/issues/13)

# Analysis of requirements—uc model

Analysis about requirements what "the client" would want us to do in this app.

## Functional requirements

### F1—Creating of training courses

The app will be able to create training courses and it's sections. The app will store it's name, description, tags, author etc., so each course could be find by multiple arguments from the search tool. Information will be entered manually by course author. Each section will have a set of cards, which is a pair of an expression and a list of definitions. The expression may be a text or an image. Definitions will be texts.

### F2—Using of training courses

The app will provide an interface to use previously created courses in course preview (view with course's informations, list of sections, comments etc.) and training or exam modes. Exam mode will use the set from one section or a bunch of sections, processes them and create a exam set of cards. The user may be able to choose which type of exam types will be used for the current exam. The training mode will be a basic separate mode for learning the expressions and it's definitions. The user will be also able to rate the course and add a comments.

### F3—Commenting and rating of training courses

The app will provide a way how to comment and rate the course and how to comment it's sections. Each user can rate a course or it's sections only once, the same goes for comments. Each user will be able to add a comment.

### F4—Searching for training courses

The app will provide search functionality which will search the course by it's name, description or it's tags. Searching by comments, material or training cards is not required.

### F5—Managing the user profile

In the app the user will be able to set their's username, email, description and a bunch of links (e.g. link to social networks). The user will also be able to set specific device-related settings.

### F6—Searching for users

The app will provide an interface to search a user. The user profile will show user's name, description, links and courses the user is working on.

## Non-functional requirements

### N1—Availability via the web application

The application will be available on web in all modern (i.e. auto-updated) browsers, e.g. Google Chrome, Microsoft Edge, Mozilla Firefox, etc. Web application will be responsive, i.e. it will adapt according to device screen.

### N2—Availability via the mobile application

The mobile application will be available bot on Android (version 5 or newer) and iOS (version 8 or newer).

### N3—Indenpendency of applications

Both the mobile and the web applications will be able to set up every tool of the app, i.e. no app will miss the complete functionality.

## Use cases

### User roles

#### User

An user is a regular user of the app. They can use courses, search for courses, search for users and set it's profile.

#### Author

An author (of a course) is the standard user plus they can modify their's courses' info, add or remove cards etc.

#### Moderator

A moderator is the standard user plus they can hide or unpublish ugly content.

### UC1—creation of a course

The user can create a new course by tapping on a create-a-new-course button. After that, a new window will appear with a bunch of input for inserting a name, description etc. After the user fill the inputs correctly, they can save the course as a draft—so it will be visible only to the user—or publish the course. After that the user becames an author of this course. If the user taps on the discard button, the filled data of this new course will be discarted.

### UC2—editing a course's informations

publish/unpublish/edit

### UC3—adding a section to a course

The author can add sections into the course. By tapping on add-a-new-section button, the new window will appear with a bunch of inputs for data such as a name, a description, a material etc. After the author fill the inputs correctly, they can save the section only using publish button. If the author taps on the discard button, the filled data of this new section will be discarted.

### UC4—editing a section's informations

The author can click on edit-section button, which will open the section's edit window. There the author can edit data, similar to creation of a section, and tap on edit or discard button which will save or discard the edit.

### UC5—adding a card into a section

The author can tap on add-a-cart button in some section. Then a new window will appear with 1-of-x choice input for determining card's expression type and a list of inputs for deffinitions and their's synonyms. Also the checkbox input for case sensitivity will be there. After filling the data, the author can tap on create button—and the card will be added to the target section— or on discard button.

### UC6—editing a card

The author can edit a cards's expression and definitions after clicking on edit-this-card button. The process will be almost identical to the creation of a card, except the save button will have different label, i.e. edit.

### UC7—choosing of types of an exam

If the user want to practise, they can tap on the exam button (custom-exam button) or practise button. If the user tapped on the exam button, all the types for exam will be applied. If the user tapped on the custom-exam button, a new window will appear with a list of types for exam. Then the user can activate or deactivate any of the types, but at least one must be active or the exam cannot be started. 

Basic types for exam:

* type an answer (text input)
* 1 out of X (radio buttons)
* true/false (checkboxes)
* pexeso matching (grid)
* tinder mode (swiping, true/false with only 1 card, mobile only)

The last button, practise button, will be only turning the cards and answering if the anwer was bad, almost or good.

### UC8—canceling of an exam

If the user no longer wants to continue in a current exam, they can cancel it by tapping on a exit icon. After the tapping, an confirmation window will appear and if tapped on yes choice, the progress will be discarded and the exam will be canceled. Otherwise the exam will continue.

### UC9—adding a comment

The user can add a comment to each course and section they have access to. If the user start typing into the input, the send button will activate. Once the comment is writter, the user can send it by tapping on the send button. Then the new comment will appear in the comment list.

### UC10—rating a comment

The user can rate any comment they see. On each comment, there is a star icon which is filled if the user have rated it, it's non-filled (i.e. with borders only) if the user haven't rated it yet. If the user taps the icon, the comment will become rated by this user.

### UC11—searching for a course

The user can search for a course by course's name, description, tags. Every info is inserted into one input. Tags are recognized as a string with a hash as it's prefix, other strings are name or description.

### UC12—editation of user's profile

The user can edit their's profile, such as a name (nickname), description, link etc.

### UC13—searching for a user

The user can search for any user by their's name.

## Summary UC × F

||F1|F2|F3|F4|F5|F6|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|UC1|✓||||||
|UC2|✓||||||
|UC3|✓||||||
|UC4|✓||||||
|UC5|✓||||||
|UC6|✓||||||
|UC7||✓|||||
|UC8||✓|||||
|UC9||✓|✓||||
|UC10||✓|✓||||
|UC11||||✓|||
|UC12|||||✓||
|UC13||||||✓|

# Analytical (domain) model of classes

... [#15](https://github.com/tenhobi/flashcards/issues/15)

![Domain model](https://user-images.githubusercontent.com/8071168/36635330-25c63a46-19b3-11e8-98b0-89729c7d5ff1.png)

Enums description:

`Rating.type = Course | Comment`

`User.link = List<Tuple<Facebook | Github | Web | ..., link>>`

# Wireframes

... [#28](https://github.com/tenhobi/flashcards/issues/28)
... [#29](https://github.com/tenhobi/flashcards/issues/29)
