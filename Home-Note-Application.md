# NoteApplication Wiki

## Overview
NoteApplication is a simple and efficient note-taking app that allows users to create, manage, and store personal notes.

## Features
- **Create Notes**: Users can create notes with a title and content.
- **Edit Notes**: Update the content of existing notes.
- **Delete Notes**: Remove notes that are no longer needed.
- **List Notes**: Display all created notes in a list.
- **Load More**: Users can load additional notes.
- **Refresh**: Refresh the notes list.

## Project Structure
```
NoteApplication/
│── app/
│   │── src/
│   │   │── main/
│   │   │   │── java/com/vn/note
│   │   │   │   │── ui/            # UI components (Compose screens)
│   │   │   │   │── viewmodel/      # ViewModels for managing UI-related data
│   │   │   │   │── repository/     # Data repository for accessing local storage
│   │   │   │   │── storage/        # Local database and data persistence
│   │   │   │   │── model/          # Data UI models
│   │   │   │   │── utils/          # Utility functions
│   │── build.gradle.kts
│── gradle/
│── settings.gradle.kts
│── README.md
```

## Technologies Used:
Uses MVVM architecture and Clean Architecture.
- **Programming Language**: Kotlin, Jetpack Compose
- **Framework**: Android SDK
- **Libraries**: Room, LiveData, ViewModel, Navigation, etc.

## Installation Guide
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Diggory1258/NoteApplication.git
   ```
2. **Open the project in Android Studio**
3. **Sync the project**
4. **Run the application**

## Contributions
We welcome all contributions from the community. If you would like to contribute, please:

1. **Fork this repository**
2. **Create a new branch**:
   ```bash
   git checkout -b new_feature
   ```
3. **Commit your changes**:
   ```bash
   git commit -m 'commit message'
   ```
4. **Push to the branch**:
   ```bash
   git push origin new_feature
   ```
5. **Create a Pull Request**

