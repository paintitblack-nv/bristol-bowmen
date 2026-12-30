# Bristol Bowmen

A website for Bristol Bowmen, a traditional archery club based in Bristol.
The site is aimed at people who are curious about archery and might want
to come along and try it, as well as existing members who want to see
photos from pexels.

I wanted the site to feel welcoming rather than intimidating, because
archery can look quite serious from the outside. The heritage colours
and photos are there to give it a traditional feel.

## User Stories

- As a first-time visitor, I want to quickly understand what Bristol Bowmen is and who it is for, so I can decide if archery is for me.
- As a complete beginner, I want to find beginner sessions and what equipment is provided, so I can try archery without buying anything first.
- As a returning archer, I want to see session times and membership information, so I can plan when to come and how to join.
- As a visitor on my phone, I want the site to be easy to read and navigate on a small screen, so I can find key information quickly.
- As an interested visitor, I want a clear way to contact the club or sign up, so I can ask a question or book a session.
- As a visitor, I want to see photos of the club in the gallery, so I can get a feel for the atmosphere before visiting.

## Screenshots

### Home Page
![Home page](assets/images/home.png)

### Gallery Page
![Gallery page](assets/images/gallery.png)

### Join Page
![Join page](assets/images/join.png)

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
  - All three pages (Home, Gallery and Join) were checked with an HTML validator and scored 100/100 with 0 errors and 0 warnings.
  - The CSS stylesheet was checked with a CSS validator and scored 100/100 with 0 errors and 0 warnings.
  validator used: validatehtml.com
  ### Lighthouse Testing

I ran Lighthouse in Chrome DevTools on the live site to check performance, accessibility, best practices and SEO. This was actually how i found out that my gallery pics was affecting performance,  so I compressed them in the terminal and replaced the originals with the smaller versions. 

  ### Bugs and Issues Found

- The first html validator I tried had been hacked, the validato.w3.org  so went with an alternative free site for testing. 
- The original gallery images were too large for the page and slowed loading. We compressed the images before adding them to the project, which reduced file size while keeping them clear.
- The gallery layout initially left uneven gaps and a pale line between images. This was fixed by adjusting the gallery CSS so the images sit together as a clean mosaic with no gaps.

## Deployment

The site was deployed using GitHub Pages:

1. In the GitHub repository, I opened **Settings**.
2. I selected **Pages** from the left-hand menu.
3. Under **Build and deployment**, I set the source to **Deploy from a branch**.
4. I selected the **main** branch and the **/ (root)** folder, then clicked **Save**.
5. After a few minutes, GitHub provided the live link.

The live site can be viewed here: https://paintitblack-nv.github.io/bristol-bowmen/

## Development Life Cycle

- **Planning:** I decided to make a site for a fictional archery club called Bristol Bowmen. I planned three pages, Home, Gallery and Join.
- **Design:** I picked dark green and gold colours because they suited an outdoor club. I kept the layout simple with the same nav bar on every page.
- **Development:** I built it with HTML, CSS and Bootstrap. I had to compress the gallery images because they were too big at first.
- **Testing:** I checked it on different screen sizes, tested the links, and ran the HTML and CSS through validators. The bugs I found are in the Testing section.
- **Deployment:** I put it live using GitHub Pages. The steps are in the Deployment section.

## Credits
- Photos are from [Pexels](https://www.pexels.com)
- Bootstrap documentation was used for the navbar, cards and grid layout
- W3Schools was used to remind myself of CSS properties

## Future Improvements

- Add a page with session times and prices
- Add more photos to the gallery
- Add a map showing where the club meets

