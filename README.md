# 🌿 Plant Disease Detection

A React web app where you upload a photo of a plant leaf and get a disease prediction back, with a confidence value and severity details.

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![React](https://img.shields.io/badge/frontend-React-61DAFB?logo=react&logoColor=white)
![Express](https://img.shields.io/badge/server-Express-000000?logo=express&logoColor=white)

> 📸 **Screenshots coming soon.** Add images to a `docs/` folder and link them here, for example `![Detect page](docs/detect.png)`.

---

## ✨ What it does

- **Upload or drag and drop** a plant image (image files only) and see a live preview.
- **Send it for analysis** to a prediction backend and show the result: disease, confidence and a severity section.
- **Clear error messages** if the image is invalid or the backend is not running.
- **Contact form** that saves messages through the Express server.

## 🗺️ Pages

| Route | Page |
|-------|------|
| `/` | Home: hero section, feature cards, link to get started |
| `/detect` | Detect Disease: image upload and prediction result |
| `/about` | About: mission, vision, key features, team |
| `/contact` | Contact form |
| `/getstarted` | Get started page (navigation bar hidden) |

## 🏗️ How it fits together

```
React app (src/)  ──POST /predict (image)──▶  Prediction backend, http://localhost:5000
React app (src/)  ──POST /save-contact────▶  Express server (server.js), port 5000
```

- **Frontend (`src/`)**: React with React Router and Bootstrap navbar classes. `DetectDisease.js` posts the image as form data to `http://localhost:5000/predict`.
- **Server (`server.js`)**: Express with CORS and JSON body parsing. It serves the production `build/` folder and exposes `POST /save-contact`, which appends the name, email and message to `contact-info.txt`.
- **Prediction backend**: the `/predict` endpoint is **not part of this repository**. The detect page expects it to accept an `image` field and return JSON with the result.

## 📁 Project structure

```
plant-final/
├── src/                 # React components and styles (Home, Detect, About, Contact, GetStarted)
│   ├── assets/          # Images used by the pages
│   └── styles/          # Shared CSS and variables
├── server.js            # Express server: static build + contact form endpoint
├── index.html           # HTML template
├── manifest.json        # Web app manifest
└── contact-info.txt     # Saved contact form submissions
```

## 🚀 Running locally

> ⚠️ **Heads up:** the `package.json` currently in this repo is a copy of the `babel-jest` package file, not an app manifest. Until it is replaced with the app's own `package.json`, `npm start` and `npm run build` will not work as expected.

Once the app's own `package.json` is in place:

```bash
npm install
npm start          # React dev server
node server.js     # Express server on http://localhost:5000
```

Then start your prediction backend so `/predict` is reachable on `http://localhost:5000`.

## 👥 Team

Pranjali Patil, Vaishnavi Borse, Yuvraj Rajure, Hardik Sonawane, Maithili Pawar and Pratiksha Sonawane (as listed on the app's About page).

## 🔒 Note on contact data

`contact-info.txt` is committed to the repo and contains real names and email addresses from contact form submissions. Consider removing it from the repo and adding it to `.gitignore`.

## 📄 License

See the [LICENSE](LICENSE) file.
