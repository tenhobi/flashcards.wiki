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
