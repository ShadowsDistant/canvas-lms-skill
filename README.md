# Canvas LMS Skill for Zo Computer

[![Skill Version](https://img.shields.io/badge/Skill%20Version-1.0.0-blue.svg)](https://github.com/ShadowsDistant/canvas-lms-skill)
[![Platform](https://img.shields.io/badge/Platform-Zo%20Computer-6366f1.svg)](https://zo.computer)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.12+-orange.svg)](https://python.org)
[![API](https://img.shields.io/badge/API-Canvas%20LMS-eb3b5a.svg)](https://canvas.instructure.com/doc/api/)

Full-featured Canvas LMS integration for Zo Computer. Fetch, create, and manage courses, assignments, grades, enrollments, announcements, modules, discussions, quizzes, pages, files, and calendar events — all from the command line.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Command Reference](#command-reference)
  - [Courses](#courses)
  - [Enrollments](#enrollments)
  - [Assignments](#assignments)
  - [Submissions & Grades](#submissions--grades)
  - [Announcements](#announcements)
  - [Modules](#modules)
  - [Discussions](#discussions)
  - [Files](#files)
  - [Quizzes](#quizzes)
  - [Pages](#pages)
  - [Calendar Events](#calendar-events)
  - [Users](#users)
- [Examples](#examples)
- [Finding Course IDs](#finding-course-ids)
- [Troubleshooting](#troubleshooting)
- [API Documentation](#api-documentation)

---

## Overview

This skill provides complete access to the [Canvas LMS REST API](https://canvas.instructure.com/doc/api/), allowing you to:

- 📚 Manage courses and enrollments
- 📝 Create and track assignments and submissions
- 📊 View and manage grades
- 📢 Post and read announcements
- 📁 Navigate course modules and files
- 💬 Participate in discussions
- 🧩 Manage quizzes and pages
- 📅 View calendar events

---

## Features

### Course Management
- ✅ List all courses
- ✅ Get specific course details
- ✅ View course activity stream
- ✅ Access course settings

### Enrollments
- ✅ List course enrollments
- ✅ Filter by enrollment type (Student, Teacher, TA)
- ✅ View enrollment state (active, invited)

### Assignments
- ✅ List all assignments
- ✅ Get assignment details
- ✅ Create new assignments
- ✅ Track due dates and points

### Submissions & Grades
- ✅ Get all submissions for a course
- ✅ View specific student submissions
- ✅ Access gradebook data
- ✅ View final grades

### Announcements
- ✅ List course announcements
- ✅ Create new announcements
- ✅ Post to all course members

### Modules
- ✅ List course modules
- ✅ Create new modules
- ✅ Add items to modules
- ✅ Reorder module contents

### Discussions
- ✅ List discussion topics
- ✅ Create discussions
- ✅ View discussion details

### Files
- ✅ List course files
- ✅ Get file information
- ✅ View file structure

### Quizzes
- ✅ List course quizzes
- ✅ Create quizzes
- ✅ View quiz details and submissions

### Pages (Wiki)
- ✅ List wiki pages
- ✅ Get specific page content
- ✅ Create and update pages

### Calendar
- ✅ List calendar events
- ✅ Filter by course context
- ✅ Date range filtering

---

## Prerequisites

1. **Canvas LMS Account** with API access
2. **API Key** from your Canvas instance (Account → Settings → + New Access Token)
3. **Zo Computer** with the skill configured

---

## Installation

1. Add your Canvas credentials to Zo:
   - Go to **Settings → Advanced → Secrets**
   - Add `CANVAS_API_KEY` with your API token
   - Add `CANVAS_URL` with your Canvas base URL (e.g., `https://school.instructure.com`)

2. The skill is located at:
   ```
   Skills/canvas-lms/scripts/canvas_cli.py
   ```

---

## Quick Start

```bash
# List all your courses
python canvas_cli.py courses

# Get course details
python canvas_cli.py courses --course-id 12345

# List assignments for a course
python canvas_cli.py assignments 12345

# View recent announcements
python canvas_cli.py announcements 12345

# Check calendar events
python canvas_cli.py calendar --context course_12345 --start-date 2026-03-01
```

---

## Command Reference

### Courses

```bash
# List all courses
python canvas_cli.py courses

# Get specific course details
python canvas_cli.py courses --course-id 12345

# Include total scores in response
python canvas_cli.py courses --course-id 12345 --include total_scores
```

### Enrollments

```bash
# List all enrollments for a course
python canvas_cli.py enrollments 12345

# Filter by enrollment type
python canvas_cli.py enrollments 12345 --type Student
python canvas_cli.py enrollments 12345 --type Teacher
python canvas_cli.py enrollments 12345 --type TA

# Filter by state
python canvas_cli.py enrollments 12345 --state active
python canvas_cli.py enrollments 12345 --state invited
```

### Assignments

```bash
# List all assignments
python canvas_cli.py assignments 12345

# Get specific assignment details
python canvas_cli.py assignments 12345 --assignment-id 678

# Create a new assignment
python canvas_cli.py assignments 12345 --create \
  --name "Chapter 5 Quiz" \
  --points 50 \
  --due-at "2026-03-30T23:59:00Z"

# Create with description
python canvas_cli.py assignments 12345 --create \
  --name "Essay Assignment" \
  --description "Write a 500-word essay on..." \
  --points 100
```

### Submissions & Grades

```bash
# Get all submissions for a course
python canvas_cli.py submissions 12345

# Get submissions for a specific student
python canvas_cli.py submissions 12345 --student-id 45678

# Get specific assignment submission
python canvas_cli.py submissions 12345 \
  --student-id 45678 \
  --assignment-id 678

# Get a user's grades in a course
python canvas_cli.py grades 12345 45678

# Get full gradebook
python canvas_cli.py gradebook 12345
```

### Announcements

```bash
# List all announcements
python canvas_cli.py announcements 12345

# Create a new announcement
python canvas_cli.py announcements 12345 --create \
  --title "Midterm Schedule Posted" \
  --message "The midterm exam will be on March 30th..."

# Get specific announcement
python canvas_cli.py announcements 12345 --announcement-id 789
```

### Modules

```bash
# List all modules
python canvas_cli.py modules 12345

# Create a new module
python canvas_cli.py modules 12345 --create \
  --name "Unit 3: Climate Systems" \
  --position 3

# Get specific module
python canvas_cli.py modules 12345 --module-id 5

# Add item to module
python canvas_cli.py modules 12345 \
  --module-id 5 \
  --add-item \
  --title "Lecture Notes" \
  --item-type SubHeader
```

### Discussions

```bash
# List all discussion topics
python canvas_cli.py discussions 12345

# Create a new discussion
python canvas_cli.py discussions 12345 --create \
  --title "Week 5 Discussion" \
  --message "Please discuss the assigned reading..."

# Get specific discussion
python canvas_cli.py discussions 12345 --topic-id 234
```

### Files

```bash
# List all course files
python canvas_cli.py files 12345

# Get specific file info
python canvas_cli.py files 12345 --file-id 567
```

### Quizzes

```bash
# List all quizzes
python canvas_cli.py quizzes 12345

# Create a new quiz
python canvas_cli.py quizzes 12345 --create \
  --title "Chapter 5 Quiz" \
  --description "10 multiple choice questions"

# Get specific quiz
python canvas_cli.py quizzes 12345 --quiz-id 890
```

### Pages

```bash
# List all wiki pages
python canvas_cli.py pages 12345

# Get specific page
python canvas_cli.py pages 12345 --url "lecture-notes-week-3"

# Create a new page
python canvas_cli.py pages 12345 --create \
  --title "Lecture Notes" \
  --body "<h1>Week 3 Notes</h1><p>Content here...</p>"
```

### Calendar Events

```bash
# List calendar events for a course
python canvas_cli.py calendar \
  --context course_12345 \
  --start-date 2026-03-01 \
  --end-date 2026-03-31

# Multiple contexts
python canvas_cli.py calendar \
  --context course_12345 \
  --context course_67890 \
  --start-date 2026-03-01
```

### Users

```bash
# Get user info
python canvas_cli.py users 45678

# Include avatar
python canvas_cli.py users 45678 --include avatar

# List user enrollments
python canvas_cli.py users 45678
```

---

## Examples

### Check All Your Current Courses

```bash
python canvas_cli.py courses
```

### Find Upcoming Assignments

```bash
python canvas_cli.py assignments 12345 | jq '.[] | {name: .name, due_at: .due_at}'
```

### Check Your Grades

```bash
# Get your user ID first
python canvas_cli.py courses --course-id 12345 --include total_scores

# Then get grades
python canvas_cli.py grades 12345 45678
```

### Track Assignment Submissions

```bash
# Get all submissions
python canvas_cli.py submissions 12345

# Filter by specific student
python canvas_cli.py submissions 12345 --student-id 45678
```

### Monitor Course Announcements

```bash
# Get latest announcements
python canvas_cli.py announcements 12345
```

### View Course Files

```bash
# List all files
python canvas_cli.py files 12345 | jq '.[] | {display_name: .display_name, url: .url}'
```

### Check Calendar for Due Dates

```bash
# This week
python canvas_cli.py calendar \
  --context course_12345 \
  --start-date 2026-03-25 \
  --end-date 2026-04-01
```

---

## Finding Course IDs

The easiest way to find course IDs:

1. **Via the CLI**: List all courses and look for the `id` field:
   ```bash
   python canvas_cli.py courses
   ```

2. **From Canvas URL**: When viewing a course in Canvas, the URL contains the course ID:
   `https://school.instructure.com/courses/12345` → Course ID is `12345`

---

## Troubleshooting

### API Key Issues

**Error:** `CANVAS_API_KEY not found`
- Add your API key in **Settings → Advanced → Secrets**
- Ensure it's named exactly `CANVAS_API_KEY`
- Generate a new token at Account → Settings → + New Access Token in Canvas

**Error:** `CANVAS_URL not found`
- Add your Canvas base URL in **Settings → Advanced → Secrets**
- Example: `https://school.instructure.com` (no trailing slash)

### Authentication Errors

**Error:** `401 Unauthorized`
- Your API key is invalid or expired
- Generate a new token in Canvas

**Error:** `403 Forbidden`
- Your token lacks permission for that action
- Students cannot create assignments; only teachers/admins can
- Check your role in the course

**Error:** `404 Not Found`
- The resource ID doesn't exist
- You don't have access to that course/resource
- Verify the course ID is correct

### Date Format Issues

- All timestamps use ISO 8601 format: `2026-03-30T23:59:00Z`
- Include the `Z` for UTC timezone, or specify local time with offset
- Example: `2026-03-30T23:59:00-04:00` for Eastern Daylight Time

### Pagination

- All list endpoints automatically paginate (fetches all pages)
- Rate limits are respected automatically

---

## API Documentation

For full API reference, see:
- [Canvas LMS REST API Docs](https://canvas.instructure.com/doc/api/)
- [Canvas LMS API Source](https://github.com/instructure/canvas-lms)

---

## License

MIT License — See [LICENSE](LICENSE) for details.

---

**Made for [Zo Computer](https://zo.computer)**
