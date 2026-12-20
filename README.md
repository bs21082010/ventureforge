# VentureForge

![CI](https://github.com/bs21082010/ventureforge/actions/workflows/ci.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)
![Next.js: 16](https://img.shields.io/badge/Next.js-16-0284c7.svg)
![Database: Prisma](https://img.shields.io/badge/ORM-Prisma-38bdf8.svg)

A multi-tenant **Next.js 16 + React 19 + Prisma** startup/venture workspace platform (see [ARCHITECTURE.md](ARCHITECTURE.md)).

## Quick Start
```bash
cp .env.example .env
npm install
npx prisma db push
npm run dev
```

## Security Note
Never commit `.env.production` or real API/database credentials. Configure all secrets in your hosting provider's environment settings.

## License
MIT — see [LICENSE](LICENSE).
