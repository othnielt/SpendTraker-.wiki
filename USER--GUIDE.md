# # Overview

Spend Tracker allows users to create budgets, add expenses to those budgets, and track their spending to make more informed decisions.

# Creating an Account and Logging In

To create an account, users need to provide their email and a password of at least 6 characters. Spend Traker uses Firebase Authentication to securely manage user accounts and store email addresses in the Firebase Firestore database. Once an account is created, users can log in to Spend Tracker at any time using their email and password.


<img width="242" alt="Capture d’écran, le 2023-04-27 à 14 13 28" src="https://user-images.githubusercontent.com/62716703/234954976-2458acc0-82fa-4af5-8bf1-66a6d504486d.png">



<img width="300" alt="Capture d’écran, le 2023-04-27 à 14 14 25" src="https://user-images.githubusercontent.com/62716703/234955115-46f7f74b-fe19-4da1-8b4c-681479374c1b.png">


# Creating a Budget

After creating an account, users will enter the Spend Tracker homepage. Users can create budgets manually or automatically by uploading receipts from stores or household bills.


<img width="333" alt="Capture d’écran, le 2023-04-27 à 14 15 33" src="https://user-images.githubusercontent.com/62716703/234955428-dca085a7-d585-45d8-bd9f-5c491baa401d.png">




# Manual Budget Creation
To create a budget manually, users need to provide a name for the budget and set a maximum spending amount. When the "add" button is pressed, a new budget document is created in the database with the budget name and maximum spending amount. If a budget of the same category already exists, Spend Traker will add the new budget to the user's existing category.

# Automatic Budget Creation
To create a budget automatically, users can upload an image of a receipt to Spend Tracker. The React application sends the image to a local server via an HTTP POST request, which includes the image data in base64 format and some credentials for the Veryfi API to authenticate the request.

The local server uses the credentials to send another HTTP POST request to the Veryfi API, which includes the image data in base64 format and other relevant information, such as the currency and locale of the receipt.

The Veryfi API processes the image data using OCR technology and returns a response in JSON format that includes information about the receipt, such as the merchant name, date, and line items.

The local server receives the JSON response from the Veryfi API and sends it back to the React application via an HTTP response. Spend Tracker can then extract the relevant information from the response and display it to the user or use it to create new expenses in the database.

<img width="673" alt="Capture d’écran, le 2023-04-27 à 14 19 42" src="https://user-images.githubusercontent.com/62716703/234956260-493d57f1-c623-45d9-a4df-09f420f211ba.png">

Each budget is unique. When a budget of the same category is created, Spend Tracker checks if this category already exists. If it exists in the user's budgets, then the new budget is added to the user's existing budget.




# Creating an Expense

Users can add expenses manually by providing a description and amount for each expense or automatically by uploading receipts.

<img width="399" alt="Capture d’écran, le 2023-04-27 à 14 17 45" src="https://user-images.githubusercontent.com/62716703/234955815-f63f6c05-bd29-4bd9-9fa9-c8c1acb3e920.png">


 ## Manual Expense Creation
Each budget card created has two buttons: one for viewing expenses and one for adding expenses manually. Users can create expenses by adding the expense description and the amount allocated to the expense. Once the "add" button is pressed, a new expense document is created in the database. Each expense contains a list of maps containing the expense amount, description, and budget ID. Users can view the list of expenses by clicking on "View Expense."

 ## Automatic Expense Creation
Users can create expenses by uploading a receipt as in the "Create budget by receipt" API. The Veryfi API returns a JSON response with all the expenses.

Users can view all their expenses by clicking on the "View Expense" button. Each expense can be deleted by the user.

<img width="294" alt="Capture d’écran, le 2023-04-27 à 14 18 15" src="https://user-images.githubusercontent.com/62716703/234955951-6e7dbf44-36f2-4f48-a7d2-3480f475d94b.png">


# Notification 

In our budgeting application, we provide a notification feature to inform users when their expenditure exceeds the amount allocated to that budget. This notification is sent using the React-toastify library, which is a popular package for displaying notifications in React applications.

When a user spends more than the allocated budget for a particular expense, our application triggers a function that checks the total amount spent against the maximum budget for that expense. If the amount spent is greater than the maximum budget, the application displays a notification using React-toastify.

The notification provides users with relevant information about the budget that has exceeded its limit. It includes the name of the budget and the percentage of the amount spent. This information helps users to quickly identify the issue and take appropriate action to manage their expenses.

Our notification system is designed to be unobtrusive and informative. Users are notified only when they exceed their budget limits, and the notifications are displayed in a non-intrusive way, allowing users to continue using the application without interruption. Additionally, users can dismiss the notifications if they wish to do so.


<img width="270" alt="Capture d’écran, le 2023-04-27 à 14 58 43" src="https://user-images.githubusercontent.com/62716703/235220249-331d3aa1-0ddf-4dc0-8097-32d3fd0b1150.png">




# Sequencial Diagram 



```mermaid

sequenceDiagram
   
    User->>Browser: Opens Spend Budget
    Browser->>Server: GET https://example.com/spa
    activate Server
    Server-->>Browser: HTML and JavaScript files
    deactivate Server

    Note right of Browser: Browser renders the initial view of the Spend Budget app

    User->>Browser: Clicks "Add Expense" button
    Browser->>Server: POST https://spendTracker/add_expense
    activate Server
    Server-->>Database: Creates new expense document
    deactivate Server

    Note right of Browser: Browser updates the view with the new expense added

    User->>Browser: Clicks "Add Expense with Receipt" button
    Browser->>Server: POST https://spendTracker/add_expense_by_receipt, image data
    activate Server
    Server->>Veryfi_API: Sends image data
    activate Veryfi_API
    Veryfi_API-->>Server: JSON response with expenses
    deactivate Veryfi_API
    Server-->>Database: Creates expense documents
    deactivate Server

    Note right of Browser: Browser updates the view with the new expenses added

    User->>Browser: Clicks "View Expense" button
    Browser->>Server: GET https://spendTracker.com/view_expense
    activate Server
    Server-->>Browser: List of expenses for the selected budget
    deactivate Server

    Note right of Browser: Browser displays the list of expenses for the selected budget

    User->>Browser: Clicks "Delete" button next to an expense
    Browser->>Server: POST https://spendTracker.com/delete_expense
    activate Server
    Server-->>Database: Deletes the expense document
    deactivate Server

    Note right of Browser: Browser updates the view with the expense removed


```


