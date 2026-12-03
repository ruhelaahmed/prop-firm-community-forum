# Prop Firm Community Forum

Next.js community platform for prop-firm comparison, reviews, forum discussions, and giveaways.

## Features
- Clean, modular project structure ready for local development
- Environment-based configuration (secrets kept out of source control)
- Practical reference implementation you can extend for production use

## Tech Stack
Next.js 14, Prisma, PostgreSQL, Tailwind CSS

## Getting Started
### Node.js
```bash
npm install
npm run dev
```

## Configuration
Copy `.env.example` to `.env` and fill in required values. Never commit real secrets.

## Repository Hygiene
- No CI/CD pipelines are included in this repository
- Runtime artifacts (`node_modules`, `venv`, caches, sessions) are gitignored
- Replace placeholder credentials before running integrations

## License
This project is provided as source code for portfolio and development use. Add an explicit license file if you plan to redistribute.
