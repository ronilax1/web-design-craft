# Part 3: Motion & UI libraries — lessons from @halfxai's X thread (Dec 29, 2026)
Source: https://x.com/halfxai/status/2137719526162858209

## Core lesson
Never give an AI model vague "wish" instructions such as "make it more premium", "the style is wrong", "the colors look cheap". Give concrete references instead: specific reference sites, component libraries, easing values and interaction descriptions. Concrete references beat adjectives.

## The 8 open-source libraries from the thread, with our verdict
Use (they improve the interaction itself, not decoration):
- Motion — https://github.com/motiondivision/motion — spring and layout transitions; neighbouring elements move smoothly when a panel resizes.
- NumberFlow — https://github.com/barvian/number-flow — digit-by-digit number transitions with stable alignment (good with tabular-nums).
- dnd kit — https://github.com/clauderic/dnd-kit — drag-and-drop sorting; only when the product genuinely needs dragging.
- Bézier Easing — https://github.com/gre/bezier-easing — precise control of acceleration/deceleration curves.

Use with care (small details only, e.g. switches, copy button, progress):
- Animate UI — https://github.com/imskyleen/animate-ui
- Magic UI — https://github.com/magicuidesign/magicui

Usually avoid (these are recognisable AI-template signatures and contradict the research findings):
- Liquid Glass React — https://github.com/rdev/liquid-glass-react — glassmorphism.
- React Bits — https://github.com/DavidHDev/react-bits — letter-by-letter headline reveals and animated backgrounds.

## Risk raised in the replies
Heavy reliance on ready-made components makes pages look alike. Pick libraries by the page's rhythm; too much motion steals attention from content.

## Motion rules
- Transitions around 120–200ms; purposeful, short feedback.
- Always respect prefers-reduced-motion.
- No scroll-reveal on every element, no bouncing, no hover-lift on every item.
- Motion should explain a change of state (layout shift, value change, drag), not decorate.
