# Lab-Task-04-MAD
# Book Catalogue – Collections and Dynamic Lists

## Project Overview

This project is an Android Book Catalogue application developed using Kotlin and Jetpack Compose as part of Mobile Application Development Lab Task #04.

The application displays a collection of 12 books and allows users to search, filter, sort, expand book details, and manage a personal reading list. It demonstrates the use of Kotlin collections and state management in Jetpack Compose.

## Features

- **Book Catalogue:** Displays 12 sample books.
- **Expandable Cards:** Tap a book card to view additional information, including its publication year and book ID.
- **Search:** Search books by title or author. Search is case-insensitive.
- **Category Filtering:** Filter books by All, Programming, Databases, and Networks.
- **Sorting:** Sort books by Title A to Z or Newest First.
- **Reading List:** Add or remove books from the reading list.
- **Result Summary:** Displays the number of visible books and books in the reading list.
- **Empty State:** Displays a message when no matching books are found.
- **Clear Filters:** Reset the search text and category filter.
- **State Preservation:** Maintains relevant screen state during device rotation.
- **Stable List Items:** Uses book IDs as stable keys to maintain expanded card state.

## Technologies Used

- Kotlin
- Android Studio
- Jetpack Compose
- Material 3
- LazyColumn
- Kotlin Collections
- Android Emulator

## Project Structure

Main implementation files:

- `MainActivity.kt` – Main activity that displays the Book Catalogue screen.
- `BookCatalogueScreen.kt` – Contains the Book data class, sample book list, screen UI, search, filtering, sorting, reading list, and expandable book cards.

## Sample Data

The application contains 12 sample books from three categories:

- Programming
- Databases
- Networks

Each book contains the following information:

- Book ID
- Title
- Author
- Category
- Publication Year

## How to Run the Project

1. Clone or download this repository.
2. Open the project in Android Studio.
3. Allow Gradle to sync.
4. Start an Android Emulator or connect an Android device.
5. Click the Run button.
6. The Book Catalogue screen will appear.

## Testing and Verification

I tested the implemented features using the Android Emulator.

The following areas were verified:

- Expand and collapse book cards.
- Search by book title and author.
- Apply category filters.
- Change sorting order.
- Add and remove books from the reading list.
- Verify result and reading list counts.
- Rotate the emulator and check state preservation.
- Test empty search results and Clear Filters.
- Verify expanded card state after search, filtering, and sorting.

### Dry Run Exercises

Both dry-run exercises were completed and their expected outputs were verified.

**Final Verification:**

| Verification | Result |
|---|---|
| Requirements R1–R8 | Passed |
| Dry Run Exercise 1 | Passed |
| Dry Run Exercise 2 | Passed |
| Project Build | Successful |
| Remaining Issues | None |

## Screenshots

The project screenshots are available in the `screenshots` folder:

- Full Book Catalogue
- Filtered Book List
- Empty State

## Conclusion

Through this project, I learned how to use Kotlin data classes and collections with Jetpack Compose. I also practiced building dynamic lists, managing UI state, implementing search and filters, sorting data, and maintaining state during screen rotation.

This task helped me understand how to create interactive and stateful Android applications using Jetpack Compose.
