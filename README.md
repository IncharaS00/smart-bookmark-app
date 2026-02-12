Smart Bookmark App

A secure, real-time bookmark management web application built using Next.js, Supabase, and Tailwind CSS.

This project was developed as part of the Abstrabit Fullstack Micro-Challenge to demonstrate practical full-stack engineering skills including authentication, database security, real-time updates, and production deployment.

Live Demo

Deployed on Vercel:
https://smart-bookmark-app-bice.vercel.app

Core Features

Google Authentication
Users sign in securely using Google OAuth powered by Supabase Auth.
No manual password handling or credential storage is required.

Private User Data
Each bookmark is strictly associated with the authenticated user.
Row Level Security (RLS) policies ensure complete isolation between users.

Bookmark Management
Users can add bookmarks with a title and URL, and delete only the bookmarks they own.
The interface is responsive, minimal, and built with Tailwind CSS.

Real-Time Synchronization
Changes to bookmarks are reflected instantly across multiple browser tabs using Supabase Realtime subscriptions.
No manual refresh is required.

Production Deployment
The application is deployed on Vercel with properly configured environment variables, making it ready for real-world usage.

Technology Stack

Frontend built with Next.js (App Router), React, and Tailwind CSS.
Backend services powered by Supabase, including authentication, PostgreSQL database, realtime subscriptions, and Row Level Security.
Deployment handled via Vercel, with source control managed on GitHub.

Database Design

The application uses a single table named bookmarks containing:

A UUID primary key

Bookmark title and URL

User identifier linked to Supabase authentication

Automatic creation timestamp

Row Level Security policies restrict read, insert, and delete operations strictly to the owning user.

Running Locally

Clone the repository and install dependencies:

git clone https://github.com/IncharaS00/smart-bookmark-app.git
cd smart-bookmark-app
npm install
npm run dev


Create a .env.local file with:

NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key


Then open:

http://localhost:3000

Challenges and Solutions

Row Level Security blocking database operations
Resolved by implementing precise INSERT, SELECT, and DELETE policies using auth.uid().

Real-time updates not syncing across tabs
Solved by subscribing to Supabase realtime postgres_changes and refreshing state on events.

Deployment configuration mismatch
Fixed by adding Supabase environment variables inside Vercel project settings.

Project Structure Overview

app/page.tsx contains the main UI and realtime logic

app/layout.tsx defines the root layout

lib/supabaseClient.ts configures the Supabase connection

Micro-Challenge Completion Status

All required features — authentication, private data handling, bookmark CRUD operations, realtime synchronization, and Vercel deployment — have been successfully implemented.

Author

Inchara S
GitHub: https://github.com/IncharaS00
