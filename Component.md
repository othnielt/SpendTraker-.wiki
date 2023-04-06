Component Detail

BudgetCard Component
The BudgetCard component is responsible for displaying the details of a single budget. It receives the following props:

name: the name of the budget
amount: the current amount of the budget
max: the maximum amount of the budget
budgetId: the unique identifier of the budget
listOfExpense: an array of expenses associated with the budget
onAddExpenseClick: a function to handle the click event for adding a new expense to the budget.
The BudgetCard component renders the budget details using React Bootstrap components such as Card, ProgressBar, and Button. It also displays the list of expenses associated with the budget using the ViewExpensesModal component.

AddBudgetModal Component
The AddBudgetModal component is responsible for displaying a modal that allows users to add a new budget. It receives the following props:

show: a boolean indicating whether the modal should be displayed or not
handleClose: a function to handle the closing of the modal
handleAddBudget: a function to handle the submission of the new budget data
currentUser: the unique identifier of the current user
The AddBudgetModal component renders a Modal component from React Bootstrap that contains a form for adding a new budget. The form contains two fields, one for the name of the budget and the other for the maximum amount of the budget. Upon submission, the handleAddBudget function is called with the entered data, and the modal is closed.

AddExpenseModal Component
The AddExpenseModal component is responsible for displaying a modal that allows users to add a new expense to a budget. It receives the following props:

show: a boolean indicating whether the modal should be displayed or not
handleClose: a function to handle the closing of the modal
defaultBudgetId: the unique identifier of the budget to which the new expense will be added
userId: the unique identifier of the current user
amount: the current amount of the budget
max: the maximum amount of the budget
The AddExpenseModal component renders a Modal component from React Bootstrap that contains a form for adding a new expense. The form contains two fields, one for the description of the expense and the other for the amount of the expense. Upon submission, the AddExpense function is called with the entered data, and the modal is closed. The AddExpenseModal component also displays a toast notification based on the updated budget ratio.

AddExpenseOption Component
The AddExpenseOption component is responsible for displaying a modal that allows users to choose how they want to add a new expense to a budget. It receives the following props:

showModal: a boolean indicating whether the modal should be displayed or not
setShowModal: a function to handle the closing of the modal
defaultBudgetId: the unique identifier of the budget to which the new expense will be added
userId: the unique identifier of the current user
The AddExpenseOption component renders a Modal component from React Bootstrap that contains two buttons: one for adding a new expense manually using the AddExpenseModal component and the other for adding a new expense using the camera. Upon clicking the corresponding button, the respective modal is displayed.

ViewExpensesModal Component
The ViewExpensesModal component is responsible for displaying a modal that shows the list of expenses associated with a budget. It receives the following props:

show: a boolean indicating whether the modal should be displayed or not
handleClose: a function to handle the closing of the modal
listOfExpense: an array of expenses associated with