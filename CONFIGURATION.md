# Frontend configuration

Use Node.js 22 and npm. Run the [MentorEdu backend](https://github.com/thuminhnt/MentorEdu/blob/master/CONFIGURATION.md), then install the frontend dependencies and start Vite.

```bash
npm ci
npm run dev
```

The development site defaults to `http://localhost:5173`. To override the API address locally, add a `.env.local` file:

```dotenv
VITE_API_BASE_URL=https://localhost:7082
```

Set this URL to the API origin for a deployed build. Vite's `VITE_*` variables are visible in the browser, so store payment and AI credentials on the backend.

```bash
npm run build
```

Vite writes the production build to `dist/`. Configure the frontend host to serve the app for React Router paths, including `/payment/callback`.
