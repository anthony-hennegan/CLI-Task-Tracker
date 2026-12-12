# Refresher Project: Personal Task List

## Purpose

Build a small command-line app for managing personal tasks. It should save tasks to a JSON file so they’re still available when the app is reopened.

## User Story

As a user, I want to add, view, complete, and delete tasks from a menu so I can keep a simple list of what I need to do.

## Requirements

Each task must have:

- A unique ID
- A title
- A completion status

The app must let the user:

1. View all tasks, showing each task’s ID, title, and status.
2. Add a task.
3. Mark a task complete by entering its ID.
4. Delete a task by entering its ID.
5. Exit the app.

The app must also:

- Reject a blank task title.
- Handle an ID that doesn’t match a task without crashing.
- Handle an invalid menu choice and let the user try again.
- Show a clear message when there are no tasks.
- Load saved tasks when it starts.
- Save changes after adding, completing, or deleting a task.
- Start with an empty task list if the data file doesn’t exist yet.

## Scope

Use Python and JSON. Represent each task with a `Task` class, and keep the menu, task operations, and file persistence organized in separate modules. Choose the specific functions and how the modules work together.

## Out of Scope

Skip due dates, priorities, categories, editing task titles, a graphical interface, a database, and user accounts.

## Milestones

1. **Task model:** Create and inspect task objects.
2. **In-memory task actions:** Add, view, complete, and delete tasks.
3. **Menu:** Connect the actions to a working command-line menu.
4. **Persistence:** Load and save tasks using JSON; handle a missing data file.

## Definition of Done

The app runs from the command line, supports every required action, handles the listed invalid inputs without crashing, and retains changes after the program is closed and reopened.

## Estimated Schedule

About one to two weeks at roughly an hour a day.