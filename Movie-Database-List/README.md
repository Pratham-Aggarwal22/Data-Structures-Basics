# Movie Database Management System

A hierarchical database implemented using custom Linked List data structures to manage movie titles categorized by genre.

## Data Structure Architecture
- **Doubly Linked List (DLL)**: Represents the high-level **Categories** (Action, Comedy, Drama).
  - Allows traversal in both directions (Next/Prev).
  - Nodes: `Category` objects.
- **Circular Linked List (CLL)**: Represents the **Movies** within each Category.
  - The last movie points back to the first, enabling continuous cycling.
  - Nodes: `Node` objects containing a Title (`string`) and Release Date (`Date*`).

## Usage & Features
- **Categorization**: Dynamically Add/Remove genres (`DLL` operations).
- **Movie Management**: Add movies to specific categories (`CLL` insertion logic).
  - Movies are inserted in alphabetical order for efficient browsing.
- **Search**: Find movies by title across the entire database.
- **Date Comparison**: Custom `Date` class logic to compare release timelines.
