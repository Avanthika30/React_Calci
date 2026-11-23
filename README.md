# Ex04 Simple Calculator - React Project
## Date:14-03-2026
## Name : AVANTHIKA.B
## Reg No : 212224040039

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
### calci.jsx:
```

import React, { useState } from "react";
import "./calci.css";

function Calculator() {
  const [num1, setNum1] = useState("");
  const [num2, setNum2] = useState("");
  const [result, setResult] = useState("");

  function calculate(operator) {
    let a = Number(num1);
    let b = Number(num2);
    let answer;

    switch (operator) {
      case "+":
        answer = a + b;
        break;
      case "-":
        answer = a - b;
        break;
      case "*":
        answer = a * b;
        break;
      case "/":
        answer = b !== 0 ? a / b : "Cannot divide by zero";
        break;
      default:
        answer = "";
    }

    setResult(answer);
  }

  return (
    <div className="calculator">
      <h2>Simple Calculator</h2>

      <input
        type="number"
        placeholder="Enter first number"
        value={num1}
        onChange={(e) => setNum1(e.target.value)}
      />

      <input
        type="number"
        placeholder="Enter second number"
        value={num2}
        onChange={(e) => setNum2(e.target.value)}
      />

      <div className="buttons">
        <button onClick={() => calculate("+")}>+</button>
        <button onClick={() => calculate("-")}>-</button>
        <button onClick={() => calculate("*")}>×</button>
        <button onClick={() => calculate("/")}>÷</button>
      </div>

      <h3>Result: {result}</h3>
    </div>
  );
}

export default Calculator;
```
### calci.css:
```

.calculator {
  width: 320px;
  margin: 80px auto;
  padding: 25px;
  text-align: center;
  background-color: #f2f2f2;
  border-radius: 12px;
  box-shadow: 0 4px 10px #ccc;
}

.calculator input {
  width: 90%;
  padding: 10px;
  margin: 10px 0;
  box-sizing: border-box;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin: 15px 0;
}

.buttons button {
  padding: 10px 18px;
  font-size: 20px;
  cursor: pointer;
  border: none;
  background-color: #2563eb;
  color: white;
  border-radius: 5px;
}

.buttons button:hover {
  background-color: #1e40af;
}

```
### App.jsx:
```
import Calculator from "./calci";

function App() {
  return (
    <div>
      <Calculator />
    </div>
  );
}

export default App;
```
## OUTPUT
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/dc5a67a1-2297-48c1-a495-d8d71d4b49f7" />


## RESULT
The program for developing a simple calculator in React.js is executed successfully.
