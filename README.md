# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

View the profile card on both desktop and mobile screens

See hover states on all interactive social links

Experience a clean, centered layout without scrolling issues

Enjoy a responsive design built using a desktop-first approach

This project recreates a simple, stylish link-in-bio card with a profile picture, name, location, and 5 social links.

### Screenshot

![Screenshot](./screenshot.jpg)



### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

Semantic HTML5

- CSS3 (Flexbox, custom properties, responsive media queries)

- Desktop-first workflow

- Google Fonts – Inter

### What I learned

While building this project, I strengthened my understanding of:

- Centering layouts using Flexbox

- How to convert a desktop-first layout into a responsive mobile UI

- Using media queries effectively (max-width)

- Managing overflow and spacing to avoid unwanted scrolling

- Creating reusable button-like components for social links

Here’s a small snippet showing a key part of the mobile responsiveness:

```css
@media screen and (max-width: 480px) {
  section {
    width: 100%;
    margin: 0;
    border-radius: 0;
    padding: 2rem 1.5rem;
  }

  .Github,
  .Mentor,
  .Linkedin,
  .Twitter,
  .Instagram {
    width: 100%;
  }
}
```

### Continued development

In future projects, I want to keep improving on:

- Creating reusable CSS components

- Adding animations and hover effects more smoothly

- Improving accessibility (ARIA labels, focus states)

- Exploring CSS Grid for more complex layouts

### Useful resources

- [Frontend Mentor](https://www.frontendmentor.io/) - Great platform for improving HTML/CSS skills


## Author

- GitHub - [HARDEYSHOLAR68](https://github.com/HARDEYSHOLAR68)
- Frontend Mentor - [@HARDEYSHOLAR68](https://www.frontendmentor.io/profile/HARDEYSHOLAR68)
- Linkedin - [Adeoye Adesola](www.linkedin.com/in/adeoye-adesola-749001337)
- livesite [https://adesola-social-links-profile.netlify.app/]


## Acknowledgments

Big thanks to Frontend Mentor for providing this challenge template.
Also thanks to all the developers whose helpful discussions inspired solutions throughout the project.

