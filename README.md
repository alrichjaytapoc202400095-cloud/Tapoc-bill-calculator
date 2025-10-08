<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Electric Bill Calculator</title>
        <style>
            body {
                font-family: Arial, sans-serif;
                background: #FFA4A4;
                margin: 0;
                padding: 0;
            }
            
            h1 {
                text-align: center;
                margin-top: 40px;
                color: #2d3e50;
            }
            
            form {
                background: #F4E9D7;
                max-width: 350px;
                margin: 40px auto;
                padding: 30px 25px;
                border-radius: 10px;
                box-shadow: 0 2px 8px rgba(44, 62, 80, 0.1);
            }
            
            label {
                display: block;
                margin-bottom: 8px;
                color: #0046FF;
                font-weight: bold;
            }
            input[type="number"], input[type="text"] {
                width: 100%;
                padding: 8px;
                margin-bottom: 18px;
                border: 1px solid #bdc3c7;
                border-radius: 5px;
                font-size: 16px;
            }
            button {
                width: 100%;
                padding: 10px;
                background: #0046FF;
                color: #fff;
                border: none;
                border-radius: 5px;
                font-size: 16px;
                cursor: pointer;
                transition: background 0.2s;
            }
            button:hover {
                background: #3498db;
            }
            
            table, td {
            border: 1px solid black;
            }
            
        </style>
    </head>
    <body>
        <h1>Electric Bill Calculator</h1>

  <label>Month:</label>
  <input type="text" id="month" placeholder=" January">
  <br><br>

  <label>Power Consumption (kWh):</label>
  <input type="number" id="power" placeholder="100">
  <br><br>

  <label>Cost per kWh (₱):</label>
  <input type="number" id="cost" placeholder="10">
  <br><br>

  <button type="button" onclick="myFunction()">Calculate</button>
  <br><br>

  <table id="results_table" border="1" cellpadding="5">
    <tr>
      <th>Month</th>
      <th>Power Consumption (kWh)</th>
      <th>Cost Per kWh (₱)</th>
      <th>Result</th>
    </tr>
  </table>

  <script>
    function myFunction() {
      var results_table = document.getElementById("results_table");
      var month = document.getElementById("month").value;
      var power = document.getElementById("power").value;
      var cost = document.getElementById("cost").value;

      
      var total = power * cost;

      var row = results_table.insertRow(-1);

      var month_cell = row.insertCell(0);
      var power_cell = row.insertCell(1);
      var cost_cell = row.insertCell(2);
      var result_cell = row.insertCell(3);

      month_cell.innerHTML = month;
      power_cell.innerHTML = power;
      cost_cell.innerHTML = cost;
      result_cell.innerHTML = "₱ " + total.toLocaleString();
    }
  </script>

</body>
</html>
