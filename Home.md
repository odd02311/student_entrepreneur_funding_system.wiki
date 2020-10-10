# Introduction
Welcome to the Student Entrepreneur Funding System Wiki!

This is a website for students to show their characters, ideas and productions, 
which is also a platform for companies or investors to discover the productions in which they are interested.

#### All of the masterials (total 14 pictures) used on this project are searched from the Internet, and this is a project for educational purposes(nonprofit).

**Current status**: completed 3 scrum sprints (2 weeks for each)

* Backend: PHP
* Database: mysql
* Frontend: html css bootstrap jQuery

## User stories:
* Login/register
* Simple searching
* Students generate their own main page for displaying their characters or productions
* management system
  * for users:
     * modify account information
     * upload file(pictures/video) and support online playing
     * manage posts
  * for administrator
     * generate reports
     * manage the content of the website(accounts, posts)

* userscomment on others' posts(like, dislike, comment)

# Testing
Sample keyword for searching:
wallpaper
INVENTIONS
kelvin

Posting production sample data:
* Author:WLOP
* Category: Video
* Title: Live wallpaper
* Description: This is a scene I painted about 5 years ago, I use it for my own desktop wallpaper for a long time
* Pic url: https://img.youtube.com/vi/9AQLc3gYzaE/maxresdefault.jpg
* Video url: https://www.youtube.com/embed/9AQLc3gYzaE

### Automated testing commands:
phpunit login_test.php
phpunit register_test.php

casperjs test login_test.js
casperjs test register_test.js 