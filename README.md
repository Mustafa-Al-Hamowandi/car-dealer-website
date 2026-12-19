# Blue Horizon Auto

A multi-page website for a fictional used-car dealership, built with HTML, CSS and JavaScript.

This was a class project from my undergraduate degree at the **University of Colorado Denver** (2022). I have since revisited it to fix bugs, modernize the layout and make it responsive.

## Screenshots

### Home
![Home page](images/home.jpeg)

### Products with wish list
![Products page with wish list](images/products.jpeg)

### About Us
![About Us page](images/about.jpeg)

### Contact Us
![Contact Us page](images/contact.jpeg)

## Features

- **Four pages:** Home, Products, About Us and Contact Us, with shared navigation that highlights the current page.
- **Wish list (JavaScript):** on the Products page, visitors can add cars to a wish list and remove them again. The script handles click events, builds page elements dynamically and keeps track of what has been added so the same car can't be added twice.
- **Responsive layout:** CSS Grid and Flexbox adapt the pages to desktop and mobile screens.
- **Styled contact form:** a demo form with labeled fields and browser validation. It does not send any data.

## Built with

- HTML5 (semantic elements such as `header`, `nav`, `main`, `section`, `aside`, `footer`)
- CSS3 (Grid, Flexbox, custom properties, media queries)
- JavaScript (DOM manipulation and event handling, no libraries)

## Project structure

```
├── index.html        Home page
├── products.html     Inventory and wish list
├── about.html        About page and team
├── contact.html      Contact page and demo form
├── style1.css        Main styles
├── layout_style.css  Products page grid layout
├── base.css          Basic reset
├── wishlist.js       Wish list logic
└── images/           SVG illustrations and README screenshots
```

## Run locally

No build step is needed. Download or clone the repository and open `index.html` in a browser.

## Notes

- Blue Horizon Auto is a fictional business. All names, addresses, phone numbers and email addresses are made up.
- The illustrations in `images/` are original SVG artwork created with AI assistance.

## Author

Copyright 2022 by Mustafa Al Hamowandi