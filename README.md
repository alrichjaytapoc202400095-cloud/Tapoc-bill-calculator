<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Electricity Bill Calculator</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6fb;
      margin: 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .container {
      max-width: 600px;
      width: 100%;
    }

    table,
    td,
    th {
      border: 1px solid black;
      border-collapse: collapse;
      padding: 8px;
    }

    table {
      width: 100%;
      margin-top: 20px;
    }

    h1 {
      font-size: 22px;
      margin-bottom: 20px;
    }

    .form-group {
      margin-bottom: 15px;
      display: flex;
      align-items: center;
    }

    label {
      width: 200px;
      font-weight: bold;
    }

    input[type="number"],
    input[type="text"] {
      flex: 1;
      padding: 8px;
      border: 1px solid #bdc3c7;
      border-radius: 5px;
      font-size: 16px;
    }

    button {
      width: 100%;
      padding: 10px;
      background: #2980b9;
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
  </style>
</head>

<body>
  <div class="container">
    <h1>Electricity Bill Calculator</h1>
    <div class="form-group">
      <label for="month">Month:</label>
      <input type="text" id="month" placeholder=" January">
    </div>
    <div class="form-group">
      <label for="power_consumption">Power Consumption (kWh):</label>
      <input type="number" id="power_consumption" min="placeholder=" 100">
    </div>
    <div class="form-group">
      <label for="cost_per_kwh">Cost Per kWh (₱):</label>
      <input type="number" id="cost_per_kwh" min=" placeholder=">
    </div>
    <button onclick="calculate()">Calculate</button>

    <h2>Result:</h2>
    <table id="results_table">
      <tr>
        <th>Month</th>
        <th>Power Consumption (kWh)</th>
        <th>Cost Per kWh (₱)</th>
        <th>Total Result </th>
      </tr>
    </table>
  </div>
  <script>
    function calculate() {
      var month = document.getElementById("month").value;
      var powerConsumption = document.getElementById("power_consumption").value;
      var costPerKwh = document.getElementById("cost_per_kwh").value;
      var results_table = document.getElementById("results_table");

      var totalResult = powerConsumption * costPerKwh;
      var row = results_table.insertRow();

      row.insertCell(0).innerHTML = month;
      row.insertCell(1).innerHTML = powerConsumption;
      row.insertCell(2).innerHTML = costPerKwh;
      row.insertCell(3).innerHTML = `₱ ${totalResult}`;
    }
  </script>
</body>

</html>
