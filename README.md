# Modern Dashboard Template

A beautiful, responsive dashboard template built with Next.js 15, Shadcn UI, and Tailwind CSS. Features a collapsible sidebar, dark mode support, interactive charts, and comprehensive dashboard pages.

## ✨ Features

- 🎨 **Modern UI**: Built with Shadcn UI components and Tailwind CSS
- 🌙 **Dark Mode**: Complete dark/light mode support with theme toggle
- 📱 **Responsive**: Mobile-first design that works on all devices
- 🎯 **Interactive Charts**: Beautiful data visualizations with Recharts
- 🔧 **TypeScript**: Full type safety throughout the application
- ⚡ **Next.js 15**: Latest features including App Router and React 19
- 🎭 **Collapsible Sidebar**: Space-efficient navigation with tooltips
- 📊 **Dashboard Pages**: Multiple pre-built pages (Analytics, Calendar, Messages, Reports, Trends, Users)
- 🛡️ **Security**: Built-in security utilities and CSP configuration
- ⚡ **Performance**: Performance monitoring and optimization utilities
- 🚨 **Error Handling**: Comprehensive error boundary implementation
- 📈 **Live Updates**: Real-time dashboard with live status indicators

## 🚀 Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Runtime**: React 19
- **Styling**: Tailwind CSS v4
- **UI Components**: Shadcn UI with Radix UI primitives
- **Charts**: Recharts
- **Icons**: Lucide React
- **Type System**: TypeScript 5
- **Theme**: next-themes
- **Development**: Turbopack for fast development
- **Linting**: ESLint with Next.js configuration
- **Animation**: Tailwind CSS Animate

## 🏃‍♂️ Getting Started

First, install the dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
```

Then, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the dashboard.

## 🛠️ Available Scripts

The project includes several useful npm scripts:

```bash
npm run dev          # Start development server with Turbopack
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run lint:fix     # Run ESLint with auto-fix
npm run type-check   # Run TypeScript type checking
npm run build:analyze # Build with bundle analysis
npm run test         # Run tests (placeholder)
npm run clean        # Clean build directories
npm run precommit    # Run linting and type checking
```

## 🎨 Customization

### Adding New Components

This template uses Shadcn UI. To add new components:

```bash
npx shadcn@latest add [component-name]
```

### Theming

The theme system is configured in:
- `src/app/globals.css` - CSS variables for colors
- `tailwind.config.ts` - Tailwind configuration
- `src/components/theme-provider.tsx` - Theme context

### Charts

Charts are built with Recharts. You can find examples in `src/components/charts.tsx`:
- Line Chart (Memoized for performance)
- Bar Chart (Memoized for performance)
- Pie Chart (Memoized for performance)

### Dashboard Pages

The template includes multiple pre-built dashboard pages:
- **Main Dashboard** (`/`) - Overview with stats, charts, and recent activities
- **Analytics** (`/analytics`) - Data analytics and insights
- **Calendar** (`/calendar`) - Calendar and scheduling interface
- **Messages** (`/messages`) - Messaging and communication
- **Reports** (`/reports`) - Reporting and data export
- **Trends** (`/trends`) - Trend analysis and forecasting
- **Users** (`/users`) - User management and profiles

### Performance & Security

The template includes built-in utilities for:
- **Performance Monitoring** (`src/lib/performance.ts`) - Web Vitals tracking and optimization
- **Security** (`src/lib/security.ts`) - CSP configuration and security utilities
- **Error Handling** (`src/components/error-boundary.tsx`) - Comprehensive error boundary

### Development Quality

- **Type Safety**: Full TypeScript coverage with strict configuration
- **Code Quality**: ESLint configuration with Next.js best practices
- **Performance**: Memoized components and optimized rendering
- **Accessibility**: Radix UI primitives ensure ARIA compliance
- **Development Speed**: Turbopack for lightning-fast development builds
- **Bundle Analysis**: Built-in bundle analyzer for optimization insights

## 📁 Project Structure

```
src/
├── app/
│   ├── globals.css              # Global styles and theme variables
│   ├── layout.tsx               # Root layout with theme provider
│   ├── page.tsx                 # Main dashboard page
│   ├── page-backup.tsx          # Backup dashboard page variant
│   ├── page-new.tsx             # Alternative dashboard page variant
│   ├── favicon.ico              # Application favicon
│   ├── analytics/
│   │   └── page.tsx             # Analytics dashboard page
│   ├── calendar/
│   │   └── page.tsx             # Calendar dashboard page
│   ├── messages/
│   │   └── page.tsx             # Messages dashboard page
│   ├── reports/
│   │   └── page.tsx             # Reports dashboard page
│   ├── trends/
│   │   └── page.tsx             # Trends dashboard page
│   └── users/
│       └── page.tsx             # Users management page
├── components/
│   ├── ui/                      # Shadcn UI components
│   │   ├── avatar.tsx           # Avatar component
│   │   ├── badge.tsx            # Badge component
│   │   ├── button.tsx           # Button component
│   │   ├── card.tsx             # Card component
│   │   ├── separator.tsx        # Separator component
│   │   ├── sidebar.tsx          # Sidebar component
│   │   ├── sidebar-new.tsx      # Alternative sidebar variant
│   │   └── tooltip.tsx          # Tooltip component
│   ├── charts.tsx               # Chart components (Line, Bar, Pie)
│   ├── dashboard-layout.tsx     # Main layout with sidebar
│   ├── error-boundary.tsx       # Error boundary implementation
│   ├── header.tsx               # Dashboard header
│   ├── theme-provider.tsx       # Theme context provider
│   └── theme-toggle.tsx         # Dark mode toggle
├── lib/
│   ├── utils.ts                 # Utility functions
│   ├── constants.ts             # Application constants and data
│   ├── performance.ts           # Performance monitoring utilities
│   └── security.ts              # Security utilities and CSP config
└── public/
    ├── file.svg                 # SVG icons
    ├── globe.svg
    ├── next.svg
    ├── vercel.svg
    └── window.svg
```

## 🚀 Deployment

### Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme):

1. Push your code to a Git repository
2. Import your repository to Vercel
3. Vercel will automatically build and deploy your app

### Other Deployment Options

This Next.js app can be deployed on any platform that supports Node.js:
- Netlify
- AWS Amplify
- DigitalOcean App Platform
- Railway
- Render

## 📚 Learn More

To learn more about the technologies used:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API
- [Shadcn UI](https://ui.shadcn.com/) - re-usable component library
- [Tailwind CSS](https://tailwindcss.com/docs) - utility-first CSS framework
- [Recharts](https://recharts.org/) - composable charting library
- [Lucide React](https://lucide.dev/) - beautiful icon library

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
