# Ex.06 Design of a Standard Calculator
## Date:07/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
calculator.html
<html>
    <head>
        <title>CALCULATOR</title>
       
        <link rel="stylesheet" href="calculator.css">
    </head>
    <body>
    <center>
        <h3>JASRA J - 26017472</h3>
        <h1>CALCULATOR</h1>
        
	<input type="text" id="display" readonly>
	<br><br>
	<button onclick="AC()">AC</button>
    <button onclick="append('/100')">%</button>
    <button onclick="DEL()">DEL</button>
    <button onclick="append('/')">/</button>
    <br><br>
    <button onclick="append('7')">7</button>
    <button onclick="append('8')">8</button>
    <button onclick="append('9')">9</button>
    <button onclick="append('*')">x</button>
    <br><br>
    <button onclick="append('4')">4</button> 
    <button onclick="append('5')">5</button>
    <button onclick="append('6')">6</button>
    <button onclick="append('-')">-</button>
    <br><br>
    <button onclick="append('1')">1</button> 
    <button onclick="append('2')">2</button>
    <button onclick="append('3')">3</button>
    <button onclick="append('+')">+</button>
    <br><br>
    <button onclick="append('00')">00</button>
    <button onclick="append('0')">0</button>
    <button onclick="append('.')">.</button>
    <button onclick="Result()">=</button>
    <br><br>
    </center>
    <script src="calculator.js"></script>
    </body>
</html>


calculator.css

body{
  background-color: white;
  font-family: Arial, sans-serif;
  text-align: center;
  margin:30px;
}

h1 {
  color: black;
  margin-top: 40px;
  letter-spacing: 3px;
}

#display {
  width: 280px;
  height: 60px;
  font-size: 28px;
  text-align: right;
  padding: 10px;
  margin:10px auto;
  border: 4px solid black;
  border-radius: 10px;
  background-color: white;
}

button {
  width: 65px;
  height: 60px;
  font-size: 20px;
  font-weight: bold;
  background-color:grey;
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
}

button:hover {
  background-color:grey;
}

button:active {
  background-color: grey;
}

calculator.js

function append(x)
{
    document.getElementById('display').value+=x;
}
function Result()
{
    var expr=document.getElementById('display').value;
    document.getElementById('display').value=eval(expr);
   
}
function AC()
{
    document.getElementById('display').value='';
}
function DEL()
{
    document.getElementById('display').value=document.getElementById('display').value.slice(0,-1);
}

```	

## OUTPUT:
![alt text](<Screenshot (48).png>)

![alt text](<Screenshot (49)-1.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
