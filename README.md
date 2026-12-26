<a href="https://wivern-digital.vercel.app"><img src="assets/hero.webp" width="100%" alt="Wivern Digital: a dark-fantasy storefront for an AI avatar studio, with a live 3D character at its heart"></a>

<h3 align="center">Website design and development for an AI avatar studio</h3>

<p align="center">
  <a href="https://wivern-digital.vercel.app"><b>Visit the website</b></a>
  &nbsp;·&nbsp;
  <a href="https://wivern-digital.vercel.app/viewer"><b>Open the 3D viewer</b></a>
</p>

## The design

Wivern Digital creates AI avatars for companies and individuals. I designed its website around the studio's identity: a medieval guild that works with modern technology.

That identity shapes every screen. The home page is set on a candlelit street with drifting fog, plans are presented as commissions, and each avatar has its own name and character. Dark surfaces, gold details and classical lettering hold it all together.

<img src="assets/specimens.webp" width="100%" alt="Four avatar characters: Sylph, Magus, Duskweaver and Ignis">

## An avatar you can explore in 3D

I designed the viewer so visitors can experience an avatar instead of only reading about one. Rotate her, zoom in, and select a hotspot: the camera moves to that detail and opens its prompt.

<a href="https://wivern-digital.vercel.app/viewer"><img src="assets/demo.webp" width="100%" alt="Demo: the avatar rotates, then the camera flies to three hotspots and opens a panel for each"></a>

<img src="assets/viewer.webp" width="100%" alt="The three hotspots of the 3D viewer with their prompt panels">

## A complete design system

Color, typography, cards, buttons and motion follow the same rules across 12 pages and the full-screen viewer, on desktop and mobile.

<img src="assets/pages.webp" width="100%" alt="A wall of screens from the site: home, guild, process, commissions and ecology fund">

<img src="assets/system.webp" width="100%" alt="Design system: ink, alchemical gold and parchment, set in Cinzel and Inter, with a pricing card and a rank card">

<img src="assets/mobile.webp" width="100%" alt="Home, menu and pricing on mobile">

## Under the hood

| | |
| --- | --- |
| **Framework** | Next.js 16, React 19, TypeScript |
| **3D** | Three.js, React Three Fiber, drei |
| **Interface** | Tailwind CSS 4, Framer Motion |
| **Testing** | Vitest, Testing Library, Playwright |

- **The 3D waits its turn.** On the home page, the 3D viewer loads separately and mounts only as it nears the screen.
- **The camera makes room.** When a panel opens, the camera reframes the character beside it on desktop and above it on mobile.

## My work

Wivern Digital needed a website for its AI avatar studio. I took on the project and delivered the **website design, the interface, the interactive 3D experience and the front-end development.**

<p align="center"><b>Designed and built by Uğur Türkcan</b><br><a href="https://github.com/ugurturkcan">GitHub</a></p>

---

<p align="center"><sub>This is a showcase repository. Commissions are handled by email, and the energy readings in the viewer are simulated.<br>The Wivern Digital name, logo and copy belong to their owner.<br>Characters and scenes are AI-generated and do not depict real people.</sub></p>
