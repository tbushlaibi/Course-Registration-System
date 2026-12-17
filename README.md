# Course Registration System (Java)

A console-based academic registration system written in Java with object-oriented design. It keeps a roster of students sorted by ID and applies real registration rules: credit-hour limits based on GPA, a minimum course load, and no duplicate students or courses.

## Features

- Add, delete and search for students by ID (the roster stays sorted by ID)
- Register courses for a student and drop them
- Print a student's details and registered courses
- Look up a student's academic advisor
- Check whether the roster is empty and how many students it holds

## Registration rules

| Rule | Behavior |
|---|---|
| Unique students | A student ID can only be added once |
| No duplicate courses | A student can't register the same course number twice |
| Maximum load | 21 credit hours if GPA is above 3.00, otherwise 18 |
| Minimum load | A course can't be dropped if it would leave the student below 12 credit hours |

## Class design

| Class | Responsibility |
|---|---|
| `Course` | Course number, name, credit hours and section. Two courses are equal when their course numbers match (case-insensitive). |
| `Student` | ID, name, gender, email, GPA, advisor number and the list of registered courses |
| `Roster` | A `LinkedList<Student>` sorted by ID, with all the add, delete, search and registration logic |
| `Registration` | `main` entry point with a menu-driven console interface |

## Getting started

Requires Java 8 or later.

```bash
git clone https://github.com/tbushlaibi/Course-Registration-System.git
cd Course-Registration-System
javac *.java
java Registration
```

## Menu

```
Registration menu:
1- Add student.
2- Delete student.
3- Search for a student.
4- Add course to a student.
5- Delete course from a student.
6- Get student details.
7- Get advisor number.
8- Check if roster is empty.
9- Get roster size.
10- To exit.
```
