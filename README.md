# TutorConnect

A web platform that connects teachers and students in one place. Students find verified tutors by subject, location, price and rating, then book sessions online or at home. Tutors sign up, get approved by an admin, and manage their own schedule.

## Features
- **Three roles:** student, tutor and admin, each with its own dashboard
- **Tutor types:** home tutors and online tutors, with separate sign-up flows
- **Find tutors:** browse and filter tutors, with a map view of tutor locations
- **Booking:** pick a tutor and schedule a session from the booking page
- **Admin approval:** tutor profiles are reviewed and approved by an admin before they are listed
- **Sign-up with OTP verification** and role-based access
- **Chatbot** to help visitors get around the site
- **Info pages:** how it works, pricing, terms, privacy and refund policy

## Tech stack
- React 18, TypeScript, Vite
- Tailwind CSS and shadcn/ui (Radix UI)
- Supabase (database, auth and migrations in `supabase/`)
- React Router, React Query, React Hook Form with Zod validation
- Leaflet / React-Leaflet for maps

## Project structure
```
src/
  components/   Navbar, TutorList, BookingPlanner, ChatBot, Map, Footer
  pages/        Index, FindTutors, BecomeTutor, HowItWorks, Pricing, BookingPage
  pages/auth/   Student, home tutor and online tutor sign-up, login, admin login
  pages/dashboards/  Student, tutor and admin dashboards
  contexts/     Auth context
  integrations/supabase/  Supabase client and types
supabase/       Config and SQL migrations
```

## Run locally
Requires Node.js 18+ and npm.

```sh
git clone https://github.com/loke2006/Tutorconnect.git
cd Tutorconnect
npm install
npm run dev
```

Create a `.env` file with your own Supabase project values:

```
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_PROJECT_ID=
```

## Scripts
- `npm run dev` start the dev server
- `npm run build` production build
- `npm run lint` run ESLint

## Author
Lokesh Nalla. [LinkedIn](https://www.linkedin.com/in/lokeshnalla/) | [GitHub](https://github.com/loke2006)
