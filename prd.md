Product Requirements Document (PRD): Mozzy POS Landing Page
Product Name: Mozzy POS
Document Focus: Website Landing Page
Visual Concept: Modern, Minimalist, Interactive, and Colorful
Base Color: Purple

1. Objective
To build a highly engaging, informative, and high-converting landing page that encourages visitors to try the Mozzy POS service. The page must feature smooth interactive animations while maintaining a clean, minimalist aesthetic.

2. Design & UX Guidelines
Color Palette: Purple as the primary base color, combined with bright accent colors (e.g., yellow or cyan) for interactive elements like Call-to-Action (CTA) buttons to ensure they stand out.

Typography: Modern, highly readable Sans-Serif fonts (Poppins).

Interactions: Lightweight and fluid animations (micro-interactions on button hovers, smooth scroll transitions).

3. Page Structure & Content
Navbar:

Logo (logo in /assets/logo.png)

Links: About, Features, Pricing, Contact

CTA Button: "Get Started"

A. Hero Section (Header)
The topmost section designed to instantly grab attention.

Dynamic Heading (H1): The main headline featuring an automatically rotating or typing word/phrase.

Draft Copy: "Elevate Your Business with a [Faster / Easier / Smarter / More Profitable] POS."

Short Description (Subtitle): Utilizes a typewriter animation effect.

Draft Copy: "Manage transactions, track inventory, and grow your business from a single screen. Mozzy makes everything effortless."

Primary CTA Button: A high-contrast action button.

Draft Copy: "Get Started"

B. Social Proof / Statistics Section
Built to establish trust using data-driven metrics.

Animation: A counting-up number animation triggered upon scroll reveal.

Metric 1: Active Users (e.g., 100+ Active Users).

Metric 2: Successful Transactions (e.g., 500+ Transactions Processed).

C. Unique Selling Propositions (USPs)
Showcasing the 4 primary benefits of Mozzy using modern, minimalist 3D icons or illustrations.

Comprehensive POS Features: Everything needed for checkout, inventory, and customer management.

Unlimited Transactions: No monthly transaction quotas or limits.

Free Setup: Zero installation fees with complimentary onboarding guidance.

24/7 Support: A dedicated support team available around the clock.

D. Features List
A grid or interactive carousel displaying supplementary features. Hovering over a feature card reveals a more detailed description.

Real-time Inventory & Stock Management

Comprehensive Sales Reports & Analytics

Multi-Branch Management

Staff Management


E. About Mozzy
Adding a human touch to connect with the audience.

Brief History: A short paragraph detailing why Mozzy was founded and its future vision.
maybe like 1 paragraph. text should be like (building a pos for small business from a ex big company employee who saw many small business owner struggle to manage their business and decided to build a pos that is easy to use and affordable)

F. Final Call to Action (CTA)
The closing section designed for maximum conversion, featuring a dominant purple background with contrasting text.

Main Copy: "Ready to Take Your Business to the Next Level?"

Strikethrough Pricing: Displaying the original price crossed out to emphasize the offer's value.

Copy: "Try Our Free Trial (~~Rp 199,000~~) add countdown timer for 10 minutes"

CTA Button: "Claim My Free Trial"

G. Footer
The structural bottom section of the page.

Mozzy Logo.

Quick Links (About Us, Pricing, Blog, Contact).

Legal Links (Terms & Conditions, Privacy Policy).

Social Media Icons.

Copyright Notice.

4. Technical Requirements & Tech Stack (Vue Ecosystem)
To achieve the modern, interactive, and SEO-friendly requirements, the following tech stack is recommended:

Core Framework: Nuxt.js (Vue 3)

Reason: Provides Server-Side Rendering (SSR) and Static Site Generation (SSG). This ensures the landing page loads instantly and is highly optimized for Search Engine Optimization (SEO), which is critical for a B2B SaaS product.

Styling: Tailwind CSS

Reason: A utility-first CSS framework perfect for minimalist designs. It enables rapid implementation of the purple base color, responsive layouts (mobile & desktop), and consistent UI components without writing bulky custom CSS.

Animation Engine:

GSAP (GreenSock) or @vueuse/motion: For executing smooth, high-performance scroll reveals and complex transition effects on cards without dropping frame rates.

TypeIt.js / Typed.js: A lightweight library easily integrated with Vue for the typewriter effect in the Hero Section.

vue-countup-v3: A ready-to-use Vue component for the number counting animations in the Statistics section.

Utility Library: VueUse

Reason: A collection of essential Vue composition utilities. Highly useful for tracking scroll positions, cursor states, or reactive viewport breakpoints to manage interactions across different devices.

Performance: All visual assets (illustrations, team photos) must be optimized and served in modern formats (e.g., WebP) to maintain high performance scores despite the interactive elements. Responsive design is mandatory.

for now use an existing image first like unsplash or pexels, later we can replace it with our own image. 

allow user easily change the color scheme, typography, and other design elements through a configuration file.