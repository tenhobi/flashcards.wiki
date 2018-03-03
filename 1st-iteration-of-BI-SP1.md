# Technology selection

We have chosen very untypical technologies for our project. Let's talk a little bit about each technology selection and why we think this is the right technology to use.

## Logic and UI of mobile & web apps

Most people write separate "native" apps for mobile and web applications. At a first look, it might seems like a good desision – it's native, so speedy, right? In fact, the need to write not 2, but 3 or more applications, because Android and iOS has a different native technologies limits the process of developing apps even more. Now you have to write 3 *native* apps for your project. This is simply nonsense.

Another look at this difficulty is a "modern approach" with technologies around webview, as is Cordova project, React Native, Xamarin and much more. This seems very interesting and at a first look, you have all benefits from the web world plus you don't have to write 3 apps for 1 project. But, and this is a huge but, you still work in the browser. The browser slowes your application because of this browser layer and even now in 2018 there is a lot of people with old mobiles which cannot handle those browser mobile apps as well.

We like [Flutter](https://flutter.io), because it's super easy to develop apps with, it's super fast and everything works the same on each mobile device – no difference between Android version 6, Android version 8 or even iOS and this is huge! Flutter is Google's mobile framework focused on UI. I have to say the truth – you cannot controll the mobile API dirrectly, but you can use so-called [platform channels](https://flutter.io/platform-channels) to provide the functionality or data from the native platform language. So no harm. The technology is enjoable, easy to develop with and that's why we have chosen it.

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

Currently there is a really famous app for communication called [Slack](https://slack.com), but it's a lot focused at "pay-to-win" style, so we couldn't do group calls, group video calls etc. And the reason that almost every company uses it to communicate is just not enough. Because of this disadvantages we have chosen to try out [Discord](https://discordapp.com), the communication platform mainly focused at gamers, and it works perfectly for us. Discord is very similar to Slack with a difference that Discord is completely free – video calls, screen sharing, groups etc. included.

# Analysis of business processes

... [#13](https://github.com/tenhobi/flashcards/issues/13)

# Analysis of requirements – uc model

... [#14](https://github.com/tenhobi/flashcards/issues/14)

## Functional requirements

### Creating of training courses

The app will be able to create training courses and it's sections. The app will store it's name, description, tags, author etc., so each course could be find by multiple arguments from the search tool. Information will be entered manually by course author. Each section will have a set of cards, which is a pair of an expression and a list of definitions. The expression may be a text or an image. Definitions will be texts.

### Using of training courses

The app will provide an interface to use previously created courses in course preview (view with course's informations, list of sections, comments etc.) and training modes ("exam"). Training mode will use the set from one section or a bunch of sections, processes them and create a exam set of cards. The user may be able to choose which type of exam types will be used for the current exam.

### Commenting and rating of training courses

The app will provide a way how to comment and rate the course and how to comment it's sections. Each user can rate a course or it's sections only once, the same goes for comments. Each user will be able to add a comment.

### Searching of training courses

The app will provide search functionality which will search the course by it's name, description or it's tags. Searching by comments, material or training cards is not required.

### Managing of user profile

In the app the user will be able to set their's username, email, description and a bunch of links (e.g. link to social networks). The user will also be able to set specific device-related settings.

### Searching of users

The app will provide an interface to search a user. The user profile will show user's name, description, links and courses the user is working on.

## Non-functional requirements

### Availability via the web application

The application will be available on web in all modern (i.e. auto-updated) browsers, e.g. Google Chrome, Microsoft Edge, Mozilla Firefox, etc. Web application will be responsive, i.e. it will adapt according to device screen.

### Availability via the mobile application

The mobile application will be available bot on Android (version 5 or newer) and iOS (version 8 or newer).

### Indenpendency of applications

Both the mobile and the web applications will be able to set up every tool of the app, i.e. no app will miss the complete functionality.

# Analytical (domain) model of classes

... [#15](https://github.com/tenhobi/flashcards/issues/15)

![Domain model](https://user-images.githubusercontent.com/8071168/36635330-25c63a46-19b3-11e8-98b0-89729c7d5ff1.png)

Enums description:

`Rating.type = Course | Comment`

`User.link = List<Tuple<Facebook | Github | Web | ..., link>>`
