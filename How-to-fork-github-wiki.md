https://stackoverflow.com/questions/7197937/on-github-can-i-fork-just-a-wiki

In June 2019, here's how I did that:

Fork a repo. The wiki is not forked automatically. So your fork will have empty wiki.
Create a wiki in the forked repo. Just create an empty Home page or whatever.
Clone the git repo of original wiki: git clone https://github.com/org-a/project-x.wiki.git
Assuming your forked repo now sits in https://github.com/org-b/project-x, add the new remote to the wiki repo: git remote add fork https://github.com/org-b/project-x.wiki.git
Do the force push to overwrite your wiki with the original git push -f fork master
Great. Now you have forked a repo and its wiki.

Bellow is how I did it:

1. Fork the github repo in github site: https://github.com/org-a/project-x.git
2. Clone the github repo of original wiki: git clone https://github.com/org-a/project-x.wiki.git
3. cd project-x.wiki
4. git remote add fork https://github.com/org-b/project-x.wiki.git
5. git push -f fork master
6. enter your username and access token then wait it done