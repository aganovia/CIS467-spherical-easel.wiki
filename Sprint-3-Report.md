Prepared by: Amela Aganovic, Dawson Herner, Alexander Fang, Jacob Sydlowski

## Intended Progress

The focus of this sprint was the Export Constructions epic. The team tried a paired programming approach during Sprint 2 that worked exceptionally well, so we subdivided into two teams this sprint.

**Amela Aganovic and Alexander Fang:** Amela and Alex planned to work on the Export to PNG feature of the web app. The intended functionality entails the user clicking the Export icon in the app bar, opening the Export Construction window, selecting &quot;PNG&quot; as the target format, and clicking &quot;Export&quot;. The app would then save the user&#39;s current spherical workspace as a PNG image to the user&#39;s machine. They planned to tackle this by extracting the already existing SVG for the spherical construction and converting it to a PNG image that would save to the user&#39;s machine.

**Dawson Herner and Jacob Sydlowski:** During this sprint Dawson and Jacob wanted to have a way to change the dimensions of the downloaded SVG. This was broken into two sections, having the developer able to change the size of the SVG in the code and having the user able to change the size of SVG using the provided slider. It was also our goal to provide validation checking for the slider checkbox that controlled the size of the SVG download. This validation checking mostly involved limiting the input of the user to only entering in numbers between the min and max values with no letters or special characters as inputs.

## Progress Reflection

**Amela Aganovic and Alexander Fang:** Alex began by trying to import a number of node modules to support SVG, such as [save-svg-as-png](https://www.npmjs.com/package/save-svg-as-png), which proved unsuccessful ([3a1b6bc](https://github.com/aganovia/CIS467-spherical-easel/commit/3a1b6bc9b579066e324424dadb428e35c89b72eb)). Amela then tried to manually convert the SVG to a PNG image using existing Javascript functions, which ended up saving only a blank image PNG to the user&#39;s machine ([7e9d55f](https://github.com/aganovia/CIS467-spherical-easel/commit/7e9d55f9b4f69c1b80c101e4e024ab64a17ead58)). In the end, Alex was able to import the [d3-svg-to-png](https://github.com/JuanIrache/d3-svg-to-png) module and successfully export the spherical construction to the user&#39;s machine ([b931dbb](https://github.com/aganovia/CIS467-spherical-easel/commit/b931dbb9f15c92256d19f77f911efa3dd5fe6074)).

**Dawson Herner and Jacob Sydlowski:** During this sprint Dawson and Jacob completed the developers ability to change the size of an SVG ([f2f7b83](https://github.com/aganovia/CIS467-spherical-easel/commit/f2f7b835e686efcc50c1b16ac35b63a8b93c5002)) and researched ways to provide validation checking from the user. They discovered that Google Chrome provided validation checking with the given code but Firefox did not limit the users input to only numbers ([a674725](https://github.com/aganovia/CIS467-spherical-easel/commit/a6747257a7659ca977fe04d87dd12fb3b7b432b5)). This was done with the use of console.log() statements that allowed the developers to view what values the user inputs. The validation issue with Firefox is something that will have to be further investigated in the next sprint.

## Problems Encountered

**Amela Aganovic and Alexander Fang:** The main issue with exporting to PNG was the lack of reliable modules. We had to try at least 5 different SVG to PNG modules before one would work with a simple &quot;yarn add&quot;. It was troublesome figuring out what the issue was due to the fact that there were multiple different issues. Some modules were outdated, some didn&#39;t work independently, and it can be especially difficult finding references for Vue code. Just by trying more options, we eventually got one to work with a simple import. We were able to successfully export the construction as a PNG image, but it created another bug where the workspace is disabled after saving the image, which we will investigate in the next sprint. Another issue we faced was determining the right selector for exporting the correct SVG element (the spherical construction). Once we figured out how to access the construction, it was much easier to convert it to PNG for export.

**Dawson Herner and Jacob Sydlowski:** There were challenges with regards to changing the dimensions due to how the sizing matrix worked on the easel itself. We struggled with changing the size of the SVG and the window the SVG is being displayed on. This is an issue we will be looking at in our next sprint. Another problem that we faced was the fact that different browsers had different results when displaying data, leading to other checks required to validate data for Firefox. In this case when the user entered a size in Google Chrome, only valid numbers were allowed as expected. However, when Firefox was used, invalid numbers and letters could be entered in by the user. We will have to check for valid input and warn the users of any errors in our next sprint.

## Projected Progress

This is the second sprint the team has spent working on the export functionality for Spherical Easel. We would have liked to get started with the Text Tool epic around this time, but with development as it is now, it appears that the Export epic is more involved than initially anticipated.

As this sprint was only one week long, we planned around half the usual story points. Our first two sprints had around 40 story points each, so we planned 21 story points for Sprint 3 and completed 18 of them.

We currently have 40 story points planned for Sprint 4 in line with our previous two-week sprints.

[Velocity Chart: Sprint 3](https://app.zenhub.com/workspaces/gv-mathematics-61e6c46ca793df00182c6fda/reports/velocity?invite=true)

![Screen Shot 2022-03-15 at 9 08 34 AM](https://user-images.githubusercontent.com/48222640/158384688-7756f440-3aac-4114-88d9-3c72be9ccbd1.png)

## Update of burndown chart

[Burndown Chart: Sprint 3](https://github.com/aganovia/CIS467-spherical-easel/pull/58#workspaces/gv-mathematics-61e6c46ca793df00182c6fda/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC8yNTc1MTE)

![Screen Shot 2022-03-15 at 9 10 03 AM](https://user-images.githubusercontent.com/48222640/158384781-2fcd8bf6-bf3b-444c-927c-338a8628fd74.png)

Note: the last day of this sprint was Sunday, March 6.

## Teamwork Reflections

Our team meets regularly and we are in constant communication via Discord. We also seek guidance from the sponsors and try to spread our work evenly throughout the sprint. We have great initiative and time management skills. We also are not afraid to try many new things like pair programming, which really helped us understand the code and move forward as a team. Subdividing into two sub-teams helped us work more efficiently and stay on the same page regarding progress.

Our team could perhaps improve on effort estimation. For instance, sometimes there are larger user stories that could be broken down into smaller ones. This is not too big of a concern, because we usually take care of the entire issue before the end of the sprint.

## Conclusion

Overall, our team is happy with the work we were able to accomplish. We were able to clear almost all of our story points before spring break. In addition, we were able to complete about half as many story points as a standard 2 week sprint in 1 week, so our efficiency is stable. We have made great progress on the export feature and look forward to adding GIF as an export option in the future.