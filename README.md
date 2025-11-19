# Tech Glossary Blog

A modern blog platform for code tutorials and technical articles built with Sanity CMS and Next.js.

## Project Structure

- `apps/studio` - Sanity Studio (CMS) - runs on http://localhost:3333
- `apps/web` - Next.js frontend - runs on http://localhost:3000

## Getting Started

1. **Install dependencies:**
```bash
pnpm install
```

2. **Start both applications:**
```bash
pnpm dev
```

This will start:
- Sanity Studio at http://localhost:3333
- Next.js frontend at http://localhost:3000

## First Steps

1. **Open Sanity Studio** (http://localhost:3333)
   - Create an author profile
   - Add some categories (e.g., "JavaScript", "React", "Tutorial")
   - Write your first blog post

2. **View your blog** (http://localhost:3000)
   - See your content appear on the frontend
   - Test the responsive design

## Features

### Sanity Studio (CMS)
- Rich text editor with code syntax highlighting
- Image management with alt text
- Author profiles with social links
- Category system with custom colors
- Series for multi-part tutorials
- SEO optimization fields

### Next.js Frontend
- Modern App Router architecture
- Responsive Tailwind CSS design
- Code syntax highlighting with copy-to-clipboard
- Image optimization
- SEO-ready pages
- Fast static generation

## Tech Stack

- **CMS**: Sanity.io v4
- **Frontend**: Next.js 16+ with App Router
- **Styling**: Tailwind CSS v4
- **Package Manager**: pnpm
- **Monorepo**: Turborepo

## Project ID

Your Sanity project ID is: `czq3a9vt`

## Environment Variables

The environment variables are already configured:
- `NEXT_PUBLIC_SANITY_PROJECT_ID=czq3a9vt`
- `NEXT_PUBLIC_SANITY_DATASET=production`