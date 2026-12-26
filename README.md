# SentimentSense: web app

The React front end of SentimentSense, which reads the mood of text, comments, photos, videos and a live webcam. This repository is the interface. The models run in the [SentimentSense API](https://github.com/mohsinakh/SentimentSenseApiMain).

**[Live demo](https://sentiment-sense.netlify.app)**

![The six SentimentSense services](docs/home.png)

## What you can analyze

| Tool | You give it | You get | Sign-in |
|---|---|---|---|
| Text | A sentence or paragraph | Its sentiment | Yes |
| YouTube | A video link | The sentiment of its comments, with a chart | Yes |
| Reddit | A post link | The sentiment of its comments, with a chart | Yes |
| Image | A photo | The emotions found in it | No |
| Video | A video file | A processed copy to download | No |
| Webcam | Your camera | Emotions, live | No |

You can sign up with a Gmail address or with Google sign-in. A profile page keeps your past analyses.

Photos, videos and webcam frames are sent to the API for analysis. They are not processed in your browser.

## Run it locally

You need Node.js and a running copy of the [API](https://github.com/mohsinakh/SentimentSenseApiMain).

```bash
git clone https://github.com/mohsinakh/sentimentSenseFrontend.git
cd sentimentSenseFrontend
npm install --legacy-peer-deps
echo "REACT_APP_HOST=http://localhost:8000" > .env
npm start          # http://localhost:3000
```

`REACT_APP_HOST` is the address of the API, without a slash at the end. It is read when the app starts or is built, so restart after changing it. The webcam address is worked out from it: `http` becomes `ws`, and `https` becomes `wss`.

To use Google sign-in on your own copy, replace the client ID in `src/index.js` with your own.

## How it talks to the API

| Feature | Request |
|---|---|
| Text | `POST /sentiment/analyze-sentiment` |
| Past analyses | `/sentiment/analysis-history` |
| YouTube and Reddit | `POST /youtube/fetch-comments`, `POST /reddit/fetch-comments` |
| Image and video | `POST /emotion/detect-from-image/`, `POST /emotion/detect-from-video/` |
| Webcam | WebSocket `/emotion/detection/`, up to 10 JPEG frames a second |
| Accounts | `/auth/...` |

Signed-in requests carry a token, which is kept in `localStorage`. The app signs you out after 400 minutes.

## Project layout

```text
src/
  App.js         routes, each page loaded when it is needed
  context/       sign-in state and pop-up messages
  pages/         one file per page, with styles in pages/css/
  data/          text for the blog, docs and FAQ pages
public/          icons and Netlify redirects
```

Built with React 18, React Router 6 and Chart.js on Create React App, and hosted on Netlify.

## Build

```bash
npm run build      # writes build/
```

The only automated test is the Create React App placeholder, which looks for text this app does not contain.

---

[Mohsin Abbas](https://github.com/mohsinakh) · [Portfolio](https://mohsinkhan.online) · [LinkedIn](https://www.linkedin.com/in/mohsin-abbas-7252b126b)
