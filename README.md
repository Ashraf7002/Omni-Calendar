# Omni-Calendar

Omni-Calendar is a full-stack web application for calendar management, habit tracking, and time organization. It features user authentication (signup/login with JWT), a responsive calendar interface, weather integration, and backend APIs for data persistence. The app includes a landing page, login/signup forms, and a main calendar view.

## Technologies Used

- **Frontend**: React (with TypeScript), Vite, Tailwind CSS, shadcn/ui components, React Router, Lucide React icons
- **Backend**: Node.js, Express.js, JWT for authentication, bcrypt for password hashing, in-memory user storage (easily extendable to MongoDB or Supabase)
- **Database**: In-memory (for development); configured for Supabase integration (see `supabase/config.toml`)
- **Other**: dotenv for environment variables, CORS for API access, date-fns for date handling, Recharts for charts

## Local Setup and Running

### Prerequisites
- Node.js (v18 or higher)
- npm (or yarn/pnpm)
- Git (for cloning/uploading)

### Steps
1. **Clone the Repository** (or upload to GitHub as per instructions below):
   ```
   git clone https://github.com/YOUR_USERNAME/omni-calendar.git
   cd omni-calendar
   ```

2. **Install Dependencies**:
   ```
   npm install
   ```
   This installs all frontend and backend dependencies.

3. **Set Up Environment Variables**:
   Create a `.env` file in the root directory (do not commit it to GitHub):
   ```
   JWT_SECRET=your_super_secret_jwt_key_here  # Generate a strong key: openssl rand -hex 32
   PORT=5000
   NODE_ENV=development
   ```
   - For Supabase (if using): Add `SUPABASE_URL` and `SUPABASE_ANON_KEY` from your Supabase project dashboard.
   - **Important**: `.env` is ignored by `.gitignore` for security.

4. **Run the Backend Server**:
   ```
   npm start
   ```
   - Starts on `http://localhost:5000`
   - Test APIs with curl or Postman:
     - Signup: `POST /api/signup` with JSON body `{ "name": "User", "email": "user@example.com", "password": "pass123" }`
     - Login: `POST /api/login` with JSON body `{ "email": "user@example.com", "password": "pass123" }`
     - Protected: `GET /api/calendar` with header `Authorization: Bearer <token>`

5. **Run the Frontend Development Server** (in a new terminal):
   ```
   npm run dev
   ```
   - Starts on `http://localhost:5173` (default Vite port; check terminal for exact port)
   - Open in browser: Access landing page, navigate to /login or /signup, and test calendar at /calendar (after login).

6. **Build for Production**:
   - Frontend: `npm run build` (outputs static files to `dist/`)
   - Backend: No separate build; run `npm start` in production environment.

7. **Lint and Preview**:
   - Lint: `npm run lint`
   - Preview build: `npm run preview`

## Uploading to GitHub

1. **Initialize Git** (if not already a repo):
   ```
   git init
   git add .
   git commit -m "Initial commit: Omni-Calendar full-stack app"
   ```

2. **Create a New Repository on GitHub**:
   - Go to [github.com](https://github.com) and sign in.
   - Click "New repository" > Name it "omni-calendar" (or your choice).
   - Make it public/private as needed; do not initialize with README (since we have one).
   - Click "Create repository".

3. **Connect and Push**:
   ```
   git remote add origin https://github.com/YOUR_USERNAME/omni-calendar.git
   git branch -M main
   git push -u origin main
   ```
   - Replace `YOUR_USERNAME` with your GitHub username.
   - If prompted, authenticate with your GitHub credentials or personal access token.

4. **Verify Upload**:
   - Refresh your GitHub repo page; all files (except ignored ones like node_modules, .env) should appear.
   - Edit files directly on GitHub if needed (click pencil icon).

**Tips**:
- Ensure `.gitignore` excludes sensitive files (node_modules, .env, bun.lockb).
- Use GitHub Desktop or VS Code's Git integration for easier management.
- For branches: Create feature branches with `git checkout -b feature-name` before major changes.

## Deployment

The app is full-stack, so deploy frontend and backend separately for simplicity. Use free tiers where possible.

### Option 1: Vercel (Recommended for Frontend + Serverless Backend)
- **Frontend** (Static Hosting):
  1. Install Vercel CLI: `npm i -g vercel`
  2. Run `vercel` in the project root > Follow prompts (link to GitHub repo for auto-deploys).
  3. Vercel auto-detects Vite; build command: `npm run build`, output: `dist`.
  4. Deployed URL: e.g., `https://omni-calendar.vercel.app`

- **Backend** (Serverless Functions):
  1. Restructure server.js into `/api` folder for Vercel functions (or use Render/Heroku for full Express).
  2. Add `vercel.json`:
     ```
     {
       "functions": {
         "api/**/*.js": { "runtime": "nodejs18.x" }
       },
       "rewrites": [{ "source": "/api/(.*)", "destination": "/api/$1" }]
     }
     ```
  3. Deploy: `vercel --prod`
  - Update frontend API calls to use the deployed backend URL.

### Option 2: Render (Free for Backend + Static Frontend)
- **Backend**:
  1. Go to [render.com](https://render.com) > New > Web Service > Connect GitHub repo.
  2. Build Command: `npm install`
  3. Start Command: `npm start`
  4. Add Environment Variables (JWT_SECRET, etc.) in Render dashboard.
  5. Deployed URL: e.g., `https://omni-calendar-backend.onrender.com`

- **Frontend**:
  1. New > Static Site > Connect repo.
  2. Build Command: `npm install && npm run build`
  3. Publish Directory: `dist`
  4. Update API base URL in frontend code (e.g., in `src/integrations/client.ts` or axios config) to point to backend URL.
  5. Deployed URL: e.g., `https://omni-calendar-frontend.onrender.com`

### Option 3: Netlify (Frontend Only) + Heroku (Backend)
- Similar to above; Netlify for static frontend, Heroku for Express backend.
- Heroku: `heroku create`, `git push heroku main`, add env vars via dashboard.

### Post-Deployment Notes
- **Supabase Integration**: If using Supabase for DB/auth, update `src/integrations/client.ts` with your project keys and deploy.
- **CORS**: Update server.js CORS origins to include deployed frontend URL (e.g., `cors({ origin: 'https://your-frontend.vercel.app' })`).
- **Environment Vars**: Always set JWT_SECRET and other secrets in deployment dashboards.
- **Auto-Deploys**: Connect GitHub repo to Vercel/Render for automatic updates on push.
- **Custom Domain**: Add via platform settings (e.g., Vercel DNS).

## Troubleshooting
- **Port Conflicts**: Change PORT in .env if 5000/5173 is busy.
- **Import Errors**: Ensure shadcn/ui components are installed (`npx shadcn@latest add <component>`).
- **API Not Connecting**: Check console for CORS errors; verify backend URL in frontend.
- **Build Fails**: Run `npm run lint` to fix issues; check dependencies.
- **Supabase**: Run `npx supabase init` and `npx supabase start` for local DB dev.

## Contributing
- Fork the repo, create a branch, make changes, and submit a PR.
- Follow TypeScript and ESLint rules.

## License
MIT License - feel free to use and modify.

For issues or questions, open a GitHub issue.
