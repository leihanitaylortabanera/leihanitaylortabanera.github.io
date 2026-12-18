---
layout: project
type: project
image: img/manoa-notes-icon.png
title: "Manoa Notes Exchange"
date: 2026
published: true
labels:
  - Software Engineering
  - Next.js
  - TypeScript
  - Primsa
  - React Bootstrap
  - Playwright
summary: "Manoa Notes Exchange is a full-stack platform developed by a group of 5 UH Manoa students where users can find, share, and rate Manoa course material."
---

<div class="text-center p-4">
  <img width="600px" src="../img/manoa-notes-landing-image.png" class="img-thumbnail" >
</div>

## Project Overview

This project began development on November 9th, 2026, and concluded on December 12th, 2026. The team who worked on Manoa Notes Exchange consisted of five members, including myself and four other Computer Science students. 

The Manoa Notes Exchange app aims to support University of Hawaii at Manoa students to find and upload course material (e.g., personalized study notes, cheat sheets) that may be useful to other students. Guest users are allowed to search up material for any course in any department at UH Manoa, given that the specific course they are looking for has been added to the app. When logged in, users are able to upload their own material, rate any existing material and courses, and bookmark any material they want to save for later. Additionally, they can also report any upload that may have inappropriate/unrelated content to the course, to which an admin will review and delete the material if found to be irrelevant.

## My Contributions

My main contributions for this project included working on designing and implementing the functionality of the site's landing page and the user's profile page. Here is a list of the features I implemented into both pages:

<u>Landing Page:</u>
- Page provides a brief overview of what the user can do when they sign up or log in.
- Provides "Sign Up" and "Sign In" buttons, which redirects the user to the Sign Up/Sign In form page. When the user logs in, it changes into a single button that redirects the user to their home page.
- A search bar is included on the front page where any user (guest or logged in) can search up a course by either just department or by a specific course, which takes them to the correct course / department page. If the course they typed in doesn't exist in the app, an error message "Course does not exist or has not been added to the site yet" pops up.

<u>User Profile Page:</u>
- Displays user's name, email, major, profile picture, and a tag for if they're a student, admin, or instructor account. 
- Users can edit their profile (e.g., name, major, profile picture) by clicking the "Edit Profile" button, which redirects them to a form to edit different fields. Once they submit their edits, the changes will display on their profile page the next time they view it (will appear if they refresh).
- Users can see a table that shows their course material uploads. Each row provides information such as the title, the course and semester is was submitted under, the current rating, and an option to edit.
- Users can also see a table that shows what they rated. Each row shows the title, a tag for if it was a course or material rating, and the amount of stars the user gave.

<div class="text-center p-4">
  <img width="600px" src="../img/profile-page.png" class="img-thumbnail" >
</div>

## What I Learned

This was my first working on big project like this with larger group of people. I've usually only worked with 2-3 people groups, but I've learned that have five members is a good number. It's not as overwhelming to keep track and ensure everybody does their tasks, but there's enough people to help pick up the progress incase someone is absent or someone gets sick. 

On the technical side, the biggest challenges I had was working with Prisma while I was developing the User Profile Page. There were many different files that needed to be modified whenever we added in new tables, which made it hard to keep track and ensure the files were all working together properly. 

Overall, this project gave great lessons for collaborating with a team, learning technical skills (e.g., Prisma, Typescript, CSS, React Bootstrap, Vercel), and applying concepts we learned in class to a real, function project.


## Links

- <strong> [Project Home Page & Documentation](https://manoa-notes-exchange.github.io/) </strong>
- <strong>[Source Code](https://github.com/manoa-notes-exchange)</strong>
- <strong>[Live Application](https://manoa-notes-exchange.vercel.app/)</strong>