# Getting Started

# Overview
Spend App is designed to help users take control of their finances and make more informed spending decisions. The app offers a wide range of features, including the ability to create budgets manually or automatically by uploading receipts, add expenses to those budgets, and track spending over time.

 # Creating an Account and Logging In
To create an account on Spend App, the user simply needs to provide their email address and a secure password of at least 6 characters. Spend App uses Firebase Authentication to securely manage user accounts and store email addresses in the Firebase Firestore database. Once an account is created, the user can log in to Spend App at any time using their email and password.

# Creating a Budget
Spend App offers users the ability to create budgets manually or automatically by uploading receipts from purchases or household bills.

 ## Manual Budget Creation

To create a budget manually, the user simply provides a name for the budget and sets a maximum spending amount. When the "add" button is pressed, a new budget document is created in the database with the budget name and maximum spending amount. If a budget of the same category already exists, Spend App will add the new budget to the user's existing category.

 ## Automatic Budget Creation

To create a budget automatically, the user uploads an image of a receipt to Spend App, which is then processed using OCR technology by the Veryfi API. Spend App then extracts relevant information from the JSON response, such as the merchant name, date, and line items, and uses it to create new expenses in the database.

# Creating an Expense
Spend App allows users to add expenses manually by providing a description and amount for each expense. Alternatively, users can upload a receipt to automatically create expenses using the Veryfi API. Each expense document in the database contains a list of maps with the expense amount, description, and budget ID. Users can view their expenses by clicking the "View Expense" button and delete expenses as needed.