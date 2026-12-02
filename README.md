# Last.fm Comparator

> [!WARNING]
> **Project Discontinued:** Due to changes in Last.fm's API policy requiring a paid tier, the live website has been taken down and this project no longer works out of the box.

Discover your "unusual favourites" for any artist by comparing scrobble histories.

## Features

- **Community Comparison** – Compare your personal play counts against the community's unique listener rankings to find tracks you love more (or less) than average.
- **User-to-User Comparison** – Compare your scrobble history directly with another Last.fm user to see where your tastes differ.

### Community Comparison
![Community comparison](screenshots/user_to_community_comp.png)

### User-to-User Comparison
![User-to-user comparison](screenshots/user_to_user_comp.png)

## Running Locally

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Start the server**
   ```bash
   npm start
   ```
   Or with auto-reload:
   ```bash
   npm run dev
   ```

3. **Open** `http://localhost:3000`

Because of Last.fm's API policy changes, the bundled API key will no longer work without a paid Last.fm API plan. If you have your own qualifying API key, you can supply it by copying `.env.example` to `.env` and adding your key from [last.fm/api](https://www.last.fm/api/account/create).

## Caching Scrobbles (Optional)

When developing locally, you can pre-cache a user's scrobbles to skip slow API fetches:

```bash
node scripts/cache-scrobbles.js <username>
```

This downloads all scrobbles for the given user and saves them to `public/cache/<username>.json`. The app automatically loads cached data when running on localhost, making repeated artist comparisons instantaneous.