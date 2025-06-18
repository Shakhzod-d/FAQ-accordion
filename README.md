# Frontend Mentor - FAQ accordion solution

This is a solution to the [FAQ accordion challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/faq-accordion-wyfFdeBwBz). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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


## Overview
A simple accordion faqs page qith plain html, css and a little bit of javascript


### Screenshot

![](./screenshot.png)


### Links

- Solution URL: [Github Url Solution](https://github.com/Yaseeru/faq-accordion)
- Live Site URL: [Netlify Live Site](https://faq-accordion-main-solution.netlify.app)

## My process


### Built with

- Semantic HTML5 markup
- CSS custom properties
- Javascript


### What I learned

i learnt how to change the icon img on click using JS

```js
headers.forEach(header => {
     header.addEventListener("click", () => {
          const item = header.parentElement;
          const icon = header.querySelector("img");

          // Toggle this item
          const isActive = item.classList.contains("active");
          item.classList.toggle("active");

          // Reset all icons and close other items
          document.querySelectorAll(".accordion-item").forEach(other => {
               if (other !== item) {
                    other.classList.remove("active");
                    const otherIcon = other.querySelector(".accordion-header img");
                    if (otherIcon) {
                         otherIcon.src = "assets/images/icon-plus.svg";
                    }
               }
          });

          // Change the icon depending on the new state
          if (icon) {
               icon.src = isActive
                    ? "assets/images/icon-plus.svg"
                    : "assets/images/icon-minus.svg";
          }
     });
});
```


### Continued development


### Useful resources


## Author

- Website - [Abdulhamid Abddullahi Sulaiman](https://abdulhamidsportfolio.netlify.app/)
- Frontend Mentor - [@Yaseeru](https://www.frontendmentor.io/profile/Yaseeru)
- Github - [@Yaseeru](https://www.github.com/Yaseeru)


## Acknowledgments