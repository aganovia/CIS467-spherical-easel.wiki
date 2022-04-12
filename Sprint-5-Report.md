# Sprint 5 Report

Prepared by: Amela Aganovic, Dawson Herner, Alexander Fang, Jacob Sydlowski

## Intended Progress

Some of our planned features were worked on in groups, so there may be overlap in team members&#39; responses.

**Amela Aganovic:** The primary feature Amela planned to complete was some exploratory development for export to GIF functionality. Because there wasn&#39;t enough time to get GIF export fully functioning (with this being the last developmental sprint), her goal was to lay the groundwork necessary for GIF export by finding a compatible node module and completing some tests using the export code already in place.

**Dawson Herner:** During this sprint, Dawson intended on working on disabling the export button given user input and a selected dropdown menu of specified formats. It was also planned to fix a bug when resizing the dialogue window where the preview and sliders overlapped when the size of the window was reduced. Along with this feature, it was a goal to complete the zoom exporting feature when a user zooms into the sphere and exports, only the zoomed portion is exported.

**Alexander Fang:** Alex had intended to finish the exporting zoomed-in selection. In addition, he was to help fix the PNG export bug. He also intended to help the team fix some of the other bugs so when development ended, there would be no loose ends. He thought it would be ideal to also finish other pieces of development (the share construction link), but was going to focus on the zoom. Lastly, he would help make the poster with the rest of the team.

**Jacob Sydlowski:** During this sprint Jacob intended on working on disabling the export button when there was an invalid user input. Jacob planned to help to assist in finding the bug where resizing the window causes the slider to overlap with the circle on the easel. Jacob also planned to do some exploratory work with accounting for the zoom on the easel.

## Progress Reflection

**Amela Aganovic:** Amela did some pair programming with team members to aid in minor UI fixes (completed), disabling the export button when invalid input was given (completed), and accounting for zoom factors in exported SVG/PNG images (incomplete). As part of export to GIF development, she was able to successfully get the app to export a PNG image, modify the PNG in some way, and export another PNG, to ensure that it was possible to generate GIF frames using the existing code ([e384cc4](https://github.com/aganovia/CIS467-spherical-easel/commit/e384cc4140b12dad443920978a879fe12c5fc3eb)). Following that test, she was able to successfully import [gif.js](https://jnordberg.github.io/gif.js/) for GIF encoding in the web app ([83ee3d2](https://github.com/aganovia/CIS467-spherical-easel/commit/83ee3d22d824bb605cd36732d7fe4e70ac900c8a)), and laid the groundwork to expand on this feature in the future. The app is currently able to export a GIF file with the correct user-defined dimensions, but there is still an issue with the actual GIF frames being stitched together that will need to be explored further.

**Dawson Herner:** The main accomplishments Dawson had achieved during this sprint were the input validation and the column resizing bug fix. The input was checked to only allow a certain range of numbers (200 to 1200), that numbers and letters were not accepted, and that a specified format must be selected. Once all three of these parameters were met, the export button would be enabled, allowing the user to export their constructions in the proper size ([3e81d87](https://github.com/aganovia/CIS467-spherical-easel/commit/3e81d8792a087e2a735711dff6c3fb51ca4f4e9d)). Dawson also helped with the resizing bug that overlapped elements in the dialogue box when the window size was reduced ([0e17891](https://github.com/aganovia/CIS467-spherical-easel/commit/0e17891d2a1c34505757a98cec51e1f0aef19960)).

**Alexander Fang:** Alex assisted Amela in fixing the export to PNG ([3bb582929](https://github.com/aganovia/CIS467-spherical-easel/commit/3bb582929a305facf7a343b0f1429ba0c5d6bd39)). The picture was being transformed off the screen so removing the transform did the trick. He also helped with disabling the export button. Jacob, Dawson, and Alex added some logic to make sure that the export was checking if the format had also been selected. Alex also did some digging into the zoom magnification factor and discovered some effects that could be used to isolate user zoom and apply it to the viewbox. He also did some testing and helped work on the final poster.

**Jacob Sydlowski:** Jacob was able to help to disable the export button when there was an invalid input of text or numbers out of range. Along with these there was a bug that allowed invalid input when switching back and forth between export options that was fixed. Jacob had a quick fix to the column resizing that prevented overlap ([13c7cba](https://github.com/aganovia/CIS467-spherical-easel/commit/13c7cbabf462ea16aa2878507ae34f76da3f80af)) but was further implemented by Amela where the slider was able to actually resize instead.

## Problems Encountered

**Amela Aganovic:** Amela noticed the issue with UI elements in the export window overlapping with each other when the web browser was resized. Finding the correct proportions for automatic resizing was a small roadblock that the team was able to resolve through trial and error. Another problem Amela encountered was finding and implementing a suitable module for GIF export. She initially tried gifencoder before realizing that it only supported server-side gif generation, which was incompatible with Spherical Easel because browsers do not have access to the necessary filesystem operations involved with it. She eventually tried and tested gif.js, which runs straight in the browser, to solve that issue.

**Dawson Herner:** Dawson&#39;s biggest issue was encountered when trying to disable the export button given certain requirements. In the code we called a function whenever the user checked if the input was valid or not. This function was called whenever the slider value was changed, a new character was added in the textbox, or a format was selected in the dropdown menu. The function here was passed a string and the issue was that the string could either be the user&#39;s input of the pixel size or the format of the image depending on what the last user action was. To fix this issue, Dawson created a variable that stored the last valid slider size that was only changed when the slider value was updated to a valid number.

**Alexander Fang:** Alex was going to try to apply the user&#39;s zoom to the export. This was going to be accomplished by multiplying the viewbox width/height by the zoom factor. It was discovered that the zoom magnification factor is calculated not only by user zoom, but also by canvas width. The team tried to isolate the user zoom from the canvas width, but found that the zoom in ratio is different between using the zoom tool and the mouse wheel zoom. The attempted method would not work this way. He will try one last time with a sponsor&#39;s recommendation.

**Jacob Sydlowski:** Jacob ran into an issue where selecting different export options allowed the export button to be enabled if there was an invalid input entered before switching export options. This was fixed by checking if the first action was a selected format action first. Jacob was unable to help to find a solution to adding zoom to the exported file. There are many factors controlling the zoom magnification factor causing it to be much more complicated than it seemed.

## Projected Progress

Sprint 5 was our last sprint for development. The team had other epics planned for Spherical Easel (text tool and customizable tool shortcuts), but realized over the course of the semester that the export feature was very involved with a lot of moving parts.

The focus of Sprint 6 will be completing all of the final deliverables for the course, such as the final title and abstract, demo video, lightning talk slides, final report, and final presentation. We will also ensure that our final repository is suitable to be handed off to our sponsors. We have fewer story points planned because the tasks shouldn&#39;t be as complex as they are time-consuming.

![](RackMultipart20220412-4-97m5z8_html_fc113da786d29f03.png)

## Update of burn down chart

https://i.imgur.com/WdRZzS8.png
![](RackMultipart20220412-4-97m5z8_html_f95cabd7b13ae098.png)

## Teamwork Reflections

Our team was able to stay on track by attending regular work meetings and meetings with the sponsors. In addition, we are very open to each team members&#39; ideas and willing to try all possible solutions. We will exhaust all of our efforts and when that does not work, we ask the sponsors for help. We also have a diverse skill set and the chemistry built over the semester has allowed us to work quickly and efficiently together. Our pair programming has been extremely beneficial; when one member runs out of ideas, the rest of the team is there to help get to the next step.

One way we could have improved would be completing as many story points as we did in previous sprints. However, this was because we had not factored in the time needed to complete our final poster.

## Conclusion

Overall our team has accomplished a good amount of work throughout sprint 5. Since this is our last development sprint, we will be moving more of our work time over to documentation of our project. At the beginning of the semester, our team was very ambitious with different features that we wanted to complete but as the semester moved on we realized what could actually be accomplished in a given workweek. Now we have a functioning export feature that allows the user to download their construction in various formats and sizes. New features that could be implemented by future groups include the ability to export a zoomed in section of a sphere and exporting to GIF, both of which we have explored ourselves.