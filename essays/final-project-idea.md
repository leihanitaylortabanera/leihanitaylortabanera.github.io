---
layout: essay
type: essay
title: "Final Project Idea"
# All dates must be YYYY-MM-DD format!
date: 2026-11-03
published: true
labels:
  - Software Engineering
  - Nextjs
---
# Project: Manoa Notes Exchange
Proposers: 
- Leihani-Taylor Tabanera (lei2022@hawaii.edu)
- Jaymond Guan (jaymond@hawaii.edu)

## Overview

*The Problem*: Commercial study platforms lock peer-contributed material behind expensive paywalls and offer generic resources that do not match UH Manoa course syllabi. As a result. UHM students waste valuable time hunting through scattered Discord channels, Google Drive links, and Lamaku course pages to find relevant study guides.

*The Solution*: An open-access, UHM-focused web application where students can centralize, search, and share course and instructor specific study materials for free. By saving their enrolled classes, students receive a personalized home feed featuring newly uploaded notes, exam reviews, and top-rated resources tailored directly to their current semester schedule.

## Approach

To use Manoa Notes Exchange, students create an account and configure a personalized academic profile. During setup, users select their major and add their current and past UHM courses to their profile. Upon logging in, the home page dynamically transforms to display a personalized activity feed highlighting new uploads, high-rated study sheets, and upcoming exam review guides exclusively for the student’s saved courses.

Courses are structured in a clear hierarchy (e.g. ICS -> ICS314 -> Instructor Name). Unauthenticated visitors can freely browse course listings and view public notes, ensuring zero barrier to basic information access. However, logging in unlocks interact ive capabilities such as saving courses to a quick-access sidebar, uploading PDF/Markdown study guides, tagging material by topic or exam (e.g. “Midterm 1 Review”), and participating in community quality control.

To ensure safety and academic integrity, site admins monitor content moderation logs, manage department categories, and review flagged uploads through a dedicated admin portal.

## Mockup Page Ideas

- **Landing Page**: Introduces Manoa Notes Exchange to users with a course search bar, featured departments, and options to log in or register.
- **User Home Page**: Displays logged-in user's personalized feed of newly uploaded study notes, saved courses, and bookmarked materials.
- **Admin Home Page**: Serves as a moderation portal where admins review flagged uploads, manage user permissions, and update course catalogs.
- **User Profile Page**: Showcases a user's academic bio, major, list of contributed study guides, and accumulated community reputation points.
- **Search Course Page**: Provides a searchable and filterable directory of all UHM departments, course codes, and available course listings.
- **Browse Course Material Page**: Displays all uploaded notes, cheat sheets, and exam reviews for a specific course, organized by instructor, term, and ratings.
- **Upload Course Material Page**: Provides an interactive submission form for authenticated users to upload study documents and tag them with course metadata.

## Use Case Ideas

- New user goes to landing page and browses available courses.
- New user goes to landing page, logs in, gets home page, sets up profile, and saves relevant courses.
- Admin goes to landing page, logs in, gets home page and edits site.
- User goes to landing page, logs in, goes to saved course, and browses available study materials and course notes.
- User goes to landing page, logs in, goes to saved course, and uploads useful materials, notes, or useful suggestions.

## Beyond the Basics

After implementing the basic functionality, here are ideas for more advanced features:
- Report system so users can flag any inappropriate material.
- Rating system for different courses or teachers.
- Tracking system for available courses or instructors for a given semester.
