# Spotify AI Recommender

A web app that connects to your Spotify account and lets you chat with an AI about your music taste. It looks at what you actually listen to and gives you song recommendations, playlists, and answers based on your real listening history.

## What it does

1. You log in with your Spotify account.
2. The app pulls your listening data from Spotify:
   - Your last 50 played songs
   - Your top 10 tracks and top 10 artists from the last 6 months
   - Songs you've played more than once recently ("On Repeat")
3. It uses an AI model to figure out your top 5 genres, since Spotify's genre data is missing for a lot of artists.
4. You get a chat page with your music profile on the side and a chat box in the middle.
5. You ask things like "Recommend me songs" or "Make me a workout playlist," and the AI answers using your Spotify data, with a short reason for each song.

## Features

- Spotify login using OAuth
- Sidebar with your top artists, genres, recently played songs, and songs on repeat
- Chat with an AI that knows your listening history
- Quick-start buttons: "Recommend me songs," "What genre am I into?," "Make me a workout playlist," "Songs similar to my top tracks," and "What should I listen to tonight?"
- Recommendations come with a one-line reason tied to your own listening
- Log out button that clears your session

## Tech stack

- **Backend:** Python, Flask, Flask-Session
- **Spotify API:** Spotipy (Spotify Web API with OAuth)
- **AI:** Groq API running Llama 3.3 70B
- **Frontend:** HTML, CSS, JavaScript (Jinja templates)
- **Other:** python-dotenv for keys, Gunicorn for running in production

## How it works

```
Log in with Spotify  ->  App pulls your listening data  ->  AI figures out your genres
        ->  Data is saved in your session  ->  You chat  ->  AI answers using your data
```

| File | What it does |
|---|---|
| `app.py` | The Flask app. Handles login, the Spotify callback, the chat page, the `/ask` endpoint, and logout. |
| `spotify.py` | Pulls your recent tracks, top tracks, top artists, and repeat songs from Spotify, then puts it all together. |
| `groq_client.py` | Talks to the Groq AI. One function figures out your top genres. The other answers your chat messages using your Spotify data. |
| `templates/index.html` | The home page with the "Log in with Spotify" button. |
| `templates/chat.html` | The chat page with your music sidebar and chat box. |

### Routes

| Route | What it does |
|---|---|
| `/` | Home page |
| `/login` | Sends you to Spotify to log in |
| `/callback` | Spotify sends you back here. The app gets your data and opens the chat. |
| `/chat` | Chat page (only works if you're logged in) |
| `/ask` | POST. Sends your message to the AI and returns the answer as JSON |
| `/logout` | Clears your session and goes back home |

## Setup

### 1. Get your keys

- **Spotify:** Create an app at the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard). Copy the Client ID and Client Secret, and add `http://127.0.0.1:5000/callback` as a Redirect URI.
- **Groq:** Get a free API key at [console.groq.com](https://console.groq.com).

### 2. Clone the repo and install

```bash
git clone https://github.com/Ifabato/Spotify-AI-Recommender.git
cd Spotify-AI-Recommender
pip install -r requirements.txt
```

### 3. Add a `.env` file

Create a file called `.env` in the main folder:

```
SPOTIFY_CLIENT_ID=your_spotify_client_id
SPOTIFY_CLIENT_SECRET=your_spotify_client_secret
SPOTIFY_REDIRECT_URI=http://127.0.0.1:5000/callback
GROQ_API_KEY=your_groq_api_key
```

Don't upload your `.env` file to GitHub.

### 4. Run it

```bash
python app.py
```

Then open `http://127.0.0.1:5000` in your browser and log in with Spotify.

## Spotify permissions used

- `user-read-recently-played`: your recently played songs
- `user-top-read`: your top tracks and artists
- `playlist-read-private`: your private playlists

## Notes

- Your Spotify data is pulled once when you log in and saved in your session, so the chat stays fast.
- The app only reads your data. It doesn't change your playlists or your account.
