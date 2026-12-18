---
layout: page
title: Project Proposal
permalink: /classes/257-w27/project-proposal
---

## Overview
The purpose of this project as a whole is to introduce you to the design, testing, and implementation of database-driven web applications. The purpose for this particular piece of the project is to give you practice in developing a project plan and establishing grounds rules for your team.

## Collaboration
Work with your project group on this deliverable.

## Due Date
* Your team contract and proposal are due Wednesday Jan 13th at 10pm on your group git repository.

## What to submit
This deliverable has two components
- [ ] a [team contract](#team-contract-requirements) 
- [ ] a [project proposal](#project-proposal)
- [ ] a copy of your datasets in the "Data" folder (obviously I already know what you datasets are, but we'll need them there in the future).


### Team Contract Requirements
The team contract helps build group cohesion and accountability; removes much of the cognitive load in keeping track of tasks, responsibilities, and deadlines; and gives teams the opportunity and space to reflect on their individual and team goals and expectations.

Your team contract should be submitted as a Markdown document (refer to [this cheatsheet](https://www.markdownguide.org/cheat-sheet/) for formatting help). The team contract will form part of the peer/team evaluation component of the term-long project.

In your team contract, you should fill in the following. You need to clearly answer each and every one of these questions.

1. **Roles**: You must specify who is going to take on each of the following roles in the first and second sprints (one week each). You must change roles between the first and the second sprints and then after that you can choose to continue to rotate or maintain. Here are the roles (each must be filled, so one or two people will need to do an extra role):
    * Organizer: organizes the meetings outside of class and makes sure that the team deliverables are submitted
    * Gluer: checks on everyone's progress regularly and coordinates shared functionality
    * Researcher: does necessary deep dives into technical issues and bugs
    * Ambassador: attends drop-in hours for the team as needed (must be able to make one or more drop-in times)
    * Note-taker: takes notes at the team meetings and saves them into a shared team folder (that is also shared with Anya)

2. **Meetings**: Proactive meetings are essential to the success of a large project. To facilitate that:
    * Your team must have at least one 1-hour weekly in-person meeting time each week that everyone agrees they can attend. When is it?
    * Consult my drop-in hour times (on the syllabus and Moodle) and list out which team member can make which times on a regular basis.

3. **Communication**: Answer each of the following clearly.
    * How will you communicate with each other? (to share work, to ask questions, notify the group if someone is running late or if someone will miss a meeting, etc)
    * How frequently should team members communicate / check in?
    * What are the expectations for dealing with a teammate who hasn't been communicating? 
    * What technologies will you use to support team meetings and work? (Google Drive, Hangouts, Zoom, Facetime, etc)
    * How will you make decisions? (Unanimous, consensus, majority rule, by assigned roles, rock-paper-scissors, etc.)
    * What expectations do you have for satisfactory participation? (How much time will each group member spend per week on project activities?)

4. **Conflict resolution**: Answer the following.
    * What process will you follow if someone does not live up to their responsibilities and/or meet the standards for work set by the team?
    * How will you address conflict or deal with disagreements within the team?

### Project proposal
In your project proposal, you should fill in the following.

1. Each person on your team will be responsible for one "full-stack" feature, meaning from the data to the HTML. A feature is some way that the user interacts with the data, such as "look up all the information about a book by its title" or "find books published in the specified range of dates".
    * List out each team member and what their feature will be.
    * For each feature, include at least one user story and the acceptance criteria

2. A pencil-paper sketch "mock up" of what you are hoping your final webpage could look like. Dream big! Get excited!

## How to Submit
* Turn in your proposal, team contract, and data on GitHub, by adding/committing/pushing these items to your team's repository on the `main` branch. 
* Your team contract should be titled `Contract.md`, your project proposal should be titled `Proposal.md` and your data must be in the `Data` folder.
* Tag the commit with the tag "proposal" with the following command:

```bash
git tag -a proposal -m "project proposal"
git push origin proposal
```

**Tags tell us which commit (i.e. version of your code) to evaluate.** If you don’t tag your commit, we’ll checkout the commit closest to the deadline, which may not be the version of your code that you want us to evaluate.
If you forgot to tag your commit, you can retroactively tag them with [these instructions](https://docs.google.com/document/d/1gt8cAmhFV9YxFE5ml2ReiGyVvwoum1MH9L0wzttqdkA/edit?usp=sharing).

## Evaluation

The "Core" and "Advanced" requirements are below. I will put your grade (and only your grade) on Moodle. Because the evaluation criteria exceeds the Moodle character limit, I'll put feedback on your deliverable as a [Pull Request](https://anyaevostinar.github.io/classes/257-f23/pr-guide) on your repo.

### Core
- [ ] Team contract answers all four high-level sections (Team Contract Requirements sections 1-4: Roles, Meetings, Communication, Conflict resolution)
- [ ] Proposal includes clear answers for sections 1 (features, user stories, acceptance criteria)

### Advanced
- [ ] All core requirements are met
- [ ] Team contract addresses all the listed expectations (all subquestions for each section)
- [ ] The commit to evaluate on the team repo is tagged with `proposal` (See instructions in [How to Submit](#how-to-submit))
- [ ] The user stories and acceptance criteria are detailed enough that they could be turned into tests immediately
- [ ] Proposal includes a mock up sketch embedded in the proposal
- [ ] Both the team contract and proposal are clear and concise, easy to understand, with few to no spelling or grammatical errors
- [ ] Datasets are included in the Data folder


## Inspiration

Here are screenshots of final products of the previous CS 257 courses for future students' inspiration:

<div class="row">
  <div class="column">
    <a href="/assets/images/F23-257-Exoplanets.png">
    <div class="card">
    <img src="/assets/images/F23-257-Exoplanets.png" alt="Screenshot of Exoplanets website" style="width:100%">
        <div class="container">
            <h4><b>Exoplanets!</b></h4>
             <br>
        </div>
    </div></a>
    <a href="/assets/images/F23-257-Cancer.png">
    <div class="card">
    <img src="/assets/images/F23-257-Cancer.png" alt="Screenshot of WATCH website" style="width:100%">
        <div class="container">
            <h4><b>Web Analysis Tool of Cancer History</b></h4>
             <br>
        </div>
    </div></a>
    <a href="/assets/images/F23-257-BirthControl.png">
    <div class="card">
    <img src="/assets/images/F23-257-BirthControl.png" alt="Screenshot of Birth Control website" style="width:100%">
        <div class="container">
            <h4><b>Reproductive Health</b></h4>
             <br>
        </div>
    </div></a>
  </div>
  <div class="column">
    <a href="/assets/images/F23-257-PySpill.png">
    <div class="card">
    <img src="/assets/images/F23-257-PySpill.png" alt="Screenshot of PySpill website" style="width:100%">
        <div class="container">
            <h4><b>PySpill</b></h4>
             <br>
        </div>
    </div></a>
    <a href="/assets/images/F23-257-PySpillMap.png">
    <div class="card">
    <img src="/assets/images/F23-257-PySpillMap.png" alt="Screenshot of PySpill Map " style="width:100%">
        <div class="container">
            <h4><b>PySpil Map page</b></h4>
             <br>
        </div>
    </div></a>
    <a href="/assets/images/S25-257-UFOs.png">
    <div class="card">
    <img src="/assets/images/S25-257-UFOs.png" alt="Screenshot of UFOs website" style="width:100%">
        <div class="container">
            <h4><b>UFO Sightings</b></h4>
             <br>
        </div>
    </div></a>
  </div>
  <div class="column">
  <a href="/assets/images/S25-257-BannedBooks.png">
  <div class="card">
    <img src="/assets/images/S25-257-BannedBooks.png" alt="Screenshot of Banned Books website " style="width:100%">
        <div class="container">
            <h4><b>The Forbidden Library</b></h4>
             <br>
        </div>
    </div></a>
    <a href="/assets/images/S25-257-Recipes.png">
    <div class="card">
    <img src="/assets/images/S25-257-Recipes.png" alt="Screenshot of Recipes website " style="width:100%">
        <div class="container">
            <h4><b>Flavor Finder</b></h4>
            <br>
        </div>
    </div></a>
    <a href="/assets/images/S25-257-Covid.png">
    <div class="card">
    <img src="/assets/images/S25-257-Covid.png" alt="Screenshot of Covid website " style="width:100%">
        <div class="container">
            <h4><b>COVID-19 Data</b></h4>
             <br>
        </div>
    </div></a>
    </div>
</div>