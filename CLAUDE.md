FLOW K-BEAUTY — Project Rules

Read this entire file before writing code.

WHAT YOU ARE BUILDING

Luxury Korean skincare ecommerce landing page.

Visual quality must match supplied reference exactly.

Single file website.

Everything in index.html

No React
No npm
No build tools
No package.json

Serve locally:

python3 -m http.server 8080

--------------------------------

TECH STACK

GSAP
ScrollTrigger
Lenis

--------------------------------

CDN IMPORTS

<link rel="stylesheet" href="https://unpkg.com/lenis@1.3.23/dist/lenis.css">

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

<script src="https://unpkg.com/lenis@1.3.23/dist/lenis.min.js"></script>

--------------------------------

FONTS

Playfair Display

Inter

--------------------------------

COLORS

Primary Purple
#6C4EFF

Dark Purple
#4B2AC5

Lavender
#BFA2FF

Soft Lavender
#E9DFFF

Background
#FAF8FF

Card
#FFFFFF

Heading
#1B133F

Body
#666666

Gold
#FFB800

--------------------------------

ANIMATIONS

Use GSAP for:

Hero video scrub
Product reveal
Ingredient parallax
Horizontal scroll
Card hover
Timeline progress
Store reveal
Cart drawer

--------------------------------

VIDEO SCRUB

Use getBoundingClientRect()

Never use window.scrollY alone.

Never use canvas.

Use video.currentTime.

--------------------------------

MOBILE

Fully responsive.

Desktop
Tablet
Mobile

--------------------------------

QUALITY

Target:

Apple
Laneige
Sulwhasoo
Beauty Of Joseon

Premium luxury feel.

Always end scripts with:

ScrollTrigger.refresh();
