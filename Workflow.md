1. Before working 'git checkout master' to switch to master branch. 'git pull' to get latest changes
2. create new branch 'git checkout -b [branch name] master'
3. switch to new branch 'git checkout [branch name]
4. work on code
5. when finished, 'git pull' to update branch - usually just as a precaution if you are the only one working on the same code
6. push changes to remote version of the branch. 
Use IDE or on terminal 
For terminal: 
* 'git add .' stages your changes. 
* 'git commit -m' to add a commit message. 
* 'git push origin [branch name]'
7. create pull request. use ide, terminal, or github. for github, navigate to project repo and specifically the feature branch.
Click 'Contribute' and open a pull request

![image](https://github.com/user-attachments/assets/a4060a54-908e-48d9-a8fc-9ed28608c448)

8. make sure the pull request is to merge changes into the main branch 

![image](https://github.com/user-attachments/assets/f9dad3c0-cf17-49ce-afc5-e5392971d9e4)

9. After the pull request, someone can review the pull request, approve it, and merge the code