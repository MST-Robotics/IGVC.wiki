# MS&T Robotics Git Workflow

In order to create a consistent and effective team please follow this guide when working with this repository.

## 1. Fork the Repository

Please begin by forking the repository you wish to work on.  This can be done on GitHub by clicking the fork button located in the top right of the repository page.  Forking creates a copy of the repository that will be linked to your GitHub account which will allow you to make changes and experiment without effecting the main repository.  Any changes you make in your forked repository will not be visible in the main repository until you submit a pull request.

To work on your personal fork you should clone it to your workstation.  For the IGVC repository this can be done using a git terminal and the command:
`git clone https://github.com/YOUR-USERNAME/IGVC.git`

In order to sync your local fork with the master repository you should add a remote called _upstream_.  In terminal navigate to the local copy of your repository and enter the command (example for IGVC repository):
`git remote add upstream https://github.com/MST-Robotics/IGVC.git`
You should now be able to sync your fork using the guide found [here][Syncing].

## 2. Creating an Issue

Before beginning any work that you would like to integrate in the main repository you should create an Issue on the main repository.  This can be done on GitHub by navigating to the repository page and clicking issues which appears on the right side of the page.  An issue is a way for us to keep track of what still needs to be done in each repository and will make pull requests and tracking easier as we move forward.

Please use the following format to create an issue:
    Title: Short Description of Work to be Done

    Inputs:
    Outputs:

    Package:
    Node:

    Detailed description of work to be done.

[Syncing]: https://help.github.com/articles/syncing-a-fork/