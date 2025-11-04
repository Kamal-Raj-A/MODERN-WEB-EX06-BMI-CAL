# Ex06 BMI Calculator
## Date: 04-11-2025

## AIM
To create a BMI calculator using React Router 

## ALGORITHM
### STEP 1 State Initialization
Manage the current page (Home or Calculator) using React Router.

### STEP 2 User Input
Accept weight and height inputs from the user.

### STEP 3 BMI Calculation
Calculate the BMI based on user input.

### STEP 4 Categorization
Classify the BMI result into categories (Underweight, Normal weight, Overweight, Obesity).

### STEP 5 Navigation
Navigate between pages using React Router.

## PROGRAM

### App.js :
```
import React from "react";
import { BrowserRouter as Router, Routes, Route, Link } from "react-router-dom";
import Home from "./components/Home";
import Calculator from "./components/Calculator";

function App() {
  return (
    <Router>
      <div className="App" style={{ textAlign: "center", padding: "20px" }}>
        <h1>BMI Calculator</h1>
        <nav>
          <Link to="/" style={{ margin: "10px" }}>Home</Link>
          <Link to="/calculator" style={{ margin: "10px" }}>Calculator</Link>
        </nav>

        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/calculator" element={<Calculator />} />
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

### Home.js :

```
import React from "react";
import { Link } from "react-router-dom";

const Home = () => {
  return (
    <div>
      <h2>Welcome to the BMI Calculator</h2>
      <p>Calculate your Body Mass Index (BMI) and know your health category.</p>
      <Link to="/calculator">
        <button style={{ padding: "10px 20px", marginTop: "10px" }}>Start</button>
      </Link>
    </div>
  );
};

export default Home;
```

### Calculator.js :

```
import React, { useState } from "react";

const Calculator = () => {
  const [weight, setWeight] = useState("");
  const [height, setHeight] = useState("");
  const [bmi, setBmi] = useState(null);
  const [category, setCategory] = useState("");

  const calculateBMI = () => {
    if (weight && height) {
      const heightInMeters = height / 100; // cm to meters
      const bmiValue = (weight / (heightInMeters * heightInMeters)).toFixed(2);
      setBmi(bmiValue);

      // Categorization
      if (bmiValue < 18.5) setCategory("Underweight");
      else if (bmiValue < 24.9) setCategory("Normal weight");
      else if (bmiValue < 29.9) setCategory("Overweight");
      else setCategory("Obesity");
    } else {
      alert("Please enter both weight and height!");
    }
  };

  return (
    <div style={{ padding: "20px" }}>
      <h2>BMI Calculator</h2>

      <div style={{ margin: "10px" }}>
        <label>Weight (kg): </label>
        <input
          type="number"
          value={weight}
          onChange={(e) => setWeight(e.target.value)}
          placeholder="Enter weight"
        />
      </div>

      <div style={{ margin: "10px" }}>
        <label>Height (cm): </label>
        <input
          type="number"
          value={height}
          onChange={(e) => setHeight(e.target.value)}
          placeholder="Enter height"
        />
      </div>

      <button onClick={calculateBMI} style={{ padding: "10px 20px" }}>
        Calculate
      </button>

      {bmi && (
        <div style={{ marginTop: "20px" }}>
          <h3>Your BMI: {bmi}</h3>
          <h4>Category: {category}</h4>
        </div>
      )}
    </div>
  );
};

export default Calculator;
```

## OUTPUT
<img width="1918" height="902" alt="image" src="https://github.com/user-attachments/assets/497d3ded-1722-400e-b745-f89343f8f465" />
<img width="1919" height="714" alt="image" src="https://github.com/user-attachments/assets/290dc8be-ae0e-4249-955d-981c0781ebcf" />

## RESULT
The program for creating BMI Calculator using React Router is executed successfully.
