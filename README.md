## Smart Finance AI (Demo)

Smart personal finance web app with:
- Automated transaction tracking (manual add + CSV import)
- Rule-based categorization + spending forecast + insights
- Money goals tracking
- Live currency converter
- Language switcher (EN/ES/FR)
- Role-based login + Admin dashboard + Admin audit records

### Demo credentials
- **User**: `demo@user.com` / `demo123`
- **Admin**: `admin@pf.ai` / `admin123`

## Getting Started

First, run the development server:

```bash
npm install
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Pages
- `/` Landing
- `/login`
- `/dashboard`
- `/transactions`
- `/goals`
- `/insights`
- `/converter`
- `/settings`
- `/admin` (admin-only)

### Notes
- Data is stored in **localStorage** (demo-mode). Refreshing keeps data; clearing site storage resets it.
- Currency conversion uses the **Frankfurter** public API.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
