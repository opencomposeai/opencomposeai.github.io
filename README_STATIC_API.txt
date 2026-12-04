COMPOSE1 HALL OF CONFUSION — STATIC JSON API

This package is static-hosting friendly (GitHub Pages, Netlify, Cloudflare Pages, etc.).
There is no Python server and no backend to run. Upload the contents of this folder
to the root of your static site.

ENDPOINTS (replace BASE_URL with your deployed site URL)

  GET BASE_URL/api/answers.json       All 96 question/answer pairs
  GET BASE_URL/api/count.json         {"count": 96}
  GET BASE_URL/api/random.json        A fixed sample (static files cannot randomize per request)
  GET BASE_URL/api/answers/1.json     One entry by numeric ID (1 through 96)

CURL EXAMPLES

All answers:
  curl -s https://YOUR-SITE.example/api/answers.json

Count:
  curl -s https://YOUR-SITE.example/api/count.json

One random answer (requires jq and shuf on your machine):
  curl -s https://YOUR-SITE.example/api/answers.json | jq -c '.[]' | shuf -n 1

Only the answer text, randomly selected:
  curl -s https://YOUR-SITE.example/api/answers.json | jq -r '.[].answer' | shuf -n 1

One specific answer by ID:
  curl -s https://YOUR-SITE.example/api/answers/3.json

IMPORTANT LIMITATION

A static host serves files exactly as uploaded. It cannot generate a different random
response for each request. The random selection above happens on the computer running
curl, not on the server. For true GET /api/random behavior, use a serverless function
(e.g. a Cloudflare Worker) or a small backend.

The included HTML Hall of Confusion remains available at:
  /hallofconfusion.html

The chat demo is at /chat.html and the homepage at /.
