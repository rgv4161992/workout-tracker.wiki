# Tech Stack

## Frontend
- **HTML5** - Structure
- **CSS3** - Styling (custom, no framework)
- **Vanilla JavaScript** - Logic and interactivity
- **Chart.js 4.4.0** - Data visualization

**Why no framework?**
- Simplicity - no build tools needed
- Fast to develop
- Easy to understand and modify
- No framework lock-in

## Backend
- **Supabase** - Backend-as-a-Service
  - PostgreSQL database
  - Row Level Security for data isolation
  - Built-in authentication
  - Real-time subscriptions (not used yet)
  
## Database
- **PostgreSQL** (via Supabase)
- 4 tables: users (managed by Supabase), exercises, workout_sessions, sets, daily_checkins

## Hosting & Deployment
- **Vercel** - Serverless hosting
  - Auto-deploys on GitHub push
  - CDN distribution
  - Free tier

## Development
- **VS Code** - Code editor
- **GitHub** - Version control
- **Safari DevTools** - Debugging

## Architecture

**Client-side SPA:**
- All logic runs in the browser
- Direct database queries via Supabase JS SDK
- No custom backend server needed
- Stateless (pulls fresh data on each page load)

**Authentication Flow:**
- Supabase Auth handles signup/signin
- JWT tokens stored in browser
- Row Level Security ensures data privacy

**Data Flow:**
1. User interacts with UI
2. JavaScript calls Supabase SDK
3. SDK makes authenticated API call to Supabase
4. PostgreSQL returns data
5. JavaScript updates DOM

## Security
- **Row Level Security (RLS)** - Users can only see their own data
- **HTTPS** - All traffic encrypted
- **JWT Auth** - Secure token-based authentication
- **Public anon key** - Safe to expose (RLS protects data)