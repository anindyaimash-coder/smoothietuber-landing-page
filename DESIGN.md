# Smoothietuber Visual Direction

## Vibe and character

Smoothietuber should feel like a warm, playful creative space made for illustrators and faceless creators. Use a doodle-inspired visual voice that feels personal and approachable, not like a cold corporate SaaS template.

- **Energy 2 / Rhythm 2 / Motion 1:** keep the page lively, vary compositions when content calls for it, and use motion sparingly.
- Use hand-drawn marks or small illustration details only when they reinforce the creator, avatar, or making process. Keep them secondary to the content.
- Preserve the recognizable pastel palette, expressive avatar imagery, and friendly rounded shapes. Vary corner radii so cards, controls, and labels do not all become pills.
- Give each section a clear purpose and hierarchy. Avoid adding generic feature grids, decorative badges, or animation just to fill space.

## Color tokens

Keep the existing palette and use these names consistently:

| Token | Value | Intended use |
| --- | --- | --- |
| `color-ink` | `#2B2547` | Primary text, outlines, and dark buttons |
| `color-ink-deep` | `#1E1B2E` | Dark surfaces and image overlays |
| `color-paper` | `#FBF6EC` | Main warm page background |
| `color-white` | `#FFFFFF` | Card surfaces and contrast against dark ink |
| `color-blue` | `#A9BDF0` | Brand section backgrounds and accents |
| `color-pink` | `#F7A9BA` | Warm section backgrounds and accents |
| `color-coral` | `#F5917B` | Primary action accent |
| `color-coral-hover` | `#F27F67` | Hover state for coral actions |
| `color-lime` | `#DEF7A0` | Secondary highlight |
| `color-yellow` | `#D8E55B` | Small, focused highlight details |

### Text contrast

- All text must reach at least **4.5:1** against its actual background. Do not rely on font size or weight to excuse lower contrast.
- Use `color-ink` for text on paper, white, blue, pink, coral, coral-hover, lime, and yellow surfaces. These pairings meet 4.5:1 based on the listed solid colors.
- Use white text only on `color-ink` or `color-ink-deep`. Do not put white text on pastel brand colors.
- If text overlays an image, gradient, or transparency, check the lowest-contrast area behind every part of the text. Add a solid backing or scrim when needed.
- Meaningful non-text graphics and control boundaries should have at least **3:1** contrast against adjacent colors.
- Recheck contrast whenever a token, opacity, overlay, or background changes.

## Typography

Use no more than two typefaces:

- **Fraunces** for headings and short expressive display moments. Its character supports Smoothietuber's illustrated, friendly personality.
- **DM Sans** for body text, navigation, labels, and buttons. Its clean forms keep longer Indonesian copy easy to read.
- Japanese and Chinese use script-appropriate system sans-serif fallbacks for clean glyphs without adding another brand typeface.

Use clear heading hierarchy, comfortable line height, and readable body sizes. Avoid long all-caps labels, excessive letter spacing, and decorative type for paragraphs.

## Layout and responsive behavior

- Design mobile-first, then expand layouts for tablet and desktop.
- Keep all content inside the viewport at narrow widths, including around 320 to 375 CSS pixels. Prevent horizontal page overflow and clipped cards.
- Use flexible widths, wrapping layouts, and fluid gutters. Avoid fixed minimum widths that exceed the space available after padding.
- At tablet and iPad widths, check both portrait and landscape layouts. Let grids reflow instead of compressing text or forcing horizontal scrolling.
- Keep primary calls to action visually distinct and easy to find. Make interactive touch targets at least **44 by 44 CSS pixels**, with sufficient spacing from neighboring controls.
- Use a compact native language select so the navbar stays tidy on phones while preserving built-in keyboard and assistive-technology behavior.
- Reuse ink, blue, and pink for the select's boundary and interaction states instead of adding new palette colors.
- Keep text readable when layouts stack. Avoid shrinking headings or body copy just to preserve a desktop composition.
- Respect `prefers-reduced-motion`. Motion should clarify a state or add a small amount of personality, never be required to understand content.

## Copywriting

- Write in relaxed, natural Indonesian that speaks directly to illustrators and faceless creators.
- Lead with what Smoothietuber does and what the visitor can do next. Prefer concrete benefits and specific actions over hype.
- Be honest about requirements, compatibility, pricing, trial access, and results. Do not promise performance or outcomes without evidence.
- Avoid AI marketing clichés and vague claims such as “revolusioner” or “tingkatkan ke level berikutnya”.
- Make every CTA describe its destination or action. Distinguish clearly between opening the trial, visiting Lynk.id to find access or purchase details, and visiting another product such as ArtVoice.
- Keep copy concise, conversational, and consistent in point of view. Avoid unnecessary punctuation for emphasis.

## Decision check

Before adding a visual or copy element, be able to explain what it helps the visitor notice, understand, or do. If it has no clear purpose, leave it out.

## Decision notes

- **Color:** The existing warm pastels carry the creator-focused identity; dark ink is used for text and outlines to keep contrast strong.
- **Typography:** Fraunces adds a friendly illustrated voice to headings; DM Sans keeps body copy and controls easy to scan.
- **Layout and spacing:** Stack content on narrow screens and place the device preview beside the hero copy on wider screens so the product stays visible without squeezing text.
- **Feature cards:** Keep the four core capabilities equally weighted and easy to compare; vary section compositions elsewhere to avoid a repeated card-grid template.
- **Section labels:** Use short labels as real topic cues for each section, not as product-status badges.
- **Three-step flow:** Keep the requested numbered sequence as an owner-approved exception to antislop R-05 because it follows the actual first-use journey.
- **Icons:** Use device, expression, screen, and language-related shapes only where they identify the matching feature.
- **Illustrations and shadows:** Show existing Smoothietuber screens and creator artwork; keep shadows on device mockups and the avatar frame to separate those objects from the page.
- **Gradients:** Keep the soft blue gradient inside the avatar preview for depth, and use video scrims only to keep overlaid captions readable.
- **Arrows:** Reserve arrows for outbound links and the ArtVoice promo action so they signal a destination, not decorate every CTA.
- **Motion:** Limit motion to brief interaction feedback; no looping or scroll-reveal animation is needed to understand the page.
