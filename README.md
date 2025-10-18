# Frontend Mentor - Fylo data storage component solution

This is a solution to the [Fylo data storage component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/fylo-data-storage-component-1dZPRbV5n). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

#### Mobile design
![Mobile design](./images/finished_product/mobile-design.png)

#### Desktop design
![Desktop design](./images/finished_product/desktop-design.png)

### Links

- Live Site URL: [Github pages](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

I have learned how to use clip-path: path().  
This is a quite difficult syntax, which took me a while to get.  
Everything is described in coordinates using a carthesian coordinate system  
- X positive - right
- Y positive - down

Once all the necessary points have been established the user can choose to implement a linear interpolation or an arc.
- L : Linear
- A : Arc - this has some required parameters
  - rx - radius in X-direction
  - ry - radius in Y-direction
  - x-axis-rotation - kept at 0
  - large-arc-flag - kept at 0
  - sweep flag - kept at 0 (will make change the shape of the arc (concave, convex))

Everything that can be found on the internet uses Polygon for this eg. the following website allowed for making [CSS clip-paths](https://bennettfeely.com/clippy/). But since this would not allow curves in between I haven't used the polygon function.

Also I have learned that working with the "meter" HTML5 element, is quite difficult.  
This because it does not allow for very much styling which is at an acceptable level.  
Therefore, I have opted to use divs to create the progressbar.

I have also included a small animation for filling up the progressbar to it's value.

## Author

- Frontend Mentor - [@elias-jacqmotte](https://www.frontendmentor.io/profile/elias-jacqmotte)

