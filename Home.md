GitHub

GitHub is a code hosting platform for version control and collaboration. It lets you and others work together on projects from anywhere.
You’ll create your own repository and learn GitHub’s Pull Request workflow, a popular way to create and review code.
Step 1. Create a Repository
A repository is usually used to organize a single project. Repositories can contain folders and files, images, videos, spreadsheets, and data sets – anything your project needs. We recommend including a README, or a file with information about your project. GitHub makes it easy to add one at the same time you create your new repository. It also offers other common options such as a license file.
Your hello-world repository can be a place where you store ideas, resources, or even share and discuss things with others.
To create a new repository
1.	In the upper right corner, next to your avatar or identicon, click  and then select New repository.
2.	Name your repository hello-world.
3.	Write a short description.
4.	Select Initialize this repository with a README.
![](https://guides.github.com/activities/hello-world/create-new-repo.png) 
Click Create repository.

Step 2. Create a Branch

Branching is the way to work on different versions of a repository at one time.
By default your repository has one branch named main which is considered to be the definitive branch. We use branches to experiment and make edits before committing them to main.
When you create a branch off the main branch, you’re making a copy, or snapshot, of main as it was at that point in time. If someone else made changes to the main branch while you were working on your branch, you could pull in those updates.
This diagram shows:
•	The main branch
•	A new branch called feature (because we’re doing ‘feature work’ on this branch)
![](https://guides.github.com/activities/hello-world/branching.png)
Here at GitHub, we use branches for keeping bug fixes and feature work separate from our main (production) branch. When a change is ready, they merge their branch into main.

To create a new branch
1.	Go to your new repository hello-world.
2.	Click the drop down at the top of the file list that says branch: main.
3.	Type a branch name, readme-edits, into the new branch text box.
4.	Select the blue Create branch box or hit “Enter” on your keyboard.
![](https://guides.github.com/activities/hello-world/readme-edits.gif) 
Now you have two branches, main and readme-edits. They look exactly the same, but not for long! Next we’ll add our changes to the new branch.

Step 3. Make and commit changes

On GitHub, saved changes are called commits. Each commit has an associated commit message, which is a description explaining why a particular change was made. Commit messages capture the history of your changes, so other contributors can understand what you’ve done and why.
Make and commit changes
1.	Click the README.md file.
2.	Click the  pencil icon in the upper right corner of the file view to edit.
3.	In the editor, write a bit about yourself.
4.	Write a commit message that describes your changes.
5.	Click Commit changes button.
![](https://guides.github.com/activities/hello-world/commit.png)
These changes will be made to just the README file on your readme-edits branch, so now this branch contains content that’s different from main.

Step 4. Open a Pull Request

Pull Requests are the heart of collaboration on GitHub. When you open a pull request, you’re proposing your changes and requesting that someone review and pull in your contribution and merge them into their branch. Pull requests show diffs, or differences, of the content from both branches. The changes, additions, and subtractions are shown in green and red.
As soon as you make a commit, you can open a pull request and start a discussion, even before the code is finished.
You can even open pull requests in your own repository and merge them yourself. It’s a great way to learn the GitHub flow before working on larger projects.

Steps:-
1.	Click the  Pull Request tab, then from the Pull Request page, click the green New pull request button.
![](https://guides.github.com/activities/hello-world/pr-tab.gif)
2. In the Example Comparisons box, select the branch you made, readme-edits, to compare with main (the original).	
![](https://guides.github.com/activities/hello-world/pick-branch.png)
3.Look over your changes in the diffs on the Compare page, make sure they’re what you want to submit.
![](https://guides.github.com/activities/hello-world/diff.png)
4.	When you’re satisfied that these are the changes you want to submit, click the big green Create Pull Request button.
![4.	Give your pull request a title and write a brief description of your changes.](https://guides.github.com/activities/hello-world/pr-form.png)
5.	Give your pull request a title and write a brief description of your changes.
6.	When you’re done with your message, click Create pull request!

Step 5. Merge your Pull Request

In this final step, it’s time to bring your changes together – merging your readme-edits branch into the main branch.
1.	Click the green Merge pull request button to merge the changes into main.
2.	Click Confirm merge.
3.	Go ahead and delete the branch, since its changes have been incorporated, with the Delete branch button in the purple box.
![](https://guides.github.com/activities/hello-world/merge-button.png)   

