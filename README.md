I’m reviewing the repository structure and key source/configuration files before drafting the README.I’ve confirmed this is a Create React App portfolio with a single-page layout, Tailwind/PostCSS styling, and a Nodemailer contact handler. I’ll draft a README that documents setup, structure, features, and the email integration caveat.```markdown name=README.md
# Cleopatra Mashabane — Developer Portfolio

A responsive personal portfolio for software developer and tech educator Cleopatra Mashabane. It showcases her profile, technical skills, projects, achievements, contact details, and experience working to expand access to technology education.

**Live site:** [techfolio-eight.vercel.app](https://techfolio-eight.vercel.app)

## Features

- Fixed profile sidebar with contact details and social links
- About section highlighting Cleopatra's background and tech stack
- Project cards for Medfile, Shuffle Up, and upcoming work
- Timeline-style achievements section
- Embedded Johannesburg location map
- Contact form with an email API integration
- Responsive layout built with React and Tailwind CSS

## Tech Stack

- React 18
- React Router
- Tailwind CSS
- PostCSS and Autoprefixer
- Font Awesome
- Nodemailer
- Create React App
- Vercel

## Project Structure

```text
Cleo-s_Portfolio/
├── public/
│   ├── assets/       # Publicly served profile and supporting images
│   └── index.html    # React application HTML template
├── src/
│   ├── api/
│   │   └── send-email.js  # Nodemailer contact request handler
│   ├── assets/       # Images and technology logos imported by components
│   ├── componets/    # Sidebar, navbar, and footer components
│   ├── pages/        # Home, About, Projects, Achievements, and Contact views
│   ├── App.js        # Main single-page layout
│   └── index.js      # React entry point
├── package.json
├── package-lock.json
└── tailwind.config.js
```

## Getting Started

### Prerequisites

- Node.js 16 or newer
- npm

### Installation

1. Clone the repository:

```bash
git clone https://github.com/iamcleopatra/Cleo-s_Portfolio.git
cd Cleo-s_Portfolio
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm start
```

The portfolio will be available at `http://localhost:3000`.

## Available Scripts

```bash
npm start       # Start the development server
npm run build   # Create a production build
npm test        # Run the test suite in watch mode
npm run eject   # Expose Create React App configuration
```

## Contact Form Setup

The contact form posts to `/api/send-email`. The email handler uses Nodemailer and must be configured before the form can send messages.

Update `src/api/send-email.js` with your Gmail account and app password:

```javascript
auth: {
  user: 'yourEmail@gmail.com',
  pass: 'yourAppPassword',
}
```

For a production deployment, store these values in environment variables rather than committing credentials:

```env
EMAIL_USER=yourEmail@gmail.com
EMAIL_PASS=yourAppPassword
```

Then update the handler to read those variables with `process.env.EMAIL_USER` and `process.env.EMAIL_PASS`.

## Deployment

Build the production bundle:

```bash
npm run build
```

Deploy the contents of the `build/` directory to your preferred static hosting provider. The existing live deployment is hosted on Vercel.

## Known Improvements

- Replace the placeholder resume path with a valid PDF under `public/`
- Add valid links for the Shuffle Up demo and upcoming project
- Connect Nodemailer credentials to environment variables
- Add route-based navigation or scroll behavior for sidebar links
- Improve accessibility by adding image alternative text and visible navigation labels
- Add automated tests for the main sections and contact form

## Author

**Cynthia “Cleopatra” Mashabane**

- GitHub: [@iamcleopatra](https://github.com/iamcleopatra)
- LinkedIn: [Cynthia Mashabane](https://www.linkedin.com/in/cynthia-mashabane-252014226/)
- Location: Johannesburg, South Africa
```
