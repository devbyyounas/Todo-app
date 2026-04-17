# 📝Flutter To-Do App

A simple and clean **To-Do List Application** built with Flutter.
This app allows users to manage daily tasks with features like adding, editing, deleting, and saving tasks locally.

## Features

* Add new tasks
* Edit existing tasks
* Delete tasks (Swipe to delete)
* Mark tasks as completed
* Persistent storage using SharedPreferences
* Clean and responsive UI
* Swipe hint for better user experience

---

## Screenshots



---

## Tech Stack

* **Flutter** (UI Development)
* **Dart** (Programming Language)
* **SharedPreferences** (Local Storage)

## Project Structure

```
lib/
│
├── Model/
│   └── model.dart        # Todo model class
│
├── Screens/
│   └── todo_screen.dart  # Main UI screen
│
└── main.dart             # Entry point
```
## How It Works

* Tasks are stored locally using **SharedPreferences**
* Data is encoded/decoded using JSON
* State is managed using `setState()`
* Swipe gesture is implemented using `Dismissible`

## Future Improvements

* 🔄 State management using Provider / Riverpod
* ☁️ Firebase integration (Cloud sync)
* 🔔 Task reminders & notifications
* 🎨 Advanced UI/UX with animations

## Author

**Muhammad Younas**
Flutter Developer

## License

This project is open source and available under the MIT License.