<div align="center">

# Cockroach Janta Party (CJP)

**Voice of the Lazy & Unemployed.**

A satirical political movement website archive inspired by the rapid rise of the Cockroach Janta Party (CJP), one of India's most talked-about internet-born youth movements.

![Hackatime](https://hackatime.hackclub.com/api/v1/badge/U0B4TE3MN1G/Senvor/Cockroach-Janta-Party)

**[Website](https://cockroachjantaparty.senvor.dev/)**

<a href="https://cockroachjantaparty.senvor.dev/"><img src="screenshots/hero-section.png" alt="CJP landing page" width="800" /></a>

</div>

---

## What is it?

This is a fan-made Archive site for the Cockroach Janta Party. It tells the story of how the movement started, shows its manifesto, lists its on-the-ground protests and links out to the official site, the petition and the socials.

It's two pages. **Home** (`index.html`) has the landing section, the origin story, the manifesto and contact info. **Protests** (`protest.html`) lists the protests with dates, times, places and status.

Instead of making it feel like a modern website, I tried to make it feel Papery and Aesthetic.

## Why I Built It

I wanted to start something, then this movement started and I supported it too, so I built this to show my support.

## Features

- **Paper-style design** inspired by the original website, with poster cards, a scrolling ribbon and a "Certified Cockroach" stamp.
- **Three chapters**: Origination (a timeline from 15 May 2026), Manifesto (5 points) and Contact.
- **Typewriter titles**: the chapter labels type themselves out when you scroll to them.
- **Stamp animation** on the manifesto that shows up once it's in view.
- **Protests page** with 7 completed protests across Pune, Lucknow, Amritsar, Hyderabad, Bangalore, Jaipur and Delhi.
- **Official links** to join, volunteer, the official site and the petition to sack the education minister.
- **Hidden easter egg**: click the logo 5 times to open a secret "Cockroach Dossier".
- **Responsive** layout for phones.

<div align="center">
  <img src="screenshots/origin-board.png" alt="Origination timeline posters" width="800" />
  <br/>
  <i>Chapter One: how it all started.</i>
</div>

<br/>

<div align="center">
  <img src="screenshots/protest-page.png" alt="Protests and actions page" width="800" />
  <br/>
  <i>The protests page.</i>
</div>

## How to Use It

1. Open the live preview
2. Use **Origin**, **Manifesto** and **Contact** in the top bar to jump around
3. Hit **Upcoming Protests** to see the protests page
4. Try clicking the logo a few times...

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Edge or Safari)
- That's it. It's plain HTML, CSS and JavaScript, so there's nothing to install.

### Installing

```
git clone https://github.com/Senvor/Cockroach-Janta-Party.git
cd Cockroach-Janta-Party
```

There's no build step and no packages.

### Running it

- The quickest way is the live preview at https://cockroachjantaparty.senvor.dev/
- To run it locally, open `public/index.html` in your browser.

## Help

- Typewriter titles or the stamp not showing? Scroll the section into view, they only play once you get there.
- Page looks broken? Make sure you opened `public/index.html` from inside the `public/` folder, so the styles and images load.
- Can't find the dossier? Click the logo 5 times in a row.

## Tech Stack

- **HTML** - the two pages
- **CSS** - the papery look, poster cards, ribbon and animations
- **JavaScript** - typewriter titles, the stamp animation and the easter egg
- **GitHub Pages + GitHub Actions** - hosting at [cockroachjantaparty.senvor.dev](https://cockroachjantaparty.senvor.dev/), with a workflow that publishes the `public/` folder on every push to `main`

## Project Structure

```
Cockroach-Janta-Party/
├── public/
│   ├── index.html     # landing page, origin, manifesto, contact
│   ├── protest.html   # protests page
│   ├── style.css      # all the styling
│   ├── script.js      # typewriter titles, stamp, easter egg
│   └── assets/        # logo, cockroach art, founder photo
├── screenshots/       # README screenshots
├── LICENSE
└── .github/workflows/pages.yml  # deploy to GitHub Pages
```

## What I Learned

- Advanced CSS layouts
- Responsive design techniques
- Visual storytelling through UI
- Some JavaScript

## AI Usage

<!-- TODO: one or two lines on how you used AI here -->

## Disclaimer

This project is an archive of the original CJP (Cockroach Janta Party) members and actions.

All trademarks, logos, names, and references belong to their respective owners.

## License

This project is licensed under the [MIT License](LICENSE). You're free to use, modify, and share it, as long as the original copyright notice is kept.
