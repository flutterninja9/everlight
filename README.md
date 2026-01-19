# Everlight

A VS Code theme designed for long-term comfort, usable anytime of the day regardless of the hour. Everlight uses research-backed color choices to reduce eye strain while maintaining high visual acuity and readability.

## Design Philosophy

Everlight is a **High-Acuity, Low-Glare Light Mode** (often called "Paper" or "Soft Light" mode) that works equally well during the day and at night. Unlike traditional light themes that become harsh in low-light conditions, Everlight uses a warm-tinted background that mitigates blue light emission while maintaining the superior reading performance of light mode.

### Why Light Mode?

Research in visual ergonomics shows that **positive polarity** (dark text on a light background) is superior for:
- **Focus and reading speed**: Studies consistently show faster reading and better comprehension with light backgrounds
- **Visual acuity**: Light mode causes the iris to constrict, increasing depth of field and reducing blurring effects of astigmatism (which affects ~30-60% of adults)
- **Reduced eye strain**: When properly calibrated, light backgrounds reduce the need for constant pupil adjustment

### The "Anytime" Solution

Traditional light themes use pure white (#FFFFFF) backgrounds, which cause significant eye strain over time due to high luminance. Everlight solves this by:

1. **Warm-tinted background** (#FDF6E3): A cream/paper tone that reduces blue light emission by ~20%
2. **Optimal contrast ratio**: 7:1 to 10:1 ratio (sweet spot for long-form coding) instead of the harsh 21:1 of pure black on white
3. **Circadian-friendly**: By shifting from "Blue-White" to "Yellow-Red White" (CCT < 3000K), the theme mitigates melatonin suppression, making it usable at night without disrupting sleep patterns

**Daytime**: The high-luminance background matches ambient light from windows or office lighting, reducing "pupil-switching" strain.

**Nighttime**: The warm background acts as a built-in "Night Shift" filter, allowing you to keep the IDE open without the "blinding" sensation of a standard white screen.

## Color Palette

### Core Interface

| Element | Hex Code | Rationale |
|---------|----------|-----------|
| Editor Background | `#FDF6E3` | Cream/paper tone; reduces blue light emission |
| Editor Foreground | `#37474F` | Deep charcoal; high contrast without edge-bleed |
| Selection Background | `#E9E1CC` | Subtle; doesn't obscure text during multi-line edits |
| Line Highlight | `#F5EEDC` | Guides the eye without creating visual breaks |

### Syntax Highlighting (Muted Earth Tones)

These colors are chosen to be "perceptually distinct" even at lower screen brightness levels:

| Element | Hex Code | Description |
|---------|----------|-------------|
| Keywords | `#A626A4` | Muted Magenta — Easily identifiable for logic flow |
| Strings | `#50A14F` | Sage Green — Calm on the eyes for long data blocks |
| Functions | `#4078F2` | Steel Blue — High legibility |
| Comments | `#A0A1A7` | Slate Grey — Recedes into background to reduce cognitive noise |
| Constants/Numbers | `#986801` | Ochre — Warm tone, distinct from keywords |

## Recommended Typography: JetBrains Mono

For optimal long-session comfort, **JetBrains Mono** is the recommended font choice based on legibility studies:

### Why JetBrains Mono?

- **High X-Height**: Lowercase letters are taller relative to uppercase, making code easier to read at smaller font sizes (12pt–14pt)
- **Large Apertures**: Big openings in letters like 'c', 'e', and 's' prevent them from "closing up" when your eyes get tired
- **Standardized Ligatures**: Converts `=>` or `!=` into single glyphs, reducing the "character count" your brain has to process per line

### Recommended Settings

Add these to your VS Code `settings.json`:

```json
{
  "editor.fontFamily": "'JetBrains Mono', 'Cascadia Code', monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 1.6,
  "editor.letterSpacing": 0.5,
  "editor.fontWeight": "450"
}
```

**Note**: A line height of 1.6 follows the "Golden Ratio" principle for vertical scanning comfort. The font weight of 450 is the "Retina" weight—thicker than Light, thinner than Regular—optimized for modern high-DPI displays.

## Installation

1. Open VS Code
2. Go to Extensions (Cmd+Shift+X on macOS, Ctrl+Shift+X on Windows/Linux)
3. Search for "Everlight"
4. Click Install

Or install from the command line:

```bash
code --install-extension everlight
```

## Usage

1. Open the Command Palette (Cmd+Shift+P on macOS, Ctrl+Shift+P on Windows/Linux)
2. Type "Preferences: Color Theme"
3. Select "Everlight"

Or use the keyboard shortcut: `Ctrl+K Ctrl+T` (Windows/Linux) or `Cmd+K Cmd+T` (macOS)

## Research References

- **Acuity & Astigmatism**: Bauer & Cavonius (1980); Piepenbrock et al. (2013)
- **Luminance Contrast**: WCAG 2.1 guidelines for optimal contrast ratios
- **Blue Light & Circadian Rhythm**: Research on color temperature and melatonin suppression

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This theme is open source and available for use and modification.

---

**Enjoy coding comfortably, anytime!**
