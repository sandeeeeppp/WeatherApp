🌤️ Simple Weather App

A clean and responsive weather application that allows users to search for real-time weather conditions in any city. Built with HTML, CSS, and JavaScript, utilizing the OpenWeatherMap API.

✨ Features

Real-time Weather Data: Fetches current temperature, humidity, and wind speed.

Dynamic Icons: Changes weather icons based on conditions (Rain, Clouds, Clear, Mist, etc.).

Error Handling: Displays an error message for invalid city names.

Responsive Design: Looks good on both desktop and mobile devices.

🚀 How to Run Locally

Since this project protects the API key using a .gitignore file, you need to add your own key to run it.

Clone the repository:

git clone [https://github.com/sandeeeeppp/WeatherApp.git](https://github.com/sandeeeeppp/WeatherApp.git)


Navigate to the folder:

cd WeatherApp


Create the configuration file:
Create a new file named config.js in the root folder.

Add your API Key:
Paste the following code into config.js and replace the text with your own OpenWeatherMap key:

const config = {
    apiKey: "YOUR_OPENWEATHERMAP_API_KEY_HERE"
};


Open index.html in your browser to verify it works!

🛠️ Technologies Used

HTML5

CSS3

JavaScript (Vanilla)

OpenWeatherMap API