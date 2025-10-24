# Supabase Authentication Flow

A Next.js application with Supabase authentication including login, signup, and protected routes.

## Features

- Email/password authentication with Supabase
- Login page
- Signup page
- Protected dashboard route
- Automatic redirects based on authentication state
- Modern UI with Tailwind CSS

## Setup Instructions

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up your Supabase project:
   - Go to [https://supabase.com](https://supabase.com)
   - Create a new project
   - Go to Settings > API
   - Copy your project URL and anon key

4. Create a `.env.local` file in the root directory and add your Supabase credentials:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

5. Run the development server:
   ```bash
   npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

- `/app/page.tsx` - Home page with automatic redirects
- `/app/login/page.tsx` - Login page
- `/app/signup/page.tsx` - Signup page
- `/app/dashboard/page.tsx` - Protected dashboard page
- `/contexts/AuthContext.tsx` - Authentication context provider
- `/lib/supabase.ts` - Supabase client configuration

## Authentication Flow

1. Users land on the home page and are redirected to login if not authenticated
2. New users can sign up via the signup page
3. Existing users can log in via the login page
4. Authenticated users are redirected to the dashboard
5. Users can sign out from the dashboard

## Technologies Used

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS
- Supabase
