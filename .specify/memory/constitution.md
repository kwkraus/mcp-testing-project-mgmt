<!--
Sync Impact Report:
Version: 0.0.0 → 1.0.0 (Initial constitution creation)
Modified principles: N/A (initial creation)
Added sections: All sections (initial creation)
Removed sections: N/A
Templates requiring updates:
  ✅ Updated .specify/templates/plan-template.md (Constitution Check section aligned)
  ✅ Updated .specify/templates/spec-template.md (User story requirements aligned)
  ✅ Updated .specify/templates/tasks-template.md (Task categorization aligned)
Follow-up TODOs: None
-->

# Modern Dashboard Template Constitution

## Core Principles

### I. Component-First Architecture
All UI features MUST be built using the established component hierarchy: UI components in `src/components/ui/` following Shadcn patterns, business logic components in `src/components/`, and page-specific components wrapping in `<DashboardLayout>`. Components MUST be compound, self-contained, and independently testable. No direct DOM manipulation outside React patterns.

**Rationale**: Ensures consistent UI patterns, maintainability, and leverages the existing Shadcn/Radix design system investment.

### II. Performance-First Development (NON-NEGOTIABLE)
All code MUST prioritize performance through memoization (`React.memo()` for charts), constants-based data management (static data in `src/lib/constants.ts`), and optimized imports. Web Vitals tracking is mandatory for all pages. Performance budgets: <200ms p95 response time, <100ms LCP delta, <2MB bundle size.

**Rationale**: User experience depends on performance; dashboard applications require real-time responsiveness; performance regression prevention through measurement.

### III. Type-Safety and Code Quality
TypeScript MUST be used throughout with strict mode enabled. All components require explicit prop types. ESLint rules MUST pass (`npm run lint`), and type checking MUST pass (`npm run type-check`) before any commit. No `any` types except for third-party library compatibility with documented justification.

**Rationale**: Prevents runtime errors, improves maintainability, enables better IDE support, and ensures long-term code quality.

### IV. Responsive and Accessible UI Consistency
All interfaces MUST follow mobile-first responsive design with `sm/lg` breakpoints. CSS variables MUST be used for theme colors (`hsl(var(--primary))`). Dark/light mode support is mandatory via `next-themes`. WCAG 2.1 AA compliance required for all interactive elements.

**Rationale**: Ensures consistent user experience across devices and accessibility standards; leverages existing theme system investment.

### V. Testing and Quality Assurance
Test-first development is strongly encouraged for business logic components. All new features MUST include component tests for interactive behaviors. Integration tests required for: navigation flows, theme switching, chart data rendering, and responsive behavior. Error boundaries MUST be implemented for all client components.

**Rationale**: Prevents regressions in complex UI interactions; ensures reliability of dashboard features; provides confidence for refactoring.

## Security and Performance Standards

### Security Requirements
- Content Security Policy (CSP) directives MUST be configured via `src/lib/security.ts`
- Input sanitization required for all user-provided content
- Security headers configured in `next.config.ts`
- No inline scripts or styles outside Next.js optimization
- Environment-specific security configurations for production/development

### Performance Benchmarks
- Bundle analysis required for all major feature additions (`npm run build:analyze`)
- Turbopack MUST be used in development for fast iteration
- Chart components MUST use memoization and responsive containers
- Font loading with `display: "swap"` and preload optimization
- Performance observers for long tasks monitoring

## Development Workflow

### Code Review Requirements
- All PRs MUST pass `npm run precommit` (lint + type-check)
- Performance impact assessment required for features affecting charts or navigation
- Accessibility review required for new UI components
- Theme compatibility verification (both dark/light modes)
- Mobile responsiveness verification on at least two breakpoints

### Quality Gates
1. **Pre-commit**: ESLint and TypeScript validation
2. **PR Review**: Code quality, performance impact, accessibility
3. **Integration**: Cross-browser testing, theme switching, responsive behavior
4. **Performance**: Bundle size impact, Web Vitals regression check

### Branch and Feature Management
- Feature branches following `###-feature-name` pattern
- Independent user story implementation per Constitution template requirements
- Constants-first approach for new data (update `src/lib/constants.ts`)
- Component documentation required for complex business logic

## Governance

This constitution supersedes all conflicting practices and guides all development decisions. Amendments require documentation of breaking changes, migration plan for existing code, and approval through PR process. All PRs and code reviews MUST verify compliance with these principles.

Development complexity MUST be justified against user value. When in doubt, consult `.github/copilot-instructions.md` for runtime development guidance and established patterns.

**Version**: 1.0.0 | **Ratified**: 2025-10-16 | **Last Amended**: 2025-10-16