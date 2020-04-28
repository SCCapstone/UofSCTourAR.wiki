## April 27th, 2020
I pushed the final build to Test Flight for our M18 1.0 Release.

## April 26th, 2020
This week I fixed a major bug in our app that we discovered which was that quizzes did not save properly either. So I identified the root cause of the saving issue for quizzes and fixed that problem. With quizzes saving properly, I decided to also add metadata to our quiz file so that they could preserve state throughout sessions exactly until they were manually reset.

## April 19th, 2020
My task for this week was to fix the persistent storage bug we were having. To fix this bug, I reintegrated the ManageTourHistory script with the Tour History scene. Changed our file IO to write to a specific folder so that we wouldn't have to worry about a read-only environment. I identified why persistent storage was not working correctly - a combination of trying to write in a read-only environment and improper configuration of the ManageTourHistory and manageAchievements scripts. I fixed the problem with persistent storage in Tour History and in Achievements. Also, I improved the Tour History page so that it displays Tour Stop Name instead of Building ID. Used a tool called Prettify, to format our code perfectly to make it easier to read through.

## April 12th, 2020
This week I met wrote 11 new unit tests for the M13: Part 2 milestone. Met with the team to start discussing how we would split up the last few tasks. I was assigned to fix the persistent data bug we encountered in RC1. 

## April 5th, 2020
This week I met with the team to discuss the RC1 milestone and also testing for other groups. Additionally, I worked with Joe to explain the manageAchievements script I wrote to handle the Achievements File IO easily and help him integrate that script into the achievements page. Also, I worked with Prithvi in order to help him load the list of tour stops for the search bar. Finally, I tested the build and pushed our release to TestFlight.

## March 29th, 2020
I started to work on and help integrate the achievement tracking system.

## March 22nd, 2020
Started planning the integration of an achievement tracking mechanism triggered by app events.

## March 15th, 2020
Pushed a build to TestFlight to test out a new feature.

## March 8th, 2020
My team met this week to discuss the next milestone and decide who should be assigned to each issue.

## March 1st, 2020
This week I assisted get ready for the beta by helping integrate the JSON data into other parts of the application. Additionally, I helped merge a few PRs. Finally, I was responsible for building and uploading the application to TestFlight for the Beta Release.

## February 23rd, 2020
This week I assisted get ready for the beta by meeting with group members to implement by data management solutions from last week. I integrated the file management with the AR view and created a solution to dynamically load tour stops.

## February 16th, 2020
This week I closed two issues for the beta. The first was focused on integrating a way to load static assets from JSON files for our app (tour stops) and the second was focused on how to save and load user data files that will be customized and changed due to app events. I created classes for each type and met with the group to determine object definitions for Tour Stops, Achievements, and Tour history. With this issue, I also created classes to abstract the management of each of these object types so that we could easily and efficiently update them on specific app events (e.g. update tour history when a new tour stop is visited)

## February 9th, 2020
I met with my group to discuss how to break up the work for the beta milestone and assigned myself some issues to work on this week.

## February 2nd, 2020
Learned how to write Unit Tests for Unity and wrote four Unit Tests for Milestone 13 to test our Search feature and other very basic components. Handled the merging of PRs for the milestone and tagged the commit for M13.

## January 26th, 2020
Met with the team to determine the best way to test our application due to the semi-complex nature of its functionality. Ending up deciding to test with Unity.

## January 19th, 2020
Met with the team to discuss plans for the semester and overviewed all of the upcoming deadlines.

## December 5th, 2019
Working with my team on POC, And also helping prepare the presentation for M12. Also, I built and deployed multiple versions of the app to test flight and added my team members as Internal testers to the App Store Connect so that we could rapidly and efficiently deploy to TestFlight amongst us.

## December 1st, 2019
Working with my team on POC, I assisted with the development of multiple features for M11. Also, I managed test flight and started archiving builds for the team as well as creating deployments for the team and for demos.

## November 24th, 2019
Working with my team on POC, I handled two issues today for the POC M11 milestone and helped some of my team members working towards others. Also, I started a dev FAQ wiki page to keep all the build issues/common problem solutions in one place.

## November 17th, 2019
Working on the POC and got the application deployed on TestFlight successfully.

## November 10th, 2019
Met with the team today to plans for splitting up the work for the POC milestone and did some research for TestFlight. 

## November 3rd, 2019
Met with the team today to discuss M10 and I assisted the team in writing the responses concerning the Ethical, Legal, and Security Considerations.

## October 27th, 2019
I created and resolved a merge conflict, made merge commit. Helped other group members create their merge conflict also. Helped write build instructions in the readme.

## October 20th, 2019
I met with my team and we discussed the Milestone 8: Architecture requirement as well as wrote out a document of the architecture. My main contributions were assisting our model by contributing with my the saved instance state provided by iOS as well as helping discuss some of the data structures and classes that we would need to use.

## October 13th, 2019
I completed major work on and finished the demo project. I decided to focus on POC for touch detection of 3D objects in the AR View as well as our quiz page. I also focused on swapping between scenes as all of these components will be vital to our app and I wanted to ensure that I could learn and test their functionality now. My demo application spawned a 3D plane on tap during AR View and it would drop as many as you wanted. If you tapped on one of the planes placed it would bring up a quiz menu where I tested the UI aspect of this as well as focusing on it swapping back to the AR view once the question was answered correctly.

## October 6th, 2019
I met with my team and we decided what we would all be working on for the projects. Started working with Unity and working on the next milestone.

## September 29th, 2019
I met with my team on Monday to plan the expectations for all of the screen designs for M5: Detailed Designs. We elected to use Justinmind to create our application's screens so that we could all collaborate on the design easily. On Saturday I created the screens for the Quiz page and the Search page.

## September 22nd, 2019
Met with my team to plan and sketch out all of the screen designs for M5. I assisted in the discussion of the application page organization as well as in the application architecture discussion.

## September 15th, 2019
Met with my team to discuss Milestone 4: Project Description and Personas. I assisted with the structuring of the wiki's so that you could access the Persona's from the homepage and also wrote Persona 3 (Marie Calendar).

## September 8th, 2019
Began my personal log on GitHub.

## September 4th, 2019 
Met with the team to complete the M1: Form Teams Milestone. 
