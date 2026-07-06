# Frontend Mentor - Social Links Profile Solution

This is my solution to the [Social Links Profile Challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). The goal of this challenge was to build a responsive social profile card using only HTML and CSS while closely matching the provided design.

---

## Table of Contents

- [Overview](#overview)
  - [The Challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My Process](#my-process)
  - [Built With](#built-with)
  - [What I Learned](#what-i-learned)
  - [Continued Development](#continued-development)
  - [Useful Resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

---

## Overview

### The Challenge

Users should be able to:

- View the optimal layout depending on their device's screen size.
- See hover and focus states for all interactive elements.
- Navigate the social media buttons easily.

### Screenshot

![Social Links Profile](./preview.PNG)

> Save your project screenshot as  in the root folder of your project.

### Links

- Solution URL: https://www.frontendmentor.io/solutions/add-your-solution-link-here
- Live Site URL: https://rotjingshirtong2020.github.io/social-links-profile/

---

# My Process

## Built With

- Semantic HTML5
- CSS3
- Flexbox
- Responsive Design
- Mobile-first workflow
- Google Fonts (Inter)

---

## What I Learned

This project strengthened my understanding of responsive layouts using Flexbox and CSS media queries. I also learned how to create interactive buttons with hover effects and build a clean card layout centered on the page.

One HTML structure I'm proud of is:

```html
<div class="card">
    <img src="assets/images/avatar-jessica.jpeg" alt="Jessica Randall">

    <h1>Jessica Randall</h1>

    <p class="location">London, United Kingdom</p>

    <p class="bio">
        "Front-end developer and avid reader."
    </p>

    <a href="#">GitHub</a>
    <a href="#">Frontend Mentor</a>
    <a href="#">LinkedIn</a>
    <a href="#">Twitter</a>
    <a href="#">Instagram</a>
</div>
```

One CSS technique I found particularly useful was centering the card using Flexbox:

```css
body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```

I also learned how to create smooth hover effects using CSS transitions.

```css
.social-links a:hover {
    background: hsl(75, 94%, 57%);
    color: hsl(0, 0%, 8%);
    transition: 0.3s ease;
}
```

---

## Continued Development

Going forward, I would like to continue improving my skills in:

- CSS Grid
- Responsive web design
- CSS animations and transitions
- Accessibility best practices
- JavaScript for interactive web applications
- Building more Frontend Mentor challenges

---

## Useful Resources

- [Frontend Mentor](https://www.frontendmentor.io/) - Challenge platform and design files.
- [MDN Web Docs](https://developer.mozilla.org/) - Excellent documentation for HTML and CSS.
- [CSS Tricks Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Helped me understand Flexbox layouts.
- [Google Fonts](https://fonts.google.com/) - Used to import the Inter font.

---

## AI Collaboration

During this project, I used **ChatGPT** as an AI assistant to improve my workflow.

### AI tools used

- ChatGPT

### How AI was used

- Explaining HTML and CSS concepts.
- Helping structure the project.
- Improving responsive design.
- Debugging layout issues.
- Creating clean and organized CSS.
- Generating this README documentation.

### Experience

Using AI made development faster and helped me better understand CSS layouts and responsive design. I still wrote, tested, and modified the code to understand how everything worked.

---

# Author

**Name:** Rotjing Shirtong

- GitHub: https://github.com/rotjingshirtong2020
- Frontend Mentor: https://www.frontendmentor.io/profile/rotjingshirtong2020

---

# Acknowledgments

Thanks to Frontend Mentor for providing realistic frontend challenges that help developers improve their skills.

Special thanks to OpenAI's ChatGPT for providing guidance, explanations, debugging assistance, and responsive design suggestions throughout this project.