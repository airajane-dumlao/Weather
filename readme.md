# 🌤️ Weather Web App

A modern, responsive weather application with a beautiful glassmorphism design. Get real-time weather information for any city worldwide with a sleek, professional interface.

![Weather App](https://img.shields.io/badge/Weather-App-blue) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

### 🎨 Modern UI/UX
- **Glassmorphism Design** - Beautiful semi-transparent cards with backdrop blur effects
- **Dark Mode Optimized** - Excellent readability with carefully chosen color schemes
- **Smooth Animations** - Micro-interactions and transitions throughout the app
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices

### 🔍 Search Functionality
- **City Search** - Search for weather by city name (e.g., Manila, Tokyo, New York)
- **Auto-detect Location** - Automatically fetches weather for your current location on page load
- **Loading States** - Visual feedback with spinner animation during API calls
- **Error Handling** - Clear error messages for invalid city searches

### 📊 Weather Information
- **Current Temperature** - Large, prominent temperature display
- **Weather Condition** - Descriptive weather status (e.g., "Partly Cloudy", "Clear Sky")
- **City & Date** - Clear header with location and current date
- **Weather Icon** - Animated weather icons that match current conditions
- **Detailed Metrics**:
  - 💧 Humidity (with visual progress bar)
  - 💨 Wind Speed
  - 🌡️ Feels Like Temperature
  - 👁️ Visibility
  - 📊 Air Pressure

### 🎯 User Experience
- **Keyboard Support** - Press Enter to search
- **Hover Effects** - Interactive cards with lift animations
- **Focus States** - Clear visual feedback on form inputs
- **Smooth Transitions** - 0.3s ease transitions for all interactions

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with:
  - CSS Variables for theming
  - Flexbox & Grid layouts
  - Backdrop filters (glassmorphism)
  - Animations & transitions
- **JavaScript (ES6+)** - Async/await API calls
- **Bootstrap 5.3.2** - Responsive grid system
- **Font Awesome 4.7.0** - Icons
- **Google Fonts (Poppins)** - Modern typography
- **OpenWeatherMap API** - Weather data

## 📁 Project Structure

```
weather-webapp/
│
├── index.html          # Main HTML structure
├── style.css           # All styling and animations
├── script.js           # JavaScript logic and API calls
├── README.md           # Project documentation
│
└── imgs/               # Image assets
    ├── clear-sky.png
    ├── cloudy.png
    ├── drizzle.png
    ├── fog.png
    ├── snow.png
    ├── storm.png
    ├── sun.png
    ├── weather.jpg     # Background image
    └── icons/          # Weather detail icons
        ├── icons8-humidity-50.png
        ├── icons8-windy-weather-50.png
        ├── icons8-temperature-30.png
        ├── icons8-eye-30.png
        └── icons8-air-instrumentation-24.png
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- An API key from [OpenWeatherMap](https://openweathermap.org/api)

### Installation

1. **Clone or download the repository**
   ```bash
   git clone <repository-url>
   cd weather-webapp
   ```

2. **Get your API Key**
   - Sign up for a free account at [OpenWeatherMap](https://openweathermap.org/api)
   - Navigate to API keys section
   - Copy your API key

3. **Configure API Key**
   - Open `script.js`
   - Replace the `apikey` constant with your API key:
   ```javascript
   const apikey = "YOUR_API_KEY_HERE";
   ```

4. **Run the Application**
   - Simply open `index.html` in your web browser
   - Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (http-server)
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```
   - Navigate to `http://localhost:8000` in your browser

## 📖 Usage

### Searching for Weather

1. **By City Name**
   - Type a city name in the search bar (e.g., "Manila", "Tokyo", "London")
   - Click the search button or press Enter
   - View the weather information displayed

2. **Auto Location**
   - The app automatically detects your location on page load
   - Weather for your current location is displayed immediately
   - A "Current" badge appears when using location-based weather

### Understanding the Display

- **Header Section**: Shows city name, current date, and weather condition
- **Main Card**: Displays weather icon and temperature
- **Details Grid**: Shows all weather metrics in organized cards
- **Humidity Bar**: Visual progress bar indicating humidity percentage

## 🎨 Design Features

### Glassmorphism
- Semi-transparent backgrounds with `rgba(255, 255, 255, 0.08)`
- Backdrop blur effect (`blur(12px)`)
- Soft borders and shadows for depth

### Color Scheme
- Dark gradient background
- High contrast text for readability
- Accent colors for interactive elements
- CSS variables for easy theming

### Typography
- **Poppins** font family
- Clear hierarchy:
  - Temperature: 56px, bold
  - City: 32px, bold
  - Labels: 13px, regular

### Animations
- Fade-in on page load
- Floating weather icon
- Card hover lift effect
- Smooth transitions (0.3s ease)
- Loading spinner
- Shake animation for errors

## 🔧 API Configuration

The app uses the OpenWeatherMap API:

- **Endpoint**: `https://api.openweathermap.org/data/2.5/weather`
- **Free Tier**: 60 calls/minute, 1,000,000 calls/month
- **Units**: Metric (Celsius, km/h, km)
- **Required Parameters**:
  - `q`: City name (for city search)
  - `lat` & `lon`: Coordinates (for location search)
  - `units`: metric
  - `appid`: Your API key

## 📱 Responsive Breakpoints

- **Desktop**: Full layout with 3-column grid
- **Tablet** (≤768px): 2-column grid, adjusted spacing
- **Mobile** (≤480px): Single column, stacked layout

## 🐛 Troubleshooting

### Common Issues

1. **Weather not loading**
   - Check your API key is correct
   - Verify internet connection
   - Check browser console for errors

2. **Location not working**
   - Ensure location permissions are granted
   - Some browsers require HTTPS for geolocation

3. **Styling issues**
   - Clear browser cache
   - Ensure all CSS files are loaded
   - Check browser compatibility (modern browsers required)

## 🔒 Security Notes

- **API Key**: The current implementation has the API key in the client-side code
- **For Production**: Consider using a backend proxy to hide your API key
- **Rate Limiting**: Be aware of API rate limits

## 📝 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ⚠️ Internet Explorer (not supported)

## 🎯 Future Enhancements

Potential features for future versions:
- [ ] Temperature unit toggle (Celsius/Fahrenheit)
- [ ] 5-day weather forecast
- [ ] Weather alerts and notifications
- [ ] Favorite cities list
- [ ] Weather history
- [ ] Multiple location comparison
- [ ] Dark/Light theme toggle
- [ ] Weather maps integration

## 📄 License

This project is open source and available for educational purposes.

## 👨‍💻 Credits

- **Weather Icons**: Icons8
- **Weather Data**: OpenWeatherMap API
- **Fonts**: Google Fonts (Poppins)
- **Icons**: Font Awesome

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📧 Support

For support, please open an issue in the repository or contact the development team.

---

**Made with ❤️ using modern web technologies**

