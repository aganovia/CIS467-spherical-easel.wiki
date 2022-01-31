# Overview

Spherical Easel is an interactive web application for exploring spherical geometry. It is a Vue-based app designed for both students and researchers. This geometry consists of spherical points, lines, line segments, circles, and other objects on the unit sphere. One of the goals of the app is to facilitate all aspects of the teaching and learning of spherical geometry in a web browser with cloud based sharing. There already exists a substantial Typescript codebase that interfaces with Google Firebase. Spherical Easel takes advantage of web and cloud sharing technologies to create an engaging educational tool for students and teachers alike.

# Languages

Spherical Easel is largely written in Typescript, with some Javascript, Vue, HTML, TeX, and SCSS. As we are adding features to the already existing application, we will also be using these languages for development.

# Libraries, SDKs, and APIs

**VueJS:** The VueJS framework is used for the user interface.

**TwoJS:** TwoJS is used to render the interactive sphere.

**GifJS:** GifJS creates .GIF files from canvas elements.

**Google Firebase:** Firebase is used to store data (user information and constructions) in addition to password verification and cloud-sharing of constructions.

# Code Repository Organization

Our code repository is forked from Professor Dulimarta&#39;s original Spherical Easel repository.

The **master** branch will be reserved for the latest stable version of the application. This version of the app will be the most up-to-date and free from major bugs.

Additional branches will be created for new features as they are developed. Team members will largely work on their own branches. Once a development branch is completed, tested, and approved by at least one other team member, it will be merged into **master** with a pull request.

We will also use the [ZenHub](https://www.zenhub.com/) extension to support our SCRUM development methodology.

**New Issues:** Newly created issues as well as ideas for features or improvements.

**Epics:** All high-level features will be categorized as Epics. One Epic will be broken down into smaller user stories to be completed.

**Product Backlog:** Issues that are planned but not currently worked on, not filtered by specific sprints.

**Sprint Backlog:** Issues that are planned for the current sprint.

**In Progress:** User stories that have been assigned to one or more team members and are currently being worked on.

**Review/QA:** Stories that have been completed and are awaiting review before being merged into master.

**Closed:** Issues that have been fully completed, verified, and merged into the master branch, regardless of their original sprint.

# Development Environment

We will primarily use remote connections to EOS machines for development. This enables the development team to have a common environment. EOS machines already have all necessary libraries installed (node, npm, yarn). We may also test features on our local machines in addition to those in EOS.

Our primary tool for development will be VSCode. We will use the Prettier code formatter extension with the same configuration file already provided in the code repository to ensure formatting consistency.

# System Organization

The following system architecture diagram demonstrates the organization of the Spherical Easel web application, with specific file names color coded based on their location on the user interface (represented by the square with the left yellow sidebar, sphere, and right blue sidebar):

​​ ![](https://i.imgur.com/WIdd2eL.png)

The application is entirely client-based. The only back-end operations have to do with data storage, user login verification, and cloud-sharing, which are all handled by Google Firebase.

The codebase follows the [command pattern](https://en.wikipedia.org/wiki/Command_pattern) in which objects are used to encapsulate all information needed to perform a specific action at a given time (i.e. creating objects on the sphere workspace).

# Non-trivial Requirements

While our backlog contains eight features in total, our team has decided on three features to focus on during the semester, with approval from the sponsors:

1. Ability to export sphere constructions in various formats
2. Text tool with LaTeX code support
3. Customizable tool shortcuts on the sphere workspace

### Exporting Constructions

Because the application uses the command design pattern to manage commands for creating geometric constructions, each tool for creating an object on the sphere may invoke multiple command classes from a **src/command** directory. These command objects are then stored in an array and are saved in a command script that can recreate all saved geometric objects.

We will take advantage of this structure in place to export constructions into different formats (SVG, TikZ, PNG, etc). Instead of reconstructing objects on the visual canvas, we will translate/compile the commands to the desired target format. We may also need to parse the directed acyclic graph (DAG) held in memory in addition to the command array to recreate accurate constructions for exporting.

### Text Tool

Adding a text tool will likely be similar to adding a point object to the sphere. Hence, we will reference the code already in place that creates new point objects. We will have to make changes to how the tool displays and allow for it to accept user input. The app already automatically assigns internal labels to point objects, so we would modify the code to instead accept user input into the label assignment.

This text tool will also need to accept LaTeX codes and properly display them on the sphere. There are Vue packages that already handle this, such as [KaTeX](http://vuejscomponent.com/package?name=katex), which we will experiment with to accomplish this.

### Customizable Tool Shortcuts

We will be adding a feature that allows us to drag tools from the Toolgroup tab and place them as customizable shortcut buttons. Vue has a function called vue.draggable that can handle this functionality in order to help us to implement this feature.

The shortcuts need to be able to be stored to a user&#39;s profile in order to have them available upon their next login. Currently the tools are hard coded. In order to accomplish this we will need to have an array that is initialized when the user logs in adding their saved shortcuts back to the easel.

# User Interface and Mockups

Here is the user interface for the current version of the web app:

![](https://i.imgur.com/ElmBmNn.png)

The following subsections contain mockups for what the user interface would look like with our planned features implemented.

### Exporting Constructions

![](https://i.imgur.com/9YXk4qf.png)

### Text Tool

![](https://i.imgur.com/uJCy54E.png)

### Customizable Tool Shortcuts

![](https://i.imgur.com/ZFhhR2s.png)

# Data Storage

The application uses a Google Firebase backend for data storage, which is a cloud-hosted NoSQL database.

The database is currently organized into the four following collections:

- **constructions** : data on specific constructions which have been saved
- **sessions:** data on sessions created by teachers to control student activities (development in progress)
- **toolList:** data on tools implemented in the application
- **users:** user information such as usernames and passwords

# Division of Labor and Work Policies

Amela is the liaison for communication between the development team and the project sponsors She serves as the primary point of contact for sponsors regarding development. Alex is the primary note-taker for meetings between the sponsors and the development team.

All members of the team will be equally responsible for development and testing. Everyone on the team has little to no web development experience.

# Testing

Unit testing will be done using Jest, a JavaScript testing framework. There are already sample unit tests written for the current build of the application.

Ideally, the one writing tests for a feature will not be the same person who primarily programmed it in order to minimize blind spots and follow best testing practices. Our team will strive to follow this testing practice.

One common pitfall for development is the deprioritization of test cases. Hence, tests should also be written and executed throughout the development process rather than late in development to minimize time spent debugging and backtracking.

# Deliverance and Milestones

In our weekly meetings, our sponsors assign us general tasks that they would like us to work on. From there, the development team gathers at the start of each week to break down those tasks into user stories and conduct effort estimation. Because of this, effort estimation will likely take place twice per sprint rather than once.

Because our tasks are assigned to us week-to-week by our sponsors, this is our tentative sprint plan that is subject to change.

Pre-Sprint Work

- Prospectus
- Feasibility Study
- Heuristic Evaluation

Sprint 1

- Unit testing
- Export constructions in various formats

Sprint 2

- Export constructions in various formats
- Text tool
- Unit testing

Sprint 3

- LaTeX support for text tool
- Customizable tool shortcuts
- Unit testing

Sprint 4

- Customizable tool shortcuts
- Unit testing

Sprint 5

- Customizable tool shortcuts
- Unit testing

Sprint 6

- Final deliverables
- Final presentation