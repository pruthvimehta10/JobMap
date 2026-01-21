# LocalJobs - Mumbai Job Discovery Platform

A modern, interactive job discovery platform for Mumbai with real-time map visualization and advanced filtering.

## 🚀 Features

- **🗺️ Interactive Map**: Real-time job location mapping with Leaflet
- **🔍 Smart Search**: Search jobs by title, company, or location
- **📍 Geolocation**: Find jobs near your current location
- **📱 Mobile-First**: Responsive design for all devices
- **⚡ Real-time Updates**: Live job filtering and search
- **🎯 Enhanced Pinpointing**: Advanced map markers and visibility controls
- **🔄 Multiple APIs**: Integrated with Adzuna, LinkedIn, and Indeed

## 🛠️ Tech Stack

- **Frontend**: React 18 + Vite
- **Maps**: Leaflet + React-Leaflet
- **Styling**: CSS3 with modern animations
- **APIs**: Adzuna Jobs API, LinkedIn Jobs API, Indeed Jobs API
- **Geocoding**: OpenStreetMap Nominatim

## 📦 Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/localjobs-mumbai.git
cd localjobs-mumbai
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env with your actual API keys
# VITE_ADZUNA_APP_ID=your_adzuna_app_id_here
# VITE_ADZUNA_API_KEY=your_adzuna_api_key_here
```

4. **Run the development server**
```bash
npm run dev
```

5. **Open your browser**
```
http://localhost:5173
```

## 🔑 API Configuration

### Required API Keys

1. **Adzuna API** (Primary job source)
   - Sign up at [Adzuna Developer Portal](https://developer.adzuna.com/)
   - Get your App ID and API Key
   - Add them to your `.env` file

2. **Optional APIs**
   - **RapidAPI**: For LinkedIn and Indeed jobs
   - **JobData API**: Additional job sources

### Environment Variables

Create a `.env` file in the root directory:

```env
# Adzuna API Credentials
VITE_ADZUNA_APP_ID=your_adzuna_app_id_here
VITE_ADZUNA_API_KEY=your_adzuna_api_key_here

# Optional APIs
VITE_RAPIDAPI_KEY=your_rapidapi_key_here
VITE_JOBDATA_API_KEY=your_jobdata_api_key_here
```

## 🎯 Usage

### Basic Features

- **Search Jobs**: Use the search bar to find jobs by title, company, or location
- **Map Navigation**: Click and drag to explore, use zoom controls
- **Job Details**: Click on any job to see detailed information
- **Apply**: Direct links to application forms
- **Location Services**: Click "My Location" to find jobs near you

### Advanced Features

- **Multiple Markers**: Different marker types for jobs, companies, and addresses
- **Heat Map**: Visual job density overlay
- **Radius Search**: Search within specific distance from your location
- **Real-time Filtering**: Instant search results as you type
- **Professional UI**: Modern, clean interface with smooth animations

## 🏗️ Project Structure

```
src/
├── components/
│   ├── MapView.jsx          # Interactive map component
│   ├── JobsList.jsx         # Job listings sidebar
│   ├── JobBottomSheet.jsx   # Job details modal
│   └── FilterSheet.jsx      # Advanced filters
├── api/
│   └── jobApi.js            # API integration layer
├── config/
│   └── api.js               # Secure API configuration
├── data/
│   ├── jobs.json            # Sample job data
│   └── landmarks.json       # Mumbai landmarks
├── styles.css               # Global styles
└── App.jsx                  # Main application component
```

## 🔧 Development

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

### Environment Setup

The app uses environment variables for API keys:

- Development: Uses `.env` file
- Production: Uses environment variables
- All API keys are automatically excluded from git

## 🚀 Deployment

### Vercel (Recommended)

1. Connect your GitHub repository to Vercel
2. Add environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Netlify

1. Connect your GitHub repository to Netlify
2. Add environment variables in Netlify dashboard
3. Deploy automatically on push to main branch

### Manual Deployment

```bash
# Build for production
npm run build

# Deploy the dist/ folder to your hosting provider
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **OpenStreetMap** for map tiles
- **Adzuna** for job data API
- **Leaflet** for mapping library
- **React** for the frontend framework

## 📞 Support

If you have any questions or issues:

- Create an issue on GitHub
- Check the [FAQ](docs/FAQ.md)
- Review the [API Documentation](docs/API.md)

---

**Built with ❤️ for Mumbai's job seekers**
