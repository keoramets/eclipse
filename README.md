# Solar Eclipse | April 8, 2024

[View live site](https://keoramets.github.io/eclipse/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

An event-day display for the four stages of the April 2024 solar eclipse, from first contact to the end of the eclipse.

[![Solar Eclipse | April 8, 2024 homepage](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/bf85e342d9e8867324977ae8ba4236f391b25b3c/docs/previews/eclipse.jpg)](https://keoramets.github.io/eclipse/)

## Try it

Read the four scheduled times as a record of the original event. The timers reuse the current calendar day, so they repeat daily and can become negative after each milestone.

## Implementation

Inline JavaScript in [index.html](index.html) compares the local clock with four fixed times and updates the display every second. This is a historical demo.

## Run locally

From the repository root, run `python -m http.server 8000` with Python 3 and open [localhost:8000](http://localhost:8000/).
