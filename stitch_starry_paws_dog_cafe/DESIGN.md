---
name: Paws & Pastries
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#584141'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#8c7071'
  outline-variant: '#e0bfbf'
  surface-tint: '#af2b3e'
  primary: '#570013'
  on-primary: '#ffffff'
  primary-container: '#800020'
  on-primary-container: '#ff828a'
  inverse-primary: '#ffb3b5'
  secondary: '#725a42'
  on-secondary: '#ffffff'
  secondary-container: '#fedcbe'
  on-secondary-container: '#796048'
  tertiary: '#755b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#d0a629'
  on-tertiary-container: '#503d00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdada'
  primary-fixed-dim: '#ffb3b5'
  on-primary-fixed: '#40000b'
  on-primary-fixed-variant: '#8e0f28'
  secondary-fixed: '#fedcbe'
  secondary-fixed-dim: '#e1c1a4'
  on-secondary-fixed: '#291806'
  on-secondary-fixed-variant: '#59422c'
  tertiary-fixed: '#ffdf92'
  tertiary-fixed-dim: '#eec143'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#594400'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  xs: 0.25rem
  sm: 0.5rem
  md: 1rem
  lg: 1.5rem
  xl: 2.5rem
  xxl: 4rem
  gutter: 1.5rem
  margin-mobile: 1rem
  margin-desktop: 5rem
---

## Brand & Style

The design system is anchored in a personality that is exuberant, warm, and unapologetically charming. It targets dog lovers and cafe-goers seeking a joyful "third place" where the digital experience feels as tactile and welcoming as a physical space. 

The aesthetic style is **Tactile Whimsy**. It avoids the sterile coldness of modern minimalism by embracing organic shapes, playful patterns, and physical metaphors. Visuals should evoke a "sticker-book" quality—friendly elements that feel like they could be touched. This is achieved through a combination of heavy rounding, exuberant icon-integrated stars, and subtle polka-dot patterns that break up flat surfaces without adding clutter. The emotional response is one of safety, delight, and "paws-itive" energy.

## Colors

This design system utilizes a palette that balances high-energy "Sunny Yellow" with the grounding, organic tones of "Rich Coffee Brown" and "Deep Burgundy." 

- **Deep Burgundy**: Used for primary actions, critical brand elements, and high-level headings. It provides a sophisticated yet warm anchor.
- **Rich Coffee Brown**: Reserved for secondary actions and primary text. It is softer and more inviting than pure black, reinforcing the "cafe" atmosphere.
- **Sunny Yellow**: An accent color for highlights, notifications, and whimsical decorations like stars. It signifies joy and playfulness.
- **Light Grey-White**: The primary canvas color. It is slightly warm-toned to avoid a "clinical" look, providing a soft background for the more saturated brand colors.

## Typography

The typography in this design system is powered by **Plus Jakarta Sans**, chosen for its friendly apertures and modern, geometric curves. 

Headlines use a heavy weight (700-800) to create a bold, "bouncy" visual rhythm. Large headlines should utilize tighter letter spacing to create a compact, impact-filled look that feels contemporary. Body text maintains generous line heights to ensure maximum readability, especially for users who may be interacting with the UI while on the move with their pets. Label styles utilize a slightly heavier weight to stand out against the whimsical background elements.

## Layout & Spacing

This design system uses a **Fluid Grid** model with an 8px base unit. The layout is designed to be spacious and breathable, avoiding dense information clusters that might feel stressful.

- **Desktop**: A 12-column grid with generous 80px side margins and 24px gutters.
- **Mobile**: A 4-column grid with 16px side margins.
- **Rhythm**: Spacing is used to group related "playful" elements together. Use larger `xl` or `xxl` padding for section containers to maintain the "whimsical" and un-crowded feel. Content should never feel cramped; when in doubt, increase the whitespace.

## Elevation & Depth

To maintain a cute and tactile feel, the design system avoids harsh, realistic shadows. Instead, it employs **Ambient Shadows** and **Tonal Layering**:

- **Warm Shadows**: Elevated elements (like cards or buttons) use soft, diffused shadows with a slight Deep Burgundy or Coffee Brown tint (`rgba(75, 54, 33, 0.08)`). This keeps the depth feeling "sun-drenched" and cozy rather than grey and industrial.
- **Polka-Dot Layering**: Depth is often suggested through background patterns rather than shadows. A light polka-dot pattern in a slightly darker shade of the background color can be used to distinguish the "floor" of the UI from the "active" elements.
- **Floating Stars**: Decorative star elements are placed at varying z-index levels (behind and in front of text) to create a parallax sense of whimsy without requiring complex elevation systems.

## Shapes

The shape language is defined by extreme **Roundedness (Pill-shaped)**. There are no sharp corners in this design system. 

Every interactive element—from input fields to large container cards—must use a high border-radius to evoke a sense of softness and safety (dog-friendliness). Decorative elements, such as stars, should have rounded tips rather than needle-sharp points. Polka dots should be perfect circles. This consistent "soft-edge" philosophy reinforces the friendly and approachable nature of the brand.

## Components

The components within this design system are designed to feel like "toys"—fun to look at and satisfying to interact with.

- **Buttons**: Use the Pill-shape (`rounded-full`). The primary button is Deep Burgundy with white text. On hover, a small "star" icon can pop out from the side to add delight.
- **Cards**: Use the `rounded-xl` (3rem) radius. Backgrounds for cards can feature a subtle, low-contrast polka-dot pattern in the top-right corner to add texture.
- **Chips/Tags**: Use the Tertiary Sunny Yellow. These should look like small, bright treats or badges.
- **Input Fields**: Soft, Rich Coffee Brown borders with a `rounded-lg` radius. The focus state should glow with a soft Sunny Yellow ring.
- **Checkboxes & Radios**: Use custom rounded paw-print or circle indicators instead of standard browser defaults to maintain the "Cute" theme.
- **Specialty Component - The "Star Header"**: A decorative header style that incorporates floating star shapes around the text to draw attention to new items or special cafe events.
- **Progress Bars**: Rounded tracks in Coffee Brown with a Burgundy "filling" that ends in a small paw-print icon.