# Google Play Store API

A simple Node.js API for fetching Google Play Store app reviews using `google-play-scraper`.

## Features

- Fetch latest reviews for any Android app by package name
- Exposes a lightweight REST endpoint
- Works as a Vercel serverless function or local Express app

## Installation

```bash
npm install
```

## Usage

Start the app locally:

```bash
npm start
```

Open your browser or use a tool like `curl` to request reviews:

```bash
curl "http://localhost:3000/api/reviews?appId=com.whatsapp"
```

## Endpoints

- `GET /` - health check endpoint
- `GET /api/reviews?appId=<package_name>` - fetches latest reviews for the provided Google Play app package ID

## Example

Request:

```bash
GET /api/reviews?appId=com.whatsapp
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "id": "...",
      "userName": "...",
      "score": 5,
      "text": "...",
      "date": "..."
    }
  ]
}
```

## Notes

- The project uses `google-play-scraper` to fetch review data from Google Play
- `node_modules` is excluded from version control
- The app exports the Express application for Vercel serverless deployment

## Repository

https://github.com/AbdurRahmanDotTop/Google-Play-Store-API
