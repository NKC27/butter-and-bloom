# Butter & Bloom

A website for a made-up bespoke cake studio. The main feature is a cake designer: you pick the tiers, flavour, finish and colours, and a line drawing of the cake redraws itself while the price updates next to it. A booking diary then only lets you pick dates the studio could actually make that cake in time for.

**Live site:** https://butter-and-bloom-orpin.vercel.app

![The Butter & Bloom home page](docs/screenshots/hero.png)

This is a front-end demo. The studio, the prices, the reviews and the venues are all invented. You can create an account and go through the deposit checkout, but nothing is saved and no payment is taken. I've explained what it would take to make it real [further down](#if-it-were-a-real-business).

## Why I built it

I wanted to build something for a small business where the website does real work, not just look nice. Bespoke cakes suit that well. Every order is different, the price depends on a lot of choices, and the business can only take so many orders a week. So the site has to explain the process, give an honest estimate, and stop people booking dates the studio can't do.

I also wanted to see how far I could push the look with no images at all. Everything you see, including the cakes, the gold flourishes and the background pattern, is drawn with SVG and CSS.

## What it does

### Design your cake

Four short steps: size, flavour, look, and details. The drawing on the right is built from your choices. Add a tier and the cake gets taller. Change the icing colour or add sugar flowers and the drawing changes to match. The estimate updates as you go.

![Step three of the cake designer, showing finish options, colour swatches and the drawing of the cake](docs/screenshots/designer-look.png)

Below the drawing, a "commission dossier" sums everything up, with an itemised estimate and the deposit (30%) and balance worked out.

<p align="center">
  <img src="docs/screenshots/dossier.png" alt="The commission dossier, listing the chosen options and an estimated total of £2,060" width="380">
</p>

### The studio diary

The bigger the cake, the more notice the studio needs: two weeks for one tier, four for two, eight for three and ten for four. The calendar works this out from your design and locks every date before the earliest one it could make. If you go back and add a tier after picking a date that's now too soon, your date is cleared. It also shows the dates that matter once you've picked one: when the design is frozen and when the balance is due.

![The studio diary with a date selected, showing the timeline and key dates](docs/screenshots/diary.png)

### The collections

Three collections of example cakes. Clicking one opens a larger plate with the pieces in it.

![The Botanica collection opened in a pop-up](docs/screenshots/collection-detail.png)

### On a phone

The whole site works on small screens. The menu collapses into a button, and the designer steps stack two by two.

<p align="center">
  <img src="docs/screenshots/mobile-hero.png" alt="The home page on a phone" width="260">
  &nbsp;&nbsp;
  <img src="docs/screenshots/mobile-designer.png" alt="The cake designer on a phone" width="260">
</p>

## How it's built

- **React 18 and Vite.** No UI library, no router, and no CSS framework.
- **The cake drawing** is one React component, `Engraving`, that takes the tiers, colours, finish and decorations as props and returns an SVG. Each tier is a rectangle sized from its diameter, and each decoration (sugar flowers, lace, gold leaf, a chocolate drip, a macaron crown and so on) has its own drawing that gets added to the tiers. The same component draws the cakes in the hero, the collections and the designer.
- **The price** is worked out in one `useMemo` from the current choices: the price per tier by size, finish surcharges per tier, one-off decoration costs, a percentage for dietary adaptations (capped at 28%), and delivery. It returns the itemised lines as well as the total, so the dossier and the checkout always agree.
- **Lead times** come from the number of tiers. The calendar takes the earliest date as a prop and disables everything before it. Which dates show as taken is decided by a small rule that always gives the same answer for the same date, so the calendar doesn't change every time you reload. Mondays are closed.
- **Animations** fade sections in as you scroll, using `IntersectionObserver`. They're turned off for anyone who has reduced motion set on their device.
- **Payments.** The checkout's card fields are deliberately disabled. On a real site this would be Stripe's hosted card form, so card numbers never touch the studio's server.

Everything is in one file, `src/App.jsx`, at around 3,200 lines. That was a deliberate choice for a demo I wanted to hand over in one piece, but I wouldn't keep it that way on a real project. I'd split the data, the drawing, the designer and the diary into their own files.

## A bug worth mentioning

Below about 1,280px wide, every section except the hero sat right against the edge of the screen. On a phone the text touched the glass. Each section has two classes. `.mm-wrap` adds the side padding, and `.mm-sec` was written as `padding: 130px 0`, which sets the left and right padding back to zero. Because `.mm-sec` comes later in the stylesheet, it won. On a big monitor the content is centred, so you'd never notice. Changing it to `padding-block: 130px` fixed it.

Fixing that showed up two smaller problems in the designer on phones, which I fixed as well. The steps were wider than the screen, because the grid column wouldn't shrink below its content. And the size dropdowns cut the price off the end of each option.

## Running it locally

You need Node.js 18 or newer.

```bash
npm install
npm run dev
```

Then open the address it prints. To check the production build:

```bash
npm run build
npm run preview
```

The site is served from `/butter-and-bloom/` locally (so it also works on GitHub Pages) and from `/` on Vercel. That's set in `vite.config.js`.

## If it were a real business

It would need a back end for accounts, bookings and payments. I'd move it to Next.js with Postgres, use Stripe Checkout for the deposit, and send confirmation emails with Resend. The most important change would be to work the price out on the server, because right now anyone could change the total in their browser before checkout.

I've written up the details in the [editing and handover guide](docs/editing-guide.md). It covers where the prices, lead times and colours live, what content to replace before a real launch, and a suggested set-up with rough running costs.
