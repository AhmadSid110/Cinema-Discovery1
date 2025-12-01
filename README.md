# CineMind AI — Tailwind Version

This version uses Tailwind for styling. The main logic is inside `src/App.tsx`.

## Install
```
npm install
```

## Dev
```
npm run dev
```

## Build
```
npm run build
```

## Build Android APK (Capacitor)
```
npx cap init cinemind-ai com.yourdomain.cinemind --web-dir=dist
npx cap add android
npx cap sync android
npx cap open android
```

Keys are stored locally in localStorage. If your LLM provider blocks client-side requests with CORS, you may need a lightweight proxy.
