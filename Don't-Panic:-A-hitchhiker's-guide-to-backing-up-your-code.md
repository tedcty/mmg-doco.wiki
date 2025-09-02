> **In case of fire or your house being bulldozed for a highway, something something something ...**

# Introduction

Where and how to back up your code, your model, your life are difficult questions to answer. Especially your life part, how on earth would you even start. Luckily, there is a simple-ish solution to backing up code and it is not 42 but something called version-control. Version-control is system that record changes to a text-based file, store these change in some place safe-ish and allows you to go back to any point in time.


There are different types of version control but the most popular (at the time of writing this long guide) is de-centralised/distributed version-control. The simplest way of describing a decentralised version control is like a bank. In the bank you have a bunch of money save up in the central bank. This central bank is somewhere in the world, it does't really matter where but it is somewhere or no maybe nowhere. The bank have branches (oops maybe I shouldn't branch, you will see later) in your neighbourhood, every time you have money you want to put in your bank account or withdraw some money you go to your local branch (I know, I know who goes to their local branch these days but for the ) to make your transaction. The branch then forwards the transaction to the central bank. In the context of version control, your local branch is your computer and the central bank is some server that is somewhere that is preferably not in near your computer. Unlike the bank, you will have to push any changes that is store locally to the central server yourself and every branch of the bank of a copy of the entire contents not just access to it. 


This means that you will have many copy of your code along with a record of all the changes you have made. So when someone bulldoze your house/planet to put in a intergalactic hyper space highway, you can do more than sing "so long and thank you for the fish" as you will have backed up your whole world. And recovering your work then is as easy as pie (don't know if pie is the right word as pie can be difficult to make and messy to eat but you know what I mean).

# Useful terminology 

$E=mc^2$

Like this exciting Einstein's equation  [[1]](https://wiki.auckland.ac.nz/display/ABI/Don%27t+Panic%3A+A+hitchhiker%27s+guide+to+backing+up+your+code#bib-ref-1) , without knowing what symbols and terminology mean the following sections could mind as well as written in Demotic. And since it is unlikely you have a babel fish in your ear (Don't think it will work anyways, unless someone is reading this aloud), the following table will list the common terms when dealing with version control systems.

|**Terms**|**Description**|
|---|---|
|Branch|A branch is simply list of commits contained in the repository. The default name of a main branch is called a master branch. At any point in the list of commits you can create a new list of commit that start at the choose point. This is called branching. Commits to this new branch will not effect the main branch or other branches in your repository unless you decide to merge it.|
|Clone/Cloning|To make a copy of the repository to your local machine.|
|Commit|Record changes to the repository.|
|Merging Branches|Merging Branches is an action that tries to apply the changes in one branch to another other.|
|Pull|Send recorded changes from your local repository to the main/central/master repository.|
|Repository|A repository is just like the name implies, it is a place that contains all files your are tracking and records of all the changes you made to the file and/or file structure.|
|Stage|Mark/select files you want to record the changes for the commit.|

# Software you will need
In this guide, there is really only two software you will need to set up a version-control system:

1. [Git](https://git-scm.com/): a distributed version control.
2. Git Client:
    1. [Sourcetree](https://www.sourcetreeapp.com/) for windows users
    2. [Sourcegit](https://sourcegit-scm.github.io/) for linux users

# Knowing where one's towel is

A towel (I mean ... a version control system) is about the most massively useful thing an interstellar hitchhiker (I mean ... a developer/coder/programmer) can have. Choosing one's towel/version-control system determines where your towel is and what it can do. For distributed version-control systems, there are two main systems on offer: git and mercurial.  For our money, we recommend git well git is open source so you don't have to spend any money. Git was created by Linus Torvalds in 2005 for development of the Linux kernel to keep track of all the changes they are making, now it is one of the most commonly used version control system (well at least for our group).

To setup a git system can be simple or very complex depending on your needs but in this guide we aim to make life as easy as we possibly can. So here goes....

## Hosting

In order to use git, like many client-server system you will need a host. The host is where you want to put/store a master/central/backup copy your repository and the management tool that goes with it. There are two different hosts you can use depending on the nature of your project. If your project is or can be opensource then [github ](https://github.com/)will be a good choice. Github not only provides hosting services to git repository but also many other tools to manage, build, deploy and document your project. If your project or parts of your project needs to be protected because of IP then [Bitbucket ](https://bitbucket.org/product/)will be a better choice because it is free even for private/close source projects. In the following sections we will use Bitbucket as our host for our repository.

## Client
The client is this case is a means of connecting to your main repository and keeping your local and main repository updated. Once Git is installed in your computer, this can be done through the command prompt. But for new users we recommend using an app like Sourcetree.

Using these apps, you can commit, stage, branch, push, pull and do other things to your repository with a push of a button as well as a nice graphical interface to visualise the history of commits and any branches you made.

![Sourcetree](https://github.com/tedcty/mmg-doco/blob/main/Resources/Images/Screenshot%202025-09-02%20132724.png)

## Your First Repo
We recommand using [github](https://github.com) for backing up your code.
A quick guide can be found here: [quickstart](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories)

# Getting your repository to your computer

To get the repository to your computer, you will have to clone it.

When you first setup Sourcetree it will ask you to login to your Bitbucket account and clone a repository from that account. Detail information can be found [here](https://confluence.atlassian.com/get-started-with-sourcetree/install-and-set-up-sourcetree-847359043.html) for bitbucket and [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) for github.

# References
1. Albert Einstein (1905). Zur Elektrodynamik bewegter Körper. (German) [On the electrodynamics of moving bodies]. Annalen der Physik, 322(10), pp. 891–921. 