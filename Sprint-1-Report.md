Prepared by: Amela Aganovic, Dawson Herner, Alexander Fang, Jacob Sydlowski

## Intended Progress

The focus of this first sprint was on unit testing. All members of the team planned to conduct personal research on Jest, the Javascript testing framework utilized for testing the application.

**Amela Aganovic:** Amela planned to complete unit testing for proper labeling of points plotted on the sphere, moving objects on the sphere with the move tool, and proper styling of objects on the sphere.

**Dawson Herner:** For this sprint Dawson planned to write tests for the measurements file. These tests included testing the length of a line segment, testing the distance between two points, finally testing the measurements of a triangle including the length of sides, angles of corners, and area of triangle.

**Alexander Fang:** Alex planned on writing a test case for the delete tool and to fix a bug that he discovered. After completion of this, he was to work on further jest testing.

**Jacob Sydlowski:** For this sprint Jacob planned to write tests for the measurement file Jacob specifically was working on writing tests for angle measurements.

## Progress Reflection

**Amela Aganovic:** Amela began by writing short and simple tests to ensure that when points are created on the sphere, the automatic internal label assignment (i.e. creating the first point labels it as &quot;P1&quot;) worked successfully. From there she created a new testing file to test the move tool, because no tests were in place for that tool (or other display tools) specifically. The first test she wrote for this created a point on the sphere and simulated the user clicking and dragging it with the move tool to a different location ([3ec16a5](https://github.com/aganovia/CIS467-spherical-easel/commit/3ec16a56e0214b4726cfa0fbd6c2dde8c6e41f8e)). For the last half of the sprint, she created more tests for moving different objects on the sphere with the move tool, as well as one that tested default styling options for a newly created point. She learned a lot about how the spherical easel web app is organized and how to use the Jest testing framework.

**Dawson Herner:** Dawson has completed test cases that check if the previous measurement count has been incremented when making a new measurement. Testing the length of a line segment and the distance between two points has also been implemented by Dawson. This process was completed by creating a line segment on the web app and using the measurement tool to calculate the precise coordinates and length of line. Then, using these coordinates, a measurement was created in the test case which then produced a length of the line. This measurement length was then compared to the length observed in the web app update ([57e4ff6](https://github.com/aganovia/CIS467-spherical-easel/commit/57e4ff6d5b910c1c67db1962dc042987957c9669)). This process was similar to testing the distance between two points and the length of triangle segments ([29760b4](https://github.com/aganovia/CIS467-spherical-easel/commit/29760b409bf39445d7265b1826ae850e4b1fab5b)).

**Alexander Fang:** Feature 1 that was worked on was a delete tool test case. ([27f1778](https://github.com/aganovia/CIS467-spherical-easel/commit/27f1778d809298cabd2774b4ffe810c9a27f3bce)) This test tool targets a bug from the previous version causing the delete tool to not work. Feature 2 Alex worked on was ([4cda816](https://github.com/aganovia/CIS467-spherical-easel/commit/4cda81668e0cc6e44de953ca6b4e5b830af21b7c)). This test makes sure that points on ellipses do indeed show up. These tests ensure the project will run as expected and lead to the fixing of a major bug.

**Jacob Sydlowski:** The test that Jacob worked on was the angle measurement tool ([89f7060](https://github.com/aganovia/CIS467-spherical-easel/commit/89f7060bd3ff1bb647c1b3b482c9dc46de821d56)). This measurement tool targets the testing of the angle handler. The angle handler has quite a few use cases on the spherical easel that need to be tested. Jacob worked on the triangle measurement tool used with the angle handler. These tests will provide feedback to make sure the angle handler is running properly.

## Problems Encountered

**Amela Aganovic:** Amela struggled somewhat with writing test cases because of her unfamiliarity with Jest and the workings of the web application, which she solved through personal research and receiving clarification on system organization from the sponsors. It was also difficult to plan specific user stories for the sprint because the sponsors did not have any specific requirements in mind with regards to testing; they more so wanted the team to test as much as we could and learn about the testing framework. Hence, we created more user stories throughout the sprint as we completed work. The team also agreed to slightly overestimate effort values for user stories to account for our lack of experience with using Jest. Amela believes that this worked well for the team and progress tracking.

**Dawson Herner:** Dawson started off having difficulties learning how to program using Jest, as can be expected when learning any new programming language. However, by reading articles and analyzing the previous tests in our project, he was able to properly learn how to write an effective test case. Dawson also had an issue with learning how to differentiate a triangle object with line segments. This caused a problem with calculating the area and angles of a triangle. However, by adjusting the target where the mouse was to be clicked, he was able to differentiate line segments and properly measure each side of a triangle.

**Alexander Fang:** Alex struggled with learning jest. In addition to the new coding environment, he also had to take time to get acquainted with the pre-existing code. Thirdly, there was a struggle calculating coordinates to test. Sponsor Will has been helping with the spherical geometry.

**Jacob Sydlowski:** Initially Jacob had some issues with running tests and some Jest installation problems in order to get the Jest tests to run. There were issues with memory allocation within Node.js. He believes the effort estimation may have been accurate due to issues initially running Jest and lack of experience with the application we were testing. To solve this issue Jacob had to give Node.js more memory to operate.

## Projected Progress

The team planned to work on adding export functionality to the web application for Sprint 2. That plan has remained the same following Sprint 1. For all user stories associated with the Export epic, our estimation was at approximately 70 story points. Because we completed 41/47 story points during Sprint 1, we planned 40 story points to complete for Sprint 2, as shown in our velocity chart below.

![Screen Shot 2022-02-14 at 12 57 15 PM](https://user-images.githubusercontent.com/48222640/153926701-739aabc4-bdd9-439a-a182-174952122a70.png)

## Update of burn down chart

[Burndown chart sprint 1](https://app.zenhub.com/workspaces/gv-mathematics-61e6c46ca793df00182c6fda/reports/burndown?entity=sprints&amp;milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC8yNTc1MDk&amp;invite=true)

![Screen Shot 2022-02-14 at 1 46 44 PM](https://user-images.githubusercontent.com/48222640/153926847-3e201563-f689-45a2-8cb8-55e98d5f1552.png)

## Teamwork Reflections

One of our team&#39;s strengths is consistent communication and meeting more than once a week. Teammates are quick to respond on the Discord channel and help each other debug problems whenever they arise. Teammates have also been flexible with user stories for this sprint as we have all been learning how to utilize scrum methodology.

One area of improvement for the team would be time management. Team members have been offloading much of the work towards the end of each week; most of our work hours occur on Thursdays. Going forward, we can get better at working progressively throughout the week or instead front-loading our work to more effectively manage our workloads.

## Conclusion

Overall, our team has tested a wide variety of different features within the Spherical Easel app. These features range from testing point labels and display tools to testing the measurement tools and editing tools. Team members tested scenarios that were not previously tested in the application, and even discovered a significant bug (delete tool not working properly) while doing so, which was valuable to our sponsors. This process involved exploring how the app works and coming up with ways in which we could ensure the quality of each feature. This increased the total coverage of unit tests on the web application.

[Here](https://github.com/aganovia/CIS467-spherical-easel/tree/sprint1) is the release of the application following sprint 1.