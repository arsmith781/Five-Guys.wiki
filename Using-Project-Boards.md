# Table of Contents
1. [Using Project Boards](#using-project-boards)
   - [To Do](#to-do)
   - [In Progress](#in-progress)
   - [Testing](#testing)
   - [Done](#done)
2. [Creating an Issue](#creating-an-issue)
3. [Managing Labels](#managing-labels)
   - [See Labels on the Project Board](#see-labels-on-the-project-board)
4. [Closing Issues](#closing-issues)
5. [Adding People to the Project Board](#adding-people-to-the-project-board)

***

# Using Project Boards
Project boards are a way for a team to manage a project and the tasks relevant to that project. Typically you will see 3-4 "panels" in the project board. They are typically To Do, In Progress, Testing, and Done.

## To do
The todo section of a project board is tasks that are yet to be started. These tasks can be assigned to a team member if set up as an `Issue`. See [Creating an Issue](#creating-an-issue) to do so. When these are created they should be assigned a category (bug, enhancement, new feature, etc) and a priority (1, 2, 3). Priority 1 is the highest (such as a bug that affects functionality) and Priority 3 is the lowest (such as changing the font of some text). More priority levels can be added if desired. 

## In Progress
In-progress issues are issues that are actively being worked on. Typically each person does not have more than a handful of issues in this category but they can have more than 1. Issues are added to this panel by dragging an issue from the `To Do` panel to the `In Progress` panel.

## Testing
Issues in the testing panel are issues that have been completed by an individual and **tested by that individual**. Issues in this category are declared to be done by the issue owner and just need a peer to review the code relevant to an issue and verify that it works. To add an issue to this category, simply drag an issue from `In Progress` To `Testing`. Some sprints may use this panel and some may not. 

## Done
These are issues that have been tested, documented, and verified. They either come from the `In Progress` Panel or the `Testing` panel (if using). If the testing panel is not used an individual should have thoroughly tested an issue and **_commented/documented_** what they did to fix the issue. Once issues are in this section they should not be moved back to `In Progress` unless there is a 15 minute bug fix. For longer work, a new issue should be created explaining what is being added/fixed. 

***

# Creating an Issue
Once a project board is created and linked to a project it is time to create a new issue. First click on the `+ Add Item` button as shown below. 

<img width="357" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/19635fd4-3dd6-4e1b-8846-44ab5909a96f">

Then enter a hashtag `#` and you should see options for the repo/branch the issue is related to. An example is below. 

<img width="446" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/69143d3b-9156-4bde-ac80-6318f746b4eb">

Then click on the repo you want to add an issue to. In this example, I will be using the `Sandbox` Repo. Once a repo is selected click the `Create New Issue` option in the dialog box. After doing so the following screen should open.

<img width="809" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/f349ddfc-4272-41be-aefa-20016ec2df09">

Enter the title and a **descriptive** description on what the issue to solve is. Scroll down and make sure that the `Assignee` and `Label(s)` are filled in. Once the issue is created you should see the following screen

<img width="371" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/8adf4cbe-e9df-4e98-b7ab-8a4eb6fa0d20">

For the label section you **must** enter the issue category (Bug, Enhancement, New Feature) and a Priority (1, 2, 3). These help manage what the issue relates to and what the priority level is. If you want to add a new label see [Managing Labels](#managing-labels)

To view the issue in its entirety go back to the repository home back and click on `Issues` from the toolbar. 
<img width="1028" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/1a2fa067-cf71-4057-a969-09fe0c072ecd">

You should be on this page. 
<img width="1359" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/4c9c8af2-20d5-4e8c-a692-72941e29e483">

After clicking on an issue you can view the history and some information about the issue. This is where comments go about the issue. If these comments are the final comments click `Close Issue` after adding those comments.

Another way to view this page is by clicking the three dots next to an item in a panel on the project board. Then open an issue in a new tab. 

***

# Managing Labels
Labels can be created by going to the issue tab and clicking `Labels`-> `New Label` Here is where you create a new label's title, description, and color for that label

<img width="1357" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/6f5f909f-5ea3-4d3c-bf92-a66371c28613">

***
## See Labels on the Project board.
By default, you can't see the label issues have on the project board, but this is a nice view to see. To do this go to the Proejct Board and click the arrow by `Backlog`.

<img width="1432" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/fa016fe0-eb94-4db3-b78c-dcadc82f459e">

Then select `Fields` -> `Labels`. Once doing this you need to select the `Save` button on the right side of the screen. 
<img width="630" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/8a635dd8-6602-4a43-843d-0bde0849b26e">

If save is not clicked the labels may not appear once you refresh the page

<img width="1438" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/17010e4d-bb6d-4034-83e0-d0708fd0800e">

As shown labels now appear in the project board. 

# Closing Issues
Once an issue is done and moved to the `Done` panel the issue is not closed. To close an issue go to the issue page (click 3 dots and open in new tab) and **Comment** on an issue then click on `Close with Comment`
<img width="936" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/ad63b555-84ed-4bf9-97ff-7fd7805c8086">

After this is done the issue is moved to the `Done` panel regardless of where it was before.
<img width="1440" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/5ba2a1a3-acb4-419d-9c75-0c90f7c9fa5c">

***

# Adding People to the project board
To add team members to a project board you must first go to the project board you want to add them too. Then click the 3 dots shown in the screen shot
<img width="1437" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/a5b7bf9b-a671-4825-8368-8366c6b27375">

Click `Settings` -> `Manage Access` and invite those you wish to add. For this class make sure to change the role of the people you are adding to `Admin`. This is done by clicking the box `Role: Write` -> `Admin`

<img width="1440" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/f35c8208-7b01-43a6-8b94-a7e0a199d76e">

Then invite the people (by username) who you want to have admin access. Then invite them to the project board.

[Go to Top](#Table-of-Contents)
***
Contributors: Adam Smith