# AI-Powered Youth Employment & Career Roadmap Platform

## Project Overview
This is a fullstack web application that helps students, fresh graduates, and job seekers manage their skills, discover suitable jobs, and access learning resources.  
The platform supports SDG 8: promoting productive employment and decent work for all.

## Tech Stack
- Backend: PHP 8.x / MySQL 8.x
- Frontend: HTML, CSS, JavaScript, Bootstrap
- Database: MySQL
- Version Control: Git, GitHub

## Features (Part 1)
1. **Authentication & User Management**
   - Registration & login with email/password
   - Store user profile details (full name, email, education, experience, preferred career track)
2. **User Profile & Skill Input**
   - Add/edit skills
   - Paste CV text or notes
   - Indicate career interests / target roles
3. **Jobs & Learning Resources**
   - Jobs: list, filter, view details
   - Learning resources: list, filter by skill
   - Seeded with 15–20 jobs and resources each
4. **Basic Matching Logic**
   - Rule-based recommendation for jobs & resources based on user skills and interests
5. **User Dashboard**
   - Quick view of profile and skills
   - Recommended jobs and resources
6. **Code Organization**
   - Backend: config/, controllers/, models/, routes/
   - Frontend: index.php, assets/css/, assets/js/
   - Seed data: seed/jobs.sql, seed/resources.sql

## Setup Instructions

### 1. Clone Repository
```bash
git clone https://github.com/username/ai-youth-platform.git
cd ai-youth-platform
