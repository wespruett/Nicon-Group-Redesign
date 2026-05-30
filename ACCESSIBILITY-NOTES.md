# Accessibility Implementation Notes

This MVP has been rebuilt with an accessibility-first skeleton.

## Implemented in MVP

- Semantic landmarks: header, nav, main, section, article, footer
- Skip link so keyboard users can jump directly to main content
- Primary navigation labels using `aria-label`
- Mobile menu button with `aria-controls` and `aria-expanded`
- `aria-current="page"` on active navigation links
- Logical heading structure using h1, h2, and h3
- Descriptive alt text framework for logos and placeholder images
- Visible `:focus-visible` keyboard focus indicators
- Touch-friendly button/link sizing
- Responsive layout for desktop, tablet, and mobile
- Reduced motion support using `prefers-reduced-motion`
- Placeholder pages retain company-specific navigation

## Still Required for Production

- Replace placeholder images with real company photos and final alt text
- Run WAVE and Lighthouse accessibility audits
- Verify WCAG 2.1 AA color contrast against final brand colors and photos
- Build accessible contact/quote forms with labels, errors, and validation messages
- Add captions/transcripts if video is used
- Test with keyboard-only navigation
- Test with screen readers where possible
- Review final content for plain-language clarity and descriptive link text

## Target Standard

WCAG 2.1 AA alignment for production.
