<!DOCTYPE html>
<html>
<head>
    <title>Weather App</title>
    <style>
        body {
            font-family: Arial;
            background: lightblue;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .box {
            background: white;
            padding: 20px;
            width: 250px;
            text-align: center;
            border-radius: 10px;
        }

        input {
            width: 90%;
            padding: 8px;
        }

        button {
            margin-top: 10px;
            padding: 8px 15px;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div class="box">
    <h2>Weather App</h2>
    <input id="city" placeholder="Enter city name">
    <br>
    <button onclick="showWeather()">Check Weather</button>

    <p id="output"></p>
</div>

<script>
    function showWeather() {
        let city = document.getElementById("city").value;
        let result = document.getElementById("output");

        if (city === "") {
            result.innerHTML = "Please enter city name";
            return;
        }

        // Dummy weather data
        result.innerHTML =
            "City: " + city + "<br>" +
            "Temperature: 28°C<br>" +
            "Weather: Sunny ☀️<br>" +
            "Humidity: 60%";
    }
</script>

</body>
</html>
