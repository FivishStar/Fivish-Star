# Library Management System in Python

library = []

while True:
    print("\n===== LIBRARY MANAGEMENT SYSTEM =====")
    print("1. Add Book")
    print("2. View Books")
    print("3. Search Book")
    print("4. Remove Book")
    print("5. Exit")

    choice = input("Enter your choice: ")

    # Add Book
    if choice == '1':
        book = input("Enter book name: ")
        library.append(book)
        print(book, "added successfully!")

    # View Books
    elif choice == '2':
        if len(library) == 0:
            print("No books available.")
        else:
            print("\nBooks in Library:")
            for i, book in enumerate(library, start=1):
                print(i, ".", book)

    # Search Book
    elif choice == '3':
        search = input("Enter book name to search: ")
        if search in library:
            print(search, "is available in library.")
        else:
            print(search, "not found.")

    # Remove Book
    elif choice == '4':
        remove = input("Enter book name to remove: ")
        if remove in library:
            library.remove(remove)
            print(remove, "removed successfully!")
        else:
            print(remove, "not found.")

    # Exit
    elif choice == '5':
        print("Exiting Library Management System...")
        break

    else:
        print("Invalid choice! Try again.")