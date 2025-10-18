#  Testable Profile Card

A simple, accessible, and responsive **Profile Card** built with **HTML**, **CSS**, and **Vanilla JavaScript**.  
This project is part of **Frontend Wizards Stage 0** challenge — *Build a Testable Profile Card.*

---

## Task Overview

The goal is to create a **Profile Card component/page** that includes all the required elements, semantic HTML structure, accessibility features, and responsive design.

Every visible element includes a **data-testid** attribute for automated testing.

---


---

## Features

- ✅ Semantic HTML structure (`article`, `header`, `figure`, `nav`, `section`)
- ✅ Accessible (keyboard focusable links, alt text for images)
- ✅ Responsive (works well on mobile, tablet, and desktop)
- ✅ Displays current time in milliseconds (`Date.now()`)
- ✅ Uses `data-testid` attributes for all visible elements

---

## Required Elements

| Element | Description | `data-testid` |
|----------|--------------|----------------|
| Profile card | Root container | `test-profile-card` |
| Name | User’s full name | `test-user-name` |
| Bio | Short biography paragraph | `test-user-bio` |
| Current Time | Displayed in milliseconds | `test-user-time` |
| Avatar | User image with alt text | `test-user-avatar` |
| Social Links | List of social accounts | `test-user-social-links` |
| Hobbies | List of hobbies | `test-user-hobbies` |
| Dislikes | List of dislikes | `test-user-dislikes` |

---

## How It Works

- On page load, the script runs `Date.now()` and displays the current time in milliseconds.
- The time automatically updates every second.
- All social links open in a new tab with `rel="noopener noreferrer"` for security.
- The layout adjusts automatically for different screen sizes using **Flexbox** and media queries.

---

##  Avatar

To add your photo:
1. Place your image file (e.g., `myphoto.jpg`) in the project folder.
2. Update the image path in `index.html`:
   ```html
   <img src="myphoto.jpg" alt="Photo of Your Name" data-testid="test-user-avatar" />



