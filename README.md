# CineStream - OTT Review Intelligence Platform

A full-stack Netflix-style OTT platform that displays movies, allows users to submit reviews, performs AI-powered sentiment analysis, and provides personalized recommendations.

![CineStream](https://images.pexels.com/photos/7991319/pexels-photo-7991319.jpeg)

## Features

- **Netflix-inspired Dark Theme**: Professional black and red color scheme
- **Hero Banner**: Dynamic hero section showcasing featured movies
- **Movie Catalog**: Browse movies by genre (Action, Sci-Fi, Drama, Crime)
- **Trending Section**: Discover what's popular
- **Movie Details**: Comprehensive movie information with reviews
- **Review System**: Submit reviews with star ratings
- **AI Sentiment Analysis**: Automatic sentiment classification (Positive/Neutral/Negative) using TextBlob
- **Personalized Recommendations**: Smart recommendations based on ratings and sentiment
- **Similar Movies**: Genre-based movie suggestions
- **Responsive Design**: Mobile-first design that works on all devices
- **Smooth Animations**: Polished UI with hover effects and transitions

## Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **React Router** for navigation
- **Axios** for API calls
- **Lucide React** for icons
- **Supabase** for database

### Backend
- **Python Flask** REST API
- **TextBlob** for NLP sentiment analysis
- **Supabase Python Client** for database access
- **Flask-CORS** for cross-origin requests

### Database
- **Supabase PostgreSQL** with Row Level Security
- Tables: movies, reviews

## Project Structure

```
.
├── backend/
│   ├── app.py              # Flask API server
│   ├── sentiment.py        # Sentiment analysis module
│   ├── recommender.py      # Recommendation engine
│   ├── requirements.txt    # Python dependencies
│   └── README.md           # Backend documentation
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── HeroBanner.tsx
│   │   ├── MovieCard.tsx
│   │   ├── MovieGrid.tsx
│   │   ├── ReviewForm.tsx
│   │   ├── ReviewList.tsx
│   │   └── LoadingSpinner.tsx
│   ├── pages/
│   │   ├── HomePage.tsx
│   │   ├── MovieDetailsPage.tsx
│   │   └── RecommendationsPage.tsx
│   ├── services/
│   │   └── api.ts          # API service layer
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── .env                     # Environment variables
└── README.md
```

## Installation & Setup

### Prerequisites

- Node.js 18+ and npm
- Python 3.9+
- pip

### Frontend Setup

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. Download TextBlob corpora:
```bash
python -m textblob.download_corpora
```

4. Copy the .env file from the project root:
```bash
cp ../.env .env
```

5. Start the Flask server:
```bash
python app.py
```

The backend will be available at `http://localhost:5000`

## Environment Variables

The project includes a `.env` file with Supabase credentials:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

These are automatically configured and ready to use.

## API Endpoints

### Movies
- `GET /api/movies` - Get all movies
- `GET /api/movies/<id>` - Get movie details with reviews
- `GET /api/movies/trending` - Get trending movies
- `GET /api/movies/<id>/similar` - Get similar movies

### Reviews
- `POST /api/reviews` - Submit a review
  ```json
  {
    "movieId": "uuid",
    "userName": "John Doe",
    "review": "Amazing movie!",
    "rating": 5
  }
  ```
  Response includes sentiment analysis result.

### Recommendations
- `GET /api/recommendations` - Get personalized recommendations

### Sentiment Analysis
- `POST /api/sentiment` - Analyze any text
  ```json
  {
    "text": "This is great!"
  }
  ```

## Usage

### Running the Full Application

1. Start the backend server:
```bash
cd backend
python app.py
```

2. In a new terminal, start the frontend:
```bash
npm run dev
```

3. Open your browser to `http://localhost:5173`

### Using the Application

1. **Browse Movies**: Explore the home page with trending and genre-categorized movies
2. **View Details**: Click on any movie to see details, reviews, and sentiment analysis
3. **Submit Reviews**: Write reviews with star ratings and see real-time sentiment analysis
4. **Get Recommendations**: Visit the "For You" page for personalized recommendations

## Database Schema

### Movies Table
- `id` (uuid, primary key)
- `title` (text)
- `description` (text)
- `poster_url` (text)
- `banner_url` (text)
- `genre` (text)
- `rating` (decimal)
- `release_year` (integer)
- `duration` (integer)
- `is_trending` (boolean)
- `created_at` (timestamp)

### Reviews Table
- `id` (uuid, primary key)
- `movie_id` (uuid, foreign key)
- `user_name` (text)
- `review_text` (text)
- `sentiment` (text: Positive/Neutral/Negative)
- `rating` (integer: 1-5)
- `created_at` (timestamp)

## Key Features Explained

### Sentiment Analysis
The application uses TextBlob to analyze the sentiment of user reviews. Each review is automatically classified as:
- **Positive**: Polarity > 0.1
- **Negative**: Polarity < -0.1
- **Neutral**: Polarity between -0.1 and 0.1

### Recommendation Algorithm
The recommendation system calculates a weighted score based on:
1. Base movie rating
2. Positive review count (adds bonus)
3. Negative review count (subtracts penalty)
4. Sorts movies by weighted score to provide personalized recommendations

### Similar Movies
Uses genre-based filtering to suggest movies similar to the one being viewed, sorted by rating.

## Building for Production

```bash
npm run build
```

The production build will be in the `dist/` directory.

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run typecheck` - Run TypeScript type checking

## Design Philosophy

- **Netflix-inspired UI**: Dark theme with red accents for a premium streaming experience
- **Performance First**: Optimized loading and smooth transitions
- **Mobile Responsive**: Works seamlessly on all screen sizes
- **User Experience**: Intuitive navigation and clear feedback
- **Clean Architecture**: Modular components and separation of concerns

## Future Enhancements

- User authentication and profiles
- Watchlist functionality
- Movie playback integration
- Advanced filtering and search
- Social features (follow users, share reviews)
- Multi-language support
- More sophisticated ML recommendations

## Troubleshooting

### Frontend Issues
- Clear browser cache if styles don't load
- Ensure all dependencies are installed: `npm install`
- Check that the dev server is running on port 5173

### Backend Issues
- Ensure Python dependencies are installed: `pip install -r requirements.txt`
- Download TextBlob corpora if sentiment analysis fails
- Verify .env file exists in backend directory
- Check that Flask server is running on port 5000

### Database Issues
- Verify Supabase credentials in .env file
- Check database connection in Supabase dashboard
- Ensure tables are created with proper RLS policies

## License

This project is open source and available for educational purposes.

## Credits

- Stock photos from [Pexels](https://www.pexels.com)
- Icons from [Lucide](https://lucide.dev)
- Built with React, Flask, Supabase, and love

---

**Built with React, TypeScript, Flask, and Supabase**

For questions or issues, please open a GitHub issue.
"# ott-review-" 
