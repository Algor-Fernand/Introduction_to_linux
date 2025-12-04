README — Assignment 1: Introduction to Linux Basic Commands

This assignment is part of COSC 8312 – Introduction to Linux.
Its purpose is to help students gain hands-on experience with Linux navigation, file operations, and directory structures using both relative and absolute paths.

1. Repository Setup

I started the assignment by cloning the course repository:

git clone https://github.com/eliekayitare/Introduction_to_linux.git


Then I created a new branch following the required format:

studentid_firstname_lastname_assignment1


All changes were pushed only to this branch, as required.

2. Directory Structure Used

The assignment provided a file-system diagram. After replacing the example user (mcbishop) with my own login directory, the relevant structure was:

/
└── home
     └── <my_username>
           └── Practice
                 ├── Else
                 ├── Command
                 │     └── info
                 ├── P1
                 ├── Hi
                 │    └── P2
                 ├── Hello
                 └── P3
                       └── Here
                            └── hereWeAre


This structure was used to answer all path-related questions.

3. Tasks Completed
3.1. Navigation Commands

I practiced navigating from the P3 directory back to my home directory using both:

Relative path navigation

Absolute path navigation

This reinforced my understanding of how Linux resolves directory paths based on current location.

3.2. Listing Directory Contents

I used the command:

ls -l


to display a long listing of the Here directory using:

Relative paths

Absolute paths

This demonstrated how Linux displays permissions, owners, sizes, and timestamps.

3.3. Copying a Single File (P3)

Even though P3 appears as a directory in the diagram, the assignment required treating it as a file for this specific question.

I wrote commands to copy P3 into the Command directory from different locations, using both:

Relative paths

Absolute paths

This section clarified how file copying works depending on the starting directory.

3.4. Copying All Files Inside P3

Here, P3 was correctly treated as a directory.
I wrote commands to copy its contents into the Command directory using:

Three different relative paths

One absolute path

I also practiced using * to copy multiple files.

3.5. Understanding Terminal Colors

I identified what different color codes represent in Linux:

Blue — directories

Yellow — executable files

White — regular files

Based on this, I explained what the colors in the diagram meant and what color hereWeAre should be.

4. Why These Tasks Were Important

These tasks helped me understand:

How to move confidently through a directory structure

The difference between absolute and relative paths

How copying behaves with files vs. directories

How the Linux CLI visually distinguishes file types

How to organize and document my work using Git

These skills form the foundational knowledge needed for working effectively in any Linux environment.

5. What I Learned

From this assignment, I learned:

How to navigate complex directory structures without making mistakes

When to use absolute vs. relative paths

How to copy single files and multiple files

How terminal colors help identify file types

How to create clean, structured documentation using Markdown

How to manage work properly using Git branching

Overall, the assignment strengthened my Linux command-line confidence and improved my workflow discipline.

6. Files Included in This Submission

Screenshots File: Contains the commands I used and their outputs

README.md: This documentation file
