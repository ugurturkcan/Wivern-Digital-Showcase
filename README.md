<a href="https://wivern-digital.vercel.app"><img src="assets/hero.webp" width="100%" alt="Wivern Digital: a dark-fantasy storefront for an AI avatar studio, with a live 3D character at its heart"></a>

<h3 align="center">What if an AI studio felt less like software and more like a guild?</h3>

<p align="center">
  <a href="https://wivern-digital.vercel.app"><b>Enter the workshop</b></a>
  &nbsp;·&nbsp;
  <a href="https://wivern-digital.vercel.app/viewer"><b>Meet the avatar in 3D</b></a>
</p>

## Step off the street, into the workshop

Most AI products look alike: white page, purple gradient, chat box. Wivern Digital makes AI avatars, and wanted a world of its own.

So the site opens on a rain-soaked cobblestone street. Candlelight flickers, fog drifts past the sign, and behind the door a guild of avatarists is at work. Services become commissions, team roles become ranks, and the characters are waiting to be met.

<img src="assets/specimens.webp" width="100%" alt="Four avatar characters: Sylph, Magus, Duskweaver and Ignis">

## Don't just look at the avatar. Walk around her.

The centrepiece is a real-time 3D character, running in the browser with nothing to install. Turn her, move closer, and touch a hotspot to open the prompt written for that detail.

<a href="https://wivern-digital.vercel.app/viewer"><img src="assets/demo.webp" width="100%" alt="Demo: the avatar rotates, then the camera flies to three hotspots and opens a panel for each"></a>

<img src="assets/viewer.webp" width="100%" alt="The three hotspots of the 3D viewer with their prompt panels">

## One world, every page

From the first screen to the legal notes, the site speaks in one voice: 12 pages, plus the full-screen viewer.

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

## About the project

I designed and built this front end during my internship with Wivern Digital, starting from the founder's brand brief and copy.

It is a front-end project: commission buttons open an email, and the energy monitor in the viewer shows simulated values.

<p align="center"><b>Uğur Türkcan</b> · <a href="https://github.com/ugurturkcan">GitHub</a></p>

---

<p align="center"><sub>This is a showcase repository. The Wivern Digital name, logo and copy belong to their owner.<br>Characters and scenes are AI-generated and do not depict real people.</sub></p>
