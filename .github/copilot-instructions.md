# AI Coding Agent Instructions for Modern Dashboard Template

This is a Next.js 15 dashboard application with React 19, Tailwind CSS v4, and Shadcn UI. Built for performance, security, and maintainability.

## Architecture Overview

**Layout Pattern**: The app uses a compound layout system:
- `src/app/layout.tsx` - Root layout with theme provider and metadata
- `src/components/dashboard-layout.tsx` - Main dashboard wrapper with sidebar navigation
- All pages wrap content in `<DashboardLayout>` component

**Data Management**: Constants-based approach for performance:
- Static data in `src/lib/constants.ts` (DASHBOARD_STATS, RECENT_ACTIVITIES, CHART_DATA)
- Memoized chart components (`MemoizedLineChart`, `MemoizedBarChart`, `MemoizedPieChart`)
- Performance utilities in `src/lib/performance.ts` with Web Vitals tracking

## Key Development Patterns

### Component Structure
- UI components in `src/components/ui/` follow Shadcn patterns
- Business components in `src/components/` (charts, layout, theme)
- Each page has dedicated stats arrays following the constants pattern

### Navigation System
```typescript
// Navigation defined in dashboard-layout.tsx
const navigation = [
  { name: "Dashboard", href: "/", icon: Home },
  { name: "Analytics", href: "/analytics", icon: BarChart3 },
  // ... more routes
]
```

### Performance Optimizations
- Turbopack enabled in development (`npm run dev`)
- Package imports optimized for `lucide-react` and `@radix-ui/react-icons`
- Memoized components using `React.memo()` for charts
- Font loading with `display: "swap"` and preload

### Security Configuration
- CSP directives in `src/lib/security.ts` with environment-aware settings
- Security headers in `next.config.ts`
- Input sanitization utilities available

## Development Workflow

**Commands:**
- `npm run dev` - Development with Turbopack (fast)
- `npm run lint:fix` - Auto-fix ESLint issues
- `npm run type-check` - TypeScript validation
- `npm run build:analyze` - Bundle analysis
- `npm run precommit` - Lint + type check (run before commits)

**Debugging:**
- Web Vitals logged to console in development
- Performance observers for long tasks
- Error boundary with detailed error info

## Code Conventions

**Styling:**
- Use CSS variables: `hsl(var(--primary))` for theme colors
- Responsive patterns: `className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4"`
- Mobile-first approach with sm/lg breakpoints

**Data Patterns:**
- Stats objects with `changeType: "positive" | "negative"` for trend indicators
- Icon components from `lucide-react` stored in data objects
- All static data exported from constants files

**Component Patterns:**
- "use client" for interactive components
- Compound components for complex UI (Sidebar, Card)
- Error boundaries for client components
- Memoization for expensive renders (charts)

## Integration Points

**Theme System:**
- `next-themes` with class-based dark mode
- CSS variables in `src/app/globals.css`
- Theme toggle in header component

**Charts:**
- Recharts with theme-aware styling
- Responsive containers with mobile-specific heights
- Data from constants with typing for IntelliSense

**Navigation:**
- Next.js App Router with parallel routes
- Client-side navigation with `usePathname` for active states
- Sidebar state management with custom context

## Azure DevOps Integration

**Work Item Comments:**
- Use `format: "markdown"` for all Azure DevOps work item comments
- Markdown automatically renders to HTML in the ADO UI
- Provides cleaner source code while maintaining proper formatting
- Example usage: `mcp_ado_wit_add_work_item_comment` with `format: "markdown"`

**Spec-Kit Integration Best Practices:**
- Add comprehensive implementation details as discussion comments
- Include priority mappings, technical tasks, and API contracts
- Preserve original work item fields while enriching with spec-kit data
- Use structured markdown with clear sections and emoji headers

**Comment Structure Template:**
```markdown
## 🎯 Spec-Kit Implementation Details

### 📋 Implementation Requirements
- **Page**: `/path/to/page`
- **Components**: Component list
- **Database**: Data model details

### ✅ Acceptance Criteria
1. Numbered acceptance criteria
2. Clear success conditions

### 🛠 Technical Tasks (X total)
**Phase 1: Description**
- Task list items
- Clear deliverables

### ⚡ Performance Targets
- Specific metrics and timelines

### 🔗 API Contract
```json
{
  "example": "api contract"
}
```

When adding new features, follow the existing patterns: create constants for data, use memoization for performance, maintain the theme system integration, and ensure mobile responsiveness.
