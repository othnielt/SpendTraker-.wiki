<h1>Spend Tracker App </h1>



![images-1](https://user-images.githubusercontent.com/62716703/235179529-50cc1124-9e50-4485-bbfd-ef1c5d72d309.png)


<h1>Introduction</h1>

Spend Tracker is an innovative web application developed for the CSI4900 course. It is designed to assist users in tracking their expenses and making more informed spending decisions. The app offers a variety of features, including the ability to create a budget, add expenses, and view spending history.

By using Spend Tracker, users can identify areas where they can cut costs and optimize their spending habits. This can lead to significant savings over time and help users achieve their financial goals. The app is user-friendly, with an intuitive interface that makes it easy to navigate and access all its features.

In addition to its practical benefits, Spend Tracker is also a valuable tool for anyone looking to improve their financial literacy. It offers insights into how money is spent and provides a platform for users to experiment with different budgeting strategies.

Overall, Spend Tracker is a powerful tool that can help users take control of their finances and make informed decisions about their spending. It is an excellent resource for anyone looking to improve their financial well-being and achieve their financial goals.
## Technologies Used

* React.js
* Firebase
* Node.js
* Express.js
* API 

# Getting Started

## Clone the repository to your local machine.
Open the terminal and navigate to the project directory.
Run npm install to install the necessary packages.
Create a Firebase project and replace the Firebase configuration object in the src/firebase.js file with your own configuration.
Run npm start to start the application in development mode.

## Features

* User authentication: Users can sign up and log in to the app to access their personal budget and expense data.
* Budget creation: Users can create a new budget either manually by specifying a name and maximum spending amount, or by uploading receipts.
* Expense tracking:Users can add new expenses either manually or by uploading receipts to their budget by providing a description and amount for each expense.
* Expense removal: Users can remove expenses from their budget by clicking on a button next to each expense.
* Spending history: Users can view a history of their expenses over time, including the date, description, and amount for each expense.
* Notification: Users can receive notifications about their spending.

## Folder Structure

* src/: Contains the main source code for the app.
  * App.js: Contains the main App component that renders the UI of the app.
  * index.js: Renders the App component to the DOM.
  * Server.js: Makes a call to the Veryfi API
  * Test/: contains firebase test
  * Components/: Contains the React components used to build the UI of the app.
  * Provider/: Contains the AuthContext and AuthProvider components used for user authentication.
  * Repository/: Contains the functions used to interact with the Firebase database.
  * firebase.js: Contains the Firebase configuration object and exports the Firebase authentication and database objects.

## Available Scripts

## In the project directory, you can run:

### npm start
Runs the app in the development mode.<br />
Open http://localhost:3000/ to view it in the browser.

The page will reload if you make edits.<br />
You will also see any lint errors in the console.

### npm test
Launches the test runner in the interactive watch mode.<br />

### npm run build
Builds the app for production to the build folder.<br />
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br />
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### npm run eject
Note: this is a one-way operation. Once you eject, you can’t go back!

If you aren’t satisfied with the default build toolchain configuration, you can eject at any time. This command will remove the single build dependency from your project and copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except eject will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use eject. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready

# API reference 

https://www.veryfi.com 

