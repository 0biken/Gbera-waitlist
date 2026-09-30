# Gbera Waitlist Project

This repository contains the Gbera pre-launch waitlist landing page, along with the project's Product Requirements Document (PRD) and Brand Guide.

## Project Structure

- **`gbera-waitlist-app/`**: The Next.js 16 (App Router) + Supabase web application for the waitlist.
- **`Gbera — Product Requirements Document.html`**: The full list of requirements, features, and open questions to ratify with stakeholders.
- **`Gbera — Brand Guide.html`**: The brand guide containing design principles, color palettes, and typography for Gbera.

## Waitlist Application

The waitlist landing page is built with:
- **Next.js 16 (App Router, TypeScript)**
- **Supabase (Postgres)** for the database
- **Vanilla CSS Modules** for styling
- **Space Grotesk + Inter** for typography

For detailed setup instructions, environment variables configuration, and database schema setup, please refer to the [Waitlist App README](gbera-waitlist-app/README.md).

### Quick Start

To run the waitlist application locally:

```bash
cd gbera-waitlist-app
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Deployment

The application is optimized for deployment on Vercel. See the app README for deployment instructions.
