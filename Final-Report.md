Prepared by Amela Aganovic, Alexander Fang, Dawson Herner, and Jacob Sydlowski

# Abstract

With the ease at which web applications can currently be made in addition to the endless feature possibilities they provide, one area in which technology is becoming increasingly utilized is in education. Interactive educational tools are becoming more adopted in classrooms and especially relied upon in remote educational settings. Technology allows for a more dynamic and hands-on approach to learning. Interactive digital educational tools do not have the same restrictions as traditional pen and paper learning materials.

Spherical Easel, created by the GVSU School of Computing and Math Department, is one such application that takes advantage of web capabilities to provide users with an interactive way to explore spherical geometry. It provides a customizable, interactive, and dynamic approach to putting spherical geometry into perspective. Users can plot objects such as points, lines, and circles on the unit sphere as well as determine distances, angle measurements, and other calculations automatically rather than by hand.

Team GV Math made several contributions to Spherical Easel, which include testing various tools, allowing the user to export their constructions to specified formats and sizes, validating user input to meet certain requirements, and adding user interface elements to support the export feature. Spherical Easel has endless possibilities for helping students, teachers, and researchers learn spherical geometry.

# Introduction

Spherical Easel provides users with an interface for exploring spherical geometry. It features an interactive spherical workspace in the center of the screen with a variety of tools for manipulating it.

The following system architecture diagram demonstrates the organization of the Spherical Easel web application, with specific file names color coded based on their location on the user interface (represented by the square with the left yellow sidebar, sphere, and right blue sidebar):

![68747470733a2f2f692e696d6775722e636f6d2f5749646432654c2e706e67](https://user-images.githubusercontent.com/48222640/165665135-6e10bc31-8a41-4ce3-a606-3cd119320220.png)

_Figure 1. System Architecture_

The application is entirely client-based. The only back-end operations have to do with data storage, user login verification, and cloud-sharing, which are all handled by Google Firebase.

The codebase follows the command pattern in which objects are used to encapsulate all information needed to perform a specific action at a given time (i.e. creating objects on the sphere workspace).

## Exporting Constructions

The primary developmental focus for this project was adding the ability to export spherical constructions to a target file format. The system now supports exporting spherical constructions to SVG and PNG formats, with the option to define square pixel dimensions for the exported file between 200 and 1200 pixels. The system is set up to support GIF export in the future, but such functionality is currently unavailable.

### User Interface

New user interface elements were added to Spherical Easel to allow an interactive and visually appealing learning experience. Various UI elements include:

- Export icon in the application bar &nbsp;&nbsp;&nbsp;&nbsp;(Figure 2)
- Dialog boxes for sharing and exporting &nbsp;&nbsp;&nbsp;&nbsp;(Figures 3-4)
- Button for copying shareable link &nbsp;&nbsp;&nbsp;&nbsp;(Figure 3)
- Image preview of exported file &nbsp;&nbsp;&nbsp;&nbsp;(Figure 4)
- Slider for exported file dimensions &nbsp;&nbsp;&nbsp;&nbsp;(Figure 4)
- Dropdown menu for target file format &nbsp;&nbsp;&nbsp;&nbsp;(Figure 4)
- Export/cancel buttons &nbsp;&nbsp;&nbsp;&nbsp;(Figures 3-4)

Below are images of the new UI elements that were added to Spherical easel.

![figure2](https://user-images.githubusercontent.com/48222640/165665529-405f1df9-8ea3-4596-a2d4-2fca878d65ee.png)

_Figure 2:_ Export icon (second) in app bar

![figure3](https://user-images.githubusercontent.com/48222640/165665577-5f95f6eb-0e8a-4838-ab5d-c4fc4fa5919e.png)

_Figure 3:_ Share Construction window with Export button ![](RackMultipart20220428-1-hupy95_html_94dca3ff6490d6bd.png)

![figure4](https://user-images.githubusercontent.com/48222640/165665584-cac85d9f-1235-4ede-b5d6-44774adbe9a3.png)

_Figure 4:_ Export window with image preview and options for size and format ![](RackMultipart20220428-1-hupy95_html_4ebecc4236b4404b.png)

### Input Validation

One principle of effective web design is preventing and handling user error as much as possible. As such, our team made sure to implement appropriate input validation and user feedback mechanisms to ensure a smooth and satisfying user experience. To prevent user error in using the export feature, the export button is only enabled when:

- Exported file dimensions are between 200px and 1200px
- Manual text box input is an integer between 200 and 1200, inclusive (i.e. no alphabetic characters)
- A valid export file format is selected from the dropdown menu (SVG, PNG, or GIF)

All other input that is entered/not entered in will not be valid input and the export button will be disabled as follows.

![figure5](https://user-images.githubusercontent.com/48222640/165665597-0b0d04ff-d423-4faa-96f3-3742fd70418c.png)

_Figure 5. Input Validation_

## Non-functional Requirements

### Heuristic Evaluation

Before beginning any development on the spherical easel application, our team worked with the application in order to test features, usability and design of the application. Each team member completed a heuristic evaluation of the web app in order to document any issues with functionality or usability.

### Unit Testing

At the beginning of our venture, we became acquainted with the app by doing unit testing on existing features. Tests were made on line segment measurements, various move tools, point label tool, point styling, background/foreground point, as well as the delete tool. We were able to find a dependency that prevented points from being deleted that were plotted at intersections of line segments. After identifying the bug, our sponsor&#39;s were able to narrow down the cause of the issue and fix it on the online application that was already deployed. The unit testing was important in ensuring our app&#39;s integrity and new users wouldn&#39;t be deterred by glitches.

# Areas of Technical Growth

## Amela Aganovic

Prior to this semester, Amela had very limited experience with web application development, and no experience with Vue specifically. She learned a lot about usability and effective user interface design by completing a heuristic evaluation of the web application before starting official development. She also greatly improved her reactive programming skills by completing both front-end and back-end work on the application.

Amela had previous experience working on a scrum team, but not with managing projects and writing user stories herself. She acted as the scrum master for the team and learned a great deal about project management and scrum methodology in doing so.

## Alexander Fang

Alex learned how to code in VueJS from the ground up. He learned a lot about web app plugins and layers of HTML. He learned about SVGs. He also got to practice a little bit more with unit testing. In addition he found out about spherical geometry. It turns out that distances and measurements are not calculated that same way as in 2 dimensional spaces. He learned how to work on github a lot more, but there is still room for improvement, specifically with merges. Alex had also never worked on a project as large as this before and it took some time to become acquainted with all the code.

## Dawson Herner

Prior to this project, Dawson has had some prior experience with creating web applications using HTML. However, using using typescript and Vue was an entirely new learning experience for him. He learned how to better work on a sprint team that has weekly meetings with requirements due each week. Dawson was also able to expand his knowledge on input validation for checking the parameters for certain areas where users are allowed to enter in input. He has also expanded his knowledge on both front end and back end development.

## Jacob Sydlowski

Jacob was new to web application development and VueJS. Jacob was able to get more comfortable programming in VueJS and using typescript. Jacob learned more about differences between different VueJS libraries such as vuetify and bootstrap. However, there is still much more to learn in the web development space. Jacob also learned more about debugging in web browsers with the console and how different web browsers sometimes process the same code differently. Jacob had learned to work better with a team and learned more about working with the scrum approach.

# Software Engineering Code of Ethics and Professional Practice

**2.01.** Provide service in their areas of competence, being honest and forthright about any limitations of their experience and education.

- We were honest with our sponsors about the limitations of our experience. No members of our team had experience with Vue applications prior to working on this project. As such, we sought guidance from them whenever appropriate.

**2.03.** Use the property of a client or employer only in ways properly authorized, and with the client&#39;s or employer&#39;s knowledge and consent.

- We met weekly with the sponsors and kept them up-to-date on the changes we made. We never made changes to the app without informing them and receiving their approval. If they did not approve of certain changes, we would modify them.

**3.07.** Strive to fully understand the specifications for software on which they work.

- Our team conducted extensive personal research on the relevant technologies and concepts used in the app in order to understand the software. Such items included Vue/Vuetify, Firebase, computer graphics, and spherical geometry. We also manually tested and experimented with the app to understand its existing functionality.

**3.10.** Ensure adequate testing, debugging, and review of software and related documents on which they work.

- Our first developmental sprint was focused on unit testing. We expanded test cases for existing tools, and wrote tests for then-untested tools and features.
- Moreover, our ZenHub user stories could not be closed out until they were reviewed and tested by another team member. This way we kept each other accountable and ensured the quality of our work.
- All team members reviewed produced documents. Deliverables were not submitted until every team member gave their approval on them.

**4.03.** Maintain professional objectivity with respect to any software or related documents they are asked to evaluate.

- We did not allow our personal opinions to interfere with the software we were creating. For instance, although we personally disliked the inclusion of a slider for defining file dimensions, we remained objective with the wishes of the sponsors.

**6.08.** Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work.

- We reported all bugs to our project sponsors as we came across them in order to be fully transparent. This also greatly benefitted the team because the sponsors are the most familiar with the software and were able to solve many of our issues. We corrected all of the errors that we were responsible for, sometimes with guidance from our sponsors.

**7.02.** Assist colleagues in professional development.

- We conducted a lot of pair programming this sprint. This way, we received experience both with programming and detecting errors in others&#39; work. Team members assisted each other when needed.

**8.04.** Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.

- Our first sprint focused on unit testing and learning about the existing web application. We also completed a heuristic evaluation of the app to understand its existing capabilities.

# Teamwork Reflection

Overall, Team GV Math was able to accomplish a large amount of work throughout the semester. Since most of our work was done in small groups from pair programming, teamwork was vital to the success of the project. Being able to properly communicate available meeting times and scheduling conflicts via Discord was just one way that Team GV Math collaborated with one another in order to be successful. Also meeting in person once a week with our sponsors ensured that everyone was up to date on features that needed to be implemented. When working on features with pair programming, struggles were easily overcome as we would all work together in order to solve a problem. All in all, Team GV Math excelled in our communication and teamwork skills throughout the semester and the final product is a great representation of our hard work.

# Conclusion

At the beginning of the semester, our team was very ambitious with different features that we wanted to complete but as the semester moved on we realized what could actually be accomplished in a given workweek. Now we have a functioning export feature that allows the user to download their construction in various formats and sizes. New features that could be implemented by future groups include the ability to export a zoomed in section of a sphere and exporting to GIF, both of which we have explored ourselves.

## Major Challenges

Our team had a number of challenges throughout the semester falling in the categories of learning to navigate the codebase, writing unit tests, exporting constructions, zooming, and dealing with bugs that disabled sphere. First off, understanding how to use Vue and learning how to navigate through the existing web application&#39;s source code seemed to be a large task to accomplish as there were over 50 files all interacting with one another. This led to difficulties with writing unit tests, but also gave us an opportunity to focus on a set number of files and features to deeply understand.

Another challenge we faced was learning how to download our construction on to our local machine. Since our construction was rendered with SVG, we had difficulties finding a module that was coompatable with our existing system when converting our SVG to PNG. Also when dealing with converting to PNG we had a bug that froze our construction window whenever a sphere was exported to PNG that was due to the current SVG sphere workspace being converted to PNG. We fixed this issue by creating a clone of our SVG construction and then converting the clone to PNG.

With both SVG and PNG we had a few issues with sizing our constructions to the proper dimensions. This was due to our exported construction being scaled based on a scale factor and not actual pixel size meaning if we were to scale our image by two, our construction would be two times as large as the original construction. To solve this we found a function that resized our construction given a set pixel size.

## Future Work

## There is room for many more features. We would like to see the export to GIF and zoom export features fully implemented as we feel we have laid a good foundation for future teams to work on. Other features might include a favorite tools component as well as latex conversions. There is also a plan to create a classroom like environment where students and teachers will be able to interact on Spherical Easel.

## Key to Success

Some major keys to success are meeting regularly with your team as well as sponsors. Good communication would include updating the storyboard frequently and not being afraid to ask for help. Pair programming was very effective for us so that we could combine our efforts and tackle a single problem faster. It allowed us to help each other because we were all caught up on what was going on and where one person might slow down, another team member would quickly have a solution. Being kind and open to each other&#39;s ideas made working on this team fun and something that we actually wanted to do which allowed us to accomplish more.