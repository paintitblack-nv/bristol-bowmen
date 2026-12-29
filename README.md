# Bristol Bowmen

A website for Bristol Bowmen, a traditional archery club based in Bristol.
The site is aimed at people who are curious about archery and might want
to come along and try it, as well as existing members who want to see
photos from pexels.

I wanted the site to feel welcoming rather than intimidating, because
archery can look quite serious from the outside. The heritage colours
and photos are there to give it a traditional feel.

## Pages

- **Home (index.html)** - Introduction to the club, what we do, and
  cards linking to the other pages.
- **Gallery (gallery.html)** - Photos from pexels laid out
  as a mosaic with no gaps between them.
- **Join Us (join.html)** - Information for new members and a form
  to get in touch.

## Features

- Responsive navbar that collapses on smaller screens
- Hero section on the home page
- Cards that lift slightly when hovered over
- Gallery photos that fade on hover
- Footer with links
- Join form with required fields
## Design

I used a cream background with dark green and brown tones to give
the site a traditional, heritage feel that suits archery. I kept
the layout simple with plenty of spacing so the text is easy to read.

The gallery was originally laid out with gaps between the photos,
but I changed it to a tight mosaic with the photos joined edge to
edge. I think this looks cleaner and shows the photos off better.
I removed the gaps using CSS by setting the padding and margins
on the columns to 0, rather than changing the HTML.

## Technologies Used

- HTML5 for the structure of the pages
- CSS3 for my own custom styling in style.css
- Bootstrap 5 for the layout, navbar, cards and buttons
- Git and GitHub for version control

## CSS Customisation

Bootstrap does most of the layout work, so my stylesheet is used
to customise it and make the site look like my own design. This includes:

- Setting the font family and line height for the body text
- Making headings bold with spacing underneath
- Adding padding to sections so content is not cramped
- Rounding the buttons and fading them on hover
- Making cards lift up slightly on hover using transform
- Styling the footer and its links
- Removing the gaps between gallery photos
- Fading gallery photos on hover using opacity and transition

## Responsive Design

The site is responsive and works on phones, tablets and desktop.
Bootstrap columns stack on top of each other on smaller screens,
and the navbar collapses into a hamburger menu.

I also added my own media query in style.css for screens under
768px. This makes the main heading smaller, reduces the padding
on sections, and makes the gallery photos shorter so they fit
better on a phone.

## Testing

I tested the site by:

- Clicking every link in the navbar and footer to check they work
- Checking the gallery photos all load and the hover effect works
- Hovering over cards and buttons to check the effects work
- Resizing the browser window to check the layout on smaller screens
- Trying to submit the join form empty to check the required
  fields stop it being sent

## Credits
- Photos are from [Pexels](https://www.pexels.com)
- Bootstrap documentation was used for the navbar, cards and grid layout
- W3Schools was used to remind myself of CSS properties

## Future Improvements

- Add a page with session times and prices
- Add more photos to the gallery
- Add a map showing where the club meets
