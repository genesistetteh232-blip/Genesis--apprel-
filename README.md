# Genesis App - Vercel Speed Insights Integration

This is a Next.js application with Vercel Speed Insights integrated.

## Getting Started

First, install the dependencies:

```bash
npm install
# or
pnpm install
# or
yarn install
# or
bun install
```

Then, run the development server:

```bash
npm run dev
# or
pnpm dev
# or
yarn dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Vercel Speed Insights

This app includes Vercel Speed Insights through the `@vercel/speed-insights` package. The `SpeedInsights` component is added to the root layout (`app/layout.tsx`), which automatically tracks performance metrics.

### Features

- **Automatic Performance Tracking**: Speed Insights automatically tracks Web Vitals metrics
- **Zero Configuration**: Works out of the box with minimal setup
- **Privacy-Friendly**: No personal data is collected or stored

### How It Works

When deployed to Vercel and Speed Insights is enabled in your project settings, the tracking script will be served at `/_vercel/speed-insights/script.js` and automatically collect performance metrics from your users.

## Deployment

Deploy this app to Vercel:

```bash
npx vercel deploy
```

Or connect your git repository to Vercel for automatic deployments on every push.

## Learn More

- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [Next.js Documentation](https://nextjs.org/docs)
- [Web Vitals](https://web.dev/vitals/)
