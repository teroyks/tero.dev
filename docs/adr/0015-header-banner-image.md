# ADR-0015: Banner Image and Wide Header

## Status

Accepted

## Context

The site had no imagery,
and I wanted a banner image at the top of the pages:
wide and fairly low, not a tall hero image.

I wanted the site to have a calm feel
that hints at programming and using computers.
The tagline and the posts already say what the blog is about,
so the image doesn't have to be explicit about this.

Alternative considered: “techy” look,
with a laptop and code on it.
Decided against it: it made the page look too busy,
and the code was either a distraction, or drew the eye too much.
Also, decreases the legibility of elements (such as the nav menu) positioned over it.

Also considered: abstract images.
Easy to create a tech look and feel,
but too easy to go into a cheesy, faux-cyberpunk look,
and have to be careful when putting text over the image.

One image should work in both light and dark mode.
Different images per mode were considered and rejected:
they would give the site two different looks.

The header used to be as wide as the text column,
because breaking out of it was awkward with Pico CSS.
I'm planning a sidebar on the front page,
and a text-width header wouldn't fit that,
so the header should span the window.

## Decision

Use [“person writing on white paper”](https://unsplash.com/photos/person-writing-on-white-paper-ftQrm7D1Rw0)
by [Luke Southern](https://unsplash.com/@lukesouthern) as the banner on every page.
It's free under the [Unsplash License](https://unsplash.com/license).
Add attribution on the about page.

The image is nice and calm,
and evokes a feeling of just jotting down my thoughts
(which this site very much is, or aspires to be).
Besides, the person in the picture holds a pen the same way I do. :)

The header spans the window,
with the site name at the left edge and the menu at the right edge,
on the faded bottom of the photo.
`main` and `footer` keep the 60ch text measure.

Use .avif as the file format: it is compact, and well supported in modern browsers.

### Alternative: “Defocused Dots and Lines”

The runner-up was [“defocus dots and lines connection on abstract technology background”](https://unsplash.com/photos/defocus-dots-and-lines-connection-on-abstract-technology-background3d-illustration-6DMo9-gGYNI).
It's blue and orange points joined by lines on black.
The dark version is gorgeous,
it's the most readable of the options,
and connected dots suit a blog of loosely connected thoughts.
It lost because it's more decorative,
and looks quite different between the modes.

It was tested on:

- Height: about 220 px, lower than the photo.
- Crop: `object-position: 50% 30%`.
- Fade: opaque until 55 %.
- Dark mode: no filter.
- Light mode: `filter: invert(1) hue-rotate(180deg)`.

## Consequences

Spanning the window leaves room for adding a sidebar,
since the header no longer depends on the text column's width.

The photo adds about 12–43 KB per page, depending on screen width.

The site name and menu sit on top of a photo;
their readability depends on the fade and the text halo,
and should be re-evaluated if the image or the colors change.

The small menu links are the potential weak spot for contrast;
make them larger or give them a background color if needed.

Old browsers may not support the image format;
in that case, the decorative banner is just not displayed.
This is ok, no error in site functionality,
so a fallback is not required.
