> @SEMilfred: Note that this is very WIP.

Especially concerning our municipality clients, our solutions needs to live up to AA standards (and thus also level A). A quick, pre-filtered ref for these standards can be found at [w3.org](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_overview&levels=aaa&technologies=smil%2Cpdf%2Cflash%2Csl).

While non-government solutions does not require us to make the accessible, we should strive to make our work generally accessible when possible.

## General Means of Accessibility

### Helpful links

* [Understanding non-text contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html) - a good place for arguments for, and understanding of, which rules apply to contrasting colors in non-text elements.

### Where Things get Ridiculous

#### Zoom, Line Height and Word and Letter Spacing

Sites that need to live up to the WCAG 2.1 standards needs elements to be functional and without clipped/missing content or functionality when the site is zoomed in (up to at least 200% or 400% it seems) but also when the user uses tools to increase line height, word spacing and/or letter spacing. To test if a page or component works with zoom you can use the browser's zoom tools, but for the CSS-overwrites you can use following snippet saved as a bookmark in the browser:

```
javascript:(function()%7B%0A%09document.querySelectorAll('*').forEach(function%20(el)%20%7B%0A%09%09if%20(el.nodeName.toLowerCase()%20%3D%3D%3D%20'p')%20%7B%0A%09%09%09el.style.setProperty('margin-bottom'%2C%20'2em'%2C%20'important')%3B%0A%09%09%7D%0A%09%09el.style.setProperty('line-height'%2C%20'1.5'%2C%20'important')%3B%0A%09%09el.style.setProperty('letter-spacing'%2C%20'0.12em'%2C%20'important')%3B%0A%09%09el.style.setProperty('word-spacing'%2C%20'0.16em'%2C%20'important')%3B%0A%09%7D)%0A%7D)()%3B
```

## Tools

### [Accessible Palette](https://accessiblepalette.com/)

Accessible Palette, as the name suggests, allows you to make accessible color palettes using LCh (which in loose terms is an upgrade to HSL). The tool and approach can be read about in [this article](https://wildbit.com/blog/accessible-palette-stop-using-hsl-for-color-systems).

The tool utilizes [Chroma.js](https://gka.github.io/chroma.js/), which we can use in the frontend as well, if we need to generate or manipulate LCh colors.

## Making Specific Element Types and Content Accessible

### Link Cards

Link cards are something the municipalities often want, and in their most basic form, they can be setup without much trouble. However, in many situation such cards can give trouble. Anatomically, a link card is an anchor tag wrapping multiple elements - in extreme cases, this could include an image in the top, a heading, a timestamp, a teaser/description, a bunch of sub-links and an arrow pointing right at the very bottom (typically, they only contain some of these things).

```html
<!-- anatomy of an extreme-case link card -->
<!-- Note: Don't use this as your base! It's wrong! -->
<a>
  <img />
  <h2>...</h2>
  <time>...</time>
  <p>...</p>
  <ul>
    <li>
      <a>...</a>
    </li>
    <li>
      <a>...</a>
    </li>
    <li>
      <a>...</a>
    </li>
  </ul>
  <svg>...</svg>
</a>
```
#### Issues with the Link Card
##### Non-unique Link Texts and Descriptions

Especially when it comes to agenda overviews (like this one on [Roskilde](https://www.roskilde.dk/da-dk/demokrati-og-indflydelse/dagsordener-og-referater/)), the content of the link cards will often be the same as other link cards in the same collection, which makes the [link purpose](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_overview&levels=aaa&technologies=smil%2Cpdf%2Cflash%2Csl#link-purpose-in-context) unclear. Two links may not be the exact same.

To counter this, we always need some way to tell the links apart through the content. If the visible content doesn't give us the means, we need backend to hand over more (invisible) information for the customer to type in (or fetched from the linked page). Such content can then be referred by the link using `aria-describedby`, for example, to widen the context of the link.

##### Nested Links Inside

Due to the specifications of anchor tags, buttons and some other elements, it is wrongful [parsing](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_overview&levels=aaa&technologies=smil%2Cpdf%2Cflash%2Csl#parsing) to have an anchor tag, button, etc. inside another anchor tag, button, etc..

##### Too Much Information Inside

...

##### Truncated Text

...

### How to Do It Right

...
