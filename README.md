# ISS Live Tracker & AI News Dashboard

## Project Overview
The ISS Live Tracker & AI News Dashboard is a web application that provides real-time tracking of the International Space Station (ISS), displays the latest news articles, and features an AI chatbot that interacts with the dashboard data. The application is built using React and Vite, styled with Tailwind CSS, and utilizes various APIs to fetch data.

## Features
- **Real-time ISS Tracking**: Displays the current position of the ISS on an interactive map, along with its trajectory and various metrics.
- **Latest News Articles**: Fetches and displays the latest news articles from a reliable news API.
- **AI Chatbot**: A floating chatbot that answers questions based solely on the data available in the dashboard.
- **Interactive Charts**: Visualizes data with interactive charts, including speed tracking of the ISS and news distribution.
- **Responsive Design**: A clean and modern UI that works seamlessly across mobile, tablet, and desktop devices.
- **Dark/Light Mode**: Users can toggle between dark and light themes, with the preference saved in local storage.

## Setup Steps
1. Clone the repository:
   ```
   git clone https://github.com/yourusername/iss-live-tracker-ai-news-dashboard.git
   cd iss-live-tracker-ai-news-dashboard
   ```

2. Install dependencies:
   ```
   npm install
   ```

3. Create a `.env` file based on the `.env.example` file and add your API keys:
   ```
   VITE_NEWS_API_KEY=your_newsapi_key
   VITE_AI_TOKEN=your_huggingface_token
   ```

4. Run the development server:
   ```
   npm run dev
   ```

5. Open your browser and navigate to `http://localhost:3000` to view the application.

## API Setup
- **ISS Tracking API**: [Where the ISS at](https://api.wheretheiss.at/v1/satellites/25544)
- **Astronauts API**: [Open Notify](http://api.open-notify.org/astros.json)
- **News API**: [News API](https://newsapi.org)
- **Hugging Face Inference API**: [Mistral-7B-Instruct](https://api-inference.huggingface.co/models/mistralai/Mistral-7B-Instruct-v0.2)
- **Reverse Geocoding API**: [BigDataCloud](https://api.bigdatacloud.net/data/reverse-geocode-client)

## Environment Variables
- `VITE_NEWS_API_KEY`: Your News API key.
- `VITE_AI_TOKEN`: Your Hugging Face API token.

## Build and Deployment
To create a production build, run:
```
npm run build
```
This will generate a `dist` folder containing the optimized application. 

### Netlify Deployment Steps
1. Push your code to a Git repository.
2. Connect your repository to Netlify.
3. Set the build command to `npm run build` and the publish directory to `dist`.
4. Configure redirects in `netlify.toml` for proper routing.

## License
This project is licensed under the MIT License. See the LICENSE file for details.