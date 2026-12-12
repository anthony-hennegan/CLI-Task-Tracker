# Design

## Purpose

This document records the marjor design decision of the project. 

It explains how the system is structured, how the components relate, and the reasoning behind the setup.

# Overview

The task tracker is a command-line application that allows basic CRUD functions for a list of tasks and the ability to update their status. 

The application will have one class:

- `Task`

The task data will be stored in a json file. 

# Class Design

## Task

### Attributes

| Attribute | Data type | Purpose |
|-----------|-----------|---------|
| ID | AutoIncrement Serial | Primary Key |
| Title | String | Name of task |
| Status | ENUM[Not Started, In Progress, Complete] | Status of task  |

### Behaviors

| Method | Responsibility |
|--------|----------------|
| changeStatus() | Update the status field |
| updateTitle() | Update title text |

### Validation
- Id autoincrememnt
- Title cannot be blank
- Title 50 char limit
- Status defaults to "Not Started"
- Status must be from set list

# User Interface
The interface will be simple and lean, and will contain the features listed.
1. Opening welcome message
2. Formatted menu title with option below
    - View Tasks
    - Add Task
    - Edit Task
    - Delete Task
    - Exit App


# Required Functions

## Create New Task
## Display Tasks
## Update Existing Task
## Delete Task
## Save Task

# Revision History

| Version | Date | Description |
|---------|------|-------------|
| 0.1 | 2026-12-12 | Initial design draft |