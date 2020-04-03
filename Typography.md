## Overview
Typography (or text, fonts, etc) is used to display the most common type of content on the web.  It has a direct impact on the user's experience and the accessibility of a website.  Typography should provide a high degree of accessibility by default with little-to-no thought by the developer in a wide variety of applications including, but not limited to:

* light & dark themes
* long & short-form content

## Motivation
Typography is hard.  Having an accessible-by-default solution to text content in a webapp is a critical factor in the overall viability of a component library.

## Ideal Experience
* Typography automatically applies correct color from theme to maintain contrast ratios
* Size and Style are independent of semantic tag
* Margin Collapse is supported to provide accessible spacing with both short and long-form text
  * Requires `display: block` or `display: inline-block` on wrapping container.  Should probably be addressed when we build out a [Spacing System](https://github.com/pariveda-accelerators/react-toolkit/issues/4)

## Accessibility
* **Best Practices** ([WebAIM Guidance](https://webaim.org/techniques/fonts/))
  * Use real text rather than text within graphics.
  * Select basic, simple, easily-readable fonts.
  * Use a limited number of fonts.
  * Ensure sufficient contrast between the text and the background.
  * Avoid small font sizes.
  * Use relative units for font size.
  * Limit the use of font variations such as bold, italics, and ALL CAPITAL LETTERS.
  * Don't rely only on the appearance of the font (color, shape, font variation, placement, etc.) to convey meaning.
  * Avoid blinking or moving text.
* **Practical Requirements**
  * Prefer System Fonts, fall back to Web Fonts ([e.g. Google Fonts](https://fonts.google.com/))
  * Prefer fonts designed specifically for [digital devices](https://fonts.google.com/)
  * Use semantic tags with intent, e.g. [<b> vs <strong>](https://fonts.google.com/)
  * Text should have a [minimum contrast ratio of 4.5:1](https://webaim.org/standards/wcag/checklist#sc1.4.3)
    * Large text (24p or larger) may have 3:1 ratio (prefer 4.5 though!)
  * Font Size should be defined using relative sizes (i.e. use `rem` or `em`)
  * Line Height for longform text should [range between 1.3 & 1.7](https://betterwebtype.com/articles/2019/06/16/5-keys-to-accessible-web-typography#line-height)

## Additional Resources
* [5 Tips for Web Typography](https://betterwebtype.com/articles/2019/06/16/5-keys-to-accessible-web-typography/)
* [Fluid Typography](https://css-tricks.com/snippets/css/fluid-typography/) - This is super cool!
* [Google Fonts Getting Started article](https://design.google/library/choosing-web-fonts-beginners-guide/)