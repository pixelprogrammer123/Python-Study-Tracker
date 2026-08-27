# Python-Study-Tracker
# Study Tracker 📚

A desktop-based **Study Tracker** built with Python. The application allows students to organize upcoming tests, track study progress, manage topics, and keep a backlog of topics that need to be revisited.

The application uses **Tkinter** for the graphical user interface and **SQLite** for storing study data locally.

## Features

* 📅 **Add study records**

  * Add a subject, topic, and test date.
* ✏️ **Edit records**

  * Modify the subject, topic, or test date of an existing record.
* 🗑️ **Delete records**

  * Remove individual study records.
* 📊 **View all data**

  * Display all saved study records in a table.
* 📆 **View upcoming tests**

  * See tests scheduled for today or future dates.
* 📖 **What to study**

  * View topics that have not yet been marked as completed.
* ✅ **Track study status**

  * Mark topics as completed.
* 🔄 **Topics to revisit**

  * Automatically move past test topics into a backlog for revision.
* 🔎 **Search functionality**

  * Search records by:

    * Subject
    * Topic
    * Test date
* 💾 **Local database**

  * Study data is stored locally using SQLite.
* 🖥️ **Graphical interface**

  * Uses Tkinter and Treeview to provide an interactive desktop interface.

## Technologies Used

* **Python**
* **Tkinter** — graphical user interface
* **SQLite** — local database storage
* **datetime** — date validation and handling
* **os** — file and database path management

## How It Works

The application stores study information in a local SQLite database called `Study_Tracker.db`.

Two database tables are used:

### `tracker`

Stores current and upcoming study records.

| Field         | Description                          |
| ------------- | ------------------------------------ |
| `id`          | Unique ID for each record            |
| `subjectname` | Name of the subject                  |
| `topicname`   | Topic being studied                  |
| `testdate`    | Scheduled test date                  |
| `status`      | Whether the topic has been completed |

### `backlog`

Stores topics from tests whose dates have passed, allowing them to be revisited.

| Field         | Description                      |
| ------------- | -------------------------------- |
| `id`          | Unique ID for the backlog record |
| `subjectname` | Name of the subject              |
| `topicname`   | Topic that needs revision        |

## Installation

### Requirements

You need:

* Python 3.x

The project uses Python's built-in libraries, so no external packages are required.

### Running the Application

1. Clone or download this repository.

2. Open a terminal in the project directory.

3. Run the Python file:

```bash
python main.py
```

> Replace `main.py` with the actual name of your Python file if it is different.

The Study Tracker window should open automatically.

## Using the Application

### Create File

Creates the SQLite database and the required tables.

### Add Record

Enter:

* Subject
* Topic
* Test date (`YYYY-MM-DD`)

The record will be saved to the database.

### View All Data

Displays all currently stored study records.

### Upcoming Tests

Displays tests scheduled for today or a future date, ordered by date.

### What to Study

Displays upcoming topics that have not been marked as completed.

### Change Status

Enter the ID of a study record to mark its status as completed.

### Update Data

Moves records with past test dates into the backlog and removes them from the main tracker.

### To Revisit

Displays topics that have been moved into the backlog for revision.

### Search

Records can be searched by:

* Subject name
* Topic name
* Test date

### Edit Data

Allows an existing record to have its subject, topic, or test date changed.

### Delete Record

Removes a selected record from the tracker.

### Delete File

Deletes the local `Study_Tracker.db` database file.

> **Warning:** Deleting the database permanently removes the stored study data.

## Project Structure

A basic project setup can look like this:

```text
Study-Tracker/
│
├── main.py
├── README.md
└── Study_Tracker.db
```

The `Study_Tracker.db` file is created automatically when the database is initialized.

## Future Improvements

Possible improvements for future versions include:

* Add a calendar-based interface
* Add reminders for upcoming tests
* Improve the visual design of the interface
* Add confirmation dialogs before deleting records
* Allow users to select records directly from the table instead of entering IDs
* Add sorting and filtering options
* Add statistics showing study progress
* Separate the database, GUI, and application logic into different modules
* Prevent duplicate records
* Add stronger input validation

## Author

Created as a personal Python project to practice:

* GUI development
* Database management
* SQL
* CRUD operations
* User input validation
* Application design

```
```
