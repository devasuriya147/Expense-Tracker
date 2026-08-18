# Expense-Tracker
to calculate the expense 


## Index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Expense Tracker</title>
    <link rel="stylesheet" href="style.css"/>
</head>
<body>
    <div class="container">
        <h1>Expense Tracker</h1>
        <form id="expense-form">
            <input type="text" id="expense-name" placeholder="Expense Name" required>
            <input type="number" id="expense-amount" placeholder="Amount" required>
            <button type="submit">Add Expense</button>
        </form>
        
        <h2>Expenses</h2>
        <ul id="expense-list">

        </ul>

        <div id="total">
            <h3>Total Expense: $<span id="total-amount">0.00</span></h3>
    </div>
    <script src="script.js"></script>
</body>
</html>
```
## CSS
```

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background-color: #f5f5f5;
  padding: 20px;
}

.container {
  max-width: 600px;
  margin: 0 auto;
  background-color: white;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

h1 {
  color: #333;
  margin-bottom: 20px;
  text-align: center;
}

h2 {
  color: #555;
  margin-top: 30px;
  margin-bottom: 15px;
  border-bottom: 2px solid #4caf50;
  padding-bottom: 10px;
}

h3 {
  color: #333;
  margin-top: 20px;
}

form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

input[type="text"],
input[type="number"] {
  flex: 1;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  min-width: 150px;
}

input[type="text"]:focus,
input[type="number"]:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 5px rgba(76, 175, 80, 0.3);
}

button {
  padding: 12px 20px;
  background-color: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: bold;
}

button:hover {
  background-color: #45a049;
}

button:active {
  transform: scale(0.98);
}

#expense-list {
  list-style: none;
  margin-bottom: 20px;
}

#expense-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px;
  background-color: #f9f9f9;
  border-left: 4px solid #4caf50;
  margin-bottom: 10px;
  border-radius: 4px;
}

#expense-list li span:first-child {
  font-weight: bold;
  color: #333;
  flex: 1;
}

#expense-list li span:nth-child(2) {
  color: #d32f2f;
  font-weight: bold;
  margin: 0 15px;
}

#expense-list button {
  padding: 6px 12px;
  background-color: #d32f2f;
  font-size: 12px;
}

#expense-list button:hover {
  background-color: #b71c1c;
}

#total {
  background-color: #f0f0f0;
  padding: 15px;
  border-radius: 4px;
  text-align: right;
}

#total h3 {
  margin-top: 0;
  color: #4caf50;
  font-size: 18px;
}

#total-amount {
  font-size: 24px;
  font-weight: bold;
  color: #d32f2f;
}

```



## js
```

document.addEventListener("DOMContentLoaded", () => {
  const expenseForm = document.getElementById("expense-form");
  const expenseNameInput = document.getElementById("expense-name");
  const expenseAmountInput = document.getElementById("expense-amount");
  const expenseList = document.getElementById("expense-list");
  const totalAmountDisplay = document.getElementById("total-amount");

  let expenses = [];

  // Load expenses from localStorage
  function loadExpenses() {
    const saved = localStorage.getItem("expenses");
    if (saved) {
      expenses = JSON.parse(saved);
      renderExpenses();
      updateTotal();
    }
  }

  // Save expenses to localStorage
  function saveExpenses() {
    localStorage.setItem("expenses", JSON.stringify(expenses));
  }

  // Calculate total expenses
  function calculateTotal() {
    return expenses.reduce((sum, expense) => sum + expense.amount, 0);
  }

  // Update total display
  function updateTotal() {
    const total = calculateTotal();
    totalAmountDisplay.textContent = total.toFixed(2);
  }

  // Render all expenses
  function renderExpenses() {
    expenseList.innerHTML = "";
    expenses.forEach((expense, index) => {
      const li = document.createElement("li");
      li.innerHTML = `
                <span>${expense.name}</span>
                <span>$${expense.amount.toFixed(2)}</span>
                <button type="button" onclick="deleteExpense(${index})">Delete</button>
            `;
      expenseList.appendChild(li);
    });
  }

  // Delete expense
  window.deleteExpense = function (index) {
    expenses.splice(index, 1);
    saveExpenses();
    renderExpenses();
    updateTotal();
  };

  // Add expense
  expenseForm.addEventListener("submit", (e) => {
    e.preventDefault();
    const expenseName = expenseNameInput.value.trim();
    const expenseAmount = parseFloat(expenseAmountInput.value.trim());

    if (expenseName && expenseAmount > 0) {
      expenses.push({
        name: expenseName,
        amount: expenseAmount,
      });
      saveExpenses();
      renderExpenses();
      updateTotal();
      expenseNameInput.value = "";
      expenseAmountInput.value = "";
      expenseNameInput.focus();
    } else {
      alert("Please enter valid expense name and amount");
    }
  });

  // Initial load
  loadExpenses();
});

```


## output
<img width="1884" height="803" alt="image" src="https://github.com/user-attachments/assets/e4ce1218-c541-4e0c-815f-481fdba4ea64" />
