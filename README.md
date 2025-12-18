Frontend Mentor - CSolution

This is a solution to the Recipe Page challenge on Frontend Mentor
. Frontend Mentor challenges help you improve your coding skills by building realistic projects.

Table of Contents

Overview

The challenge

Screenshot

Links

My Process

Built With

What I Learned

Continued Development

Useful Resources

Author

Acknowledgments

Overview
The challenge

The challenge was to build a responsive recipe page using semantic HTML and modern CSS, based on a given design. Users should be able to view the recipe, ingredients, instructions, and nutritional information on desktop and mobile devices.

Key requirements:

Responsive layout (mobile-first)

Flexbox and/or Grid layout for sections

Typography with Google Fonts and custom fonts

Proper spacing, margins, and padding

Nutritional table aligned consistently

Screenshot

Note: Screenshot taken from browser on mobile and desktop widths to verify responsiveness.

Links

Solution URL: https://your-solution-url.com

Live Site URL: https://your-live-site-url.com

My Process
Built With

Semantic HTML5

CSS (Flexbox, CSS Grid, responsive media queries)

Google Fonts and custom font-face integration

Mobile-first workflow

Optional JS frameworks for future projects (React, Next.js, Styled Components)

What I Learned

During this project, I faced and overcame a few key CSS challenges:

width: calc(100% + 3rem)

Used to make the image touch the edges of the screen while compensating for container padding.

100% = container width, + 3rem = combined left and right padding of the parent.

Negative margins pull the image outward without breaking the layout.

Flexbox alignment

.table-list used display: flex.

flex-grow: 1 on .nutrient allowed the nutrient name to expand and align properly with values.

flex-basis: 30% on .mass set an initial width for nutrient values, maintaining consistent spacing.

min-width vs max-width

Learned that max-width is safer for layouts, while min-width can cause horizontal scroll on smaller screens.

Responsive media queries

Originally confused with 375px as a breakpoint. Learned to use broader ranges like max-width: 720px to accommodate more devices.

Testing in DevTools is essential for accurate responsiveness.

Typography

Integration of Google Fonts and local custom fonts using @font-face.

Learned font-weight ranges and how optical sizing affects rendering.

Continued Development

Experiment more with CSS Grid for tables and complex layouts.

Refine mobile-first patterns and breakpoints.

Practice flexbox alignment tricks like flex-grow and flex-basis for consistent column layouts.

Optimize responsive images and performance for real projects.

Useful Resources

Frontend Mentor Challenges
– Real-world project practice

CSS Tricks – Flexbox Guide
– Reference for flex properties

MDN Web Docs – calc()
– Understanding calc() usage in CSS

Google Fonts
– Font integration for web projects

Author

Name: Dzidolawo Henry Yayra

Frontend Mentor: @HenryDzidolawoYayra

Website: https://www.your-site.com

Twitter: @HenryDzidolawoYayra

Acknowledgments

Frontend Mentor for providing the challenge.

CSS Tricks and MDN documentation for helping me understand Flexbox and calc() solutions.

Inspiration from other solutions for nutrition table layout patterns.




# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

### Screenshot

![](./screenshot.jpg)

Add a screenshot of your solution. The easiest way to do this is to use Firefox to view your project, right-click the page and select "Take a Screenshot". You can choose either a full-height screenshot or a cropped one based on how long the page is. If it's very long, it might be best to crop it.

Alternatively, you can use a tool like [FireShot](https://getfireshot.com/) to take the screenshot. FireShot has a free option, so you don't need to purchase it.

Then crop/optimize/edit your image however you like, add it to your project, and update the file path in the image above.

**Note: Delete this note and the paragraphs above when you add your screenshot. If you prefer not to add a screenshot, feel free to remove this entire section.**

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- [React](https://reactjs.org/) - JS library
- [Next.js](https://nextjs.org/) - React framework
- [Styled Components](https://styled-components.com/) - For styles

**Note: These are just examples. Delete this note and replace the list above with your own choices**

### What I learned

Use this section to recap over some of your major learnings while working through this project. Writing these out and providing code samples of areas you want to highlight is a great way to reinforce your own knowledge.

To see how you can add code snippets, see below:

```html
<h1>Some HTML code I'm proud of</h1>
```

```css
.proud-of-this-css {
  color: papayawhip;
}
```

```js
const proudOfThisFunc = () => {
  console.log("🎉");
};
```

If you want more help with writing markdown, we'd recommend checking out [The Markdown Guide](https://www.markdownguide.org/) to learn more.

**Note: Delete this note and the content within this section and replace with your own learnings.**

### Continued development

Use this section to outline areas that you want to continue focusing on in future projects. These could be concepts you're still not completely comfortable with or techniques you found useful that you want to refine and perfect.

**Note: Delete this note and the content within this section and replace with your own plans for continued development.**

### Useful resources

- [Example resource 1](https://www.example.com) - This helped me for XYZ reason. I really liked this pattern and will use it going forward.
- [Example resource 2](https://www.example.com) - This is an amazing article which helped me finally understand XYZ. I'd recommend it to anyone still learning this concept.

**Note: Delete this note and replace the list above with resources that helped you during the challenge. These could come in handy for anyone viewing your solution or for yourself when you look back on this project in the future.**

## Author

- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@HenryDzidolawoYayra](https://www.frontendmentor.io/profile/HenryDzidolawoYayra)
- Twitter - [@HenryDzidolawoYayra](https://www.twitter.com/HenryDzidolawoYayra)

**Note: Delete this note and add/remove/edit lines above based on what links you'd like to share.**

## Acknowledgments

This is where you can give a hat tip to anyone who helped you out on this project. Perhaps you worked in a team or got some inspiration from someone else's solution. This is the perfect place to give them some credit.

**Note: Delete this note and edit this section's content as necessary. If you completed this challenge by yourself, feel free to delete this section entirely.**
