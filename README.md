# Haris Awan | Personal Portfolio

The personal portfolio of Muhammad Haris Awan, a Full-Stack AI Engineer based in Karachi, Pakistan. The site presents selected projects, professional experience, certifications, technical skills, and a direct contact form.

**Live site:** [harisawan.vercel.app](https://harisawan.vercel.app)

## Features

- Responsive portfolio pages with light and dark themes.
- Project gallery with category filters, project details, and demo links.
- Certification gallery with image and PDF previews.
- About page with profile, experience, skills, and technology stack.
- Contact form that delivers messages through Gmail using Nodemailer.
- Downloadable CV, optimized images, local fonts, and Font Awesome icons.
- Page metadata, Open Graph and Twitter cards, sitemap, robots file, and Vercel Web Analytics.

## Pages and Routes

| Route | Description |
| --- | --- |
| `/` | Introduction, selected work, services, and contact links |
| `/about` | Profile, experience, skills, and technology stack |
| `/projects` | Filterable project portfolio and project details |
| `/certifications` | Certification gallery and document previews |
| `/contact` | Contact form and social links |
| `POST /api/contact` | Validates and emails contact form submissions |
| `/sitemap.xml` | Generated sitemap |
| `/robots.txt` | Search crawler rules |

## Technology

- [Next.js 15](https://nextjs.org/) App Router and React 19
- TypeScript and Tailwind CSS
- Next.js Image and local font optimization
- Font Awesome, React Icons, and styled-components
- React PDF / PDF.js for certificate previews
- Nodemailer with Gmail SMTP for contact form delivery
- Vercel Web Analytics

## Run Locally

### Requirements

- Node.js 18.18 or later
- npm

### Install and start

```bash
git clone <repository-url>
cd <repository-directory>
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in a browser. The development server uses Next.js with Turbopack.

### Contact form configuration

The contact API requires a Gmail account and a Google App Password. Create a `.env.local` file in the project root:

```dotenv
GMAIL_USER=your-address@gmail.com
GMAIL_APP_PASSWORD=your-google-app-password
```

The configured Gmail address receives submissions; the visitor's address is set as the reply-to address. Do not commit `.env.local` or share the app password. Restart the development server after changing environment variables. Without these values, the site still runs, but contact submissions return a configuration error.

## Useful Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run lint` | Run the configured Next.js lint command |
| `npm run build` | Create an optimized production build |
| `npm start` | Serve the production build locally |

To test a production build locally:

```bash
npm run build
npm start
```

## Updating Portfolio Content

- Home page content and featured projects: `app/page.tsx`
- Project descriptions, categories, links, and tags: `app/projects/page.tsx`
- Profile, experience, skills, and technology stack: `app/about/page.tsx`
- Certification entries: `app/certifications/page.tsx`
- Contact email delivery: `app/api/contact/route.ts`
- Shared navigation and footer: `components/Navbar.tsx` and `components/Footer.tsx`

Place site images in `public/images/`, certificate files in `public/my-certificates/`, and the CV in `public/`. Reference files in `public/` with root-relative paths, for example `/images/project.png`. If you change the CV filename, update its link on the About page as well.

## Deployment

The site can be deployed to any platform that supports Next.js. For Vercel, import the repository, add `GMAIL_USER` and `GMAIL_APP_PASSWORD` under the project's environment variables, and deploy. Contact form delivery requires those variables in each environment where submissions should work.

For other hosting providers, follow the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) and configure the same environment variables on the server.
