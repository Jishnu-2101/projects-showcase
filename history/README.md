# History of Network Evolution

[Live demo](https://jishnu-portfolio-21.vercel.app/demos/history/) · [Project page](https://jishnu-portfolio-21.vercel.app/work/history.html)

HTML · CSS · JavaScript · Chart.js

How did Japan move from university networks to widespread broadband? I built a five-page site where readers can follow a timeline or explore one topic in depth.

## Try it

Move the timeline slider on the homepage. Then explore the academic networks, internet providers, broadband and infrastructure pages using the main navigation.

## Architecture

I separated the timeline entries and institutional data from the page layouts. JavaScript loads the JSON, checks the data and populates the pages. Charts and a timeline give readers two ways to compare milestones.

```mermaid
flowchart LR
  A["JSON: Network milestones"] --> B["JavaScript: Load and validate"] --> C["HTML + Chart.js: Timeline and charts"]
```

## Screenshots

![Introduction to Japan’s internet history](history1.webp)

![Academic networks and key statistics](history2.webp)
