# ACME Dashboard - FullStack

Live Demo: https://acme-dashboard-full-stack.vercel.app/dashboard

A full-stack dashboard application built with Next.js, PostgreSQL, and NextAuth/Auth.js following the official Next.js Dashboard tutorial.

## Features

-User authentication
-Dashboard overview
-Invoice management
-Create, update and delete invoices
-Search and pagination
-PostgreSQL database integration
-Form validation using Zod
-Server Actions

## Tech

-Next.js 16
-React
-TypeScript
-PostgreSQL
-Auth.js / NextAuth
-Tailwind CSS
-Zod

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

## Challenges and Solutions

During development, several compatibility issues were encountered due to differences between the tutorial environment and the local development setup.

## Windows ARM64 and bcrypt

The tutorial uses the 'bcrypt' package for password hashing. Installation failed on the Windows ARM64 environment used for this project.

Solution:
-Replaced 'bcrypt' with 'bcryptjs'
-Updated authentication and database seed scripts accordingly

## Next.js Version Differences

The tutorial was originally written for an older version of Next.js, while this project was developed using Next.js 16.

Issues encountered:
-Changes in routing behaviour
-Cache Components enabled by default
-New prerendering requirements
-Differences in Zod validation examples

Solutions:
-Updated application code where required
-Adapted Zod validation to the installed version
-Disabled incompatible Cache Components settings in `next.config.ts`
-Adjusted tutorial examples to work with newer framework features

## Use of AI Tools

Microsoft Copilot was used during development as a learning and troubleshooting assistant.

Areas where Copilot was used:

-Understanding Next.js concepts and project structure
-Troubleshootin installation and dependency issues
-Debugging build and deployment errors
-Reviewing code changes and implementation approaches
-Improving project documentation

All implementation, testing, debugging, and final code integration decisions were reviewed and performed by the developer, aka me.

## Lessons Learned

This project provided practical experience with:

-Next.js App Router
-Server Components and Server Actions
-Authentication with Auth.js
-PostgreSQL integration
-Form validation using Zod
-Debugging build and deployment issues
-Adapting tutorial code for newer framework versions

## Learn More about Next.js

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
