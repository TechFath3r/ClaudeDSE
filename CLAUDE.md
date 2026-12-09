I need a new website making for my small (I am the only employee) Phone / laptop / computer electronics repair business. Our current website is at [dannstarr.co.uk](www.dannstarr.co.uk) but is over 13 years old and severely needs an overhaul. DSLogo.png is my business logo, which should also be used as a favicon.

I want to also emphasise that we offer bespoke web design and management services, as well as custom software development for businesses.

The site should be fast, modern, and optimised for the latest SEO best practices. It should make smart use of css animations where appropriate. I'd like a light and a dark mode which visitors can toggle from the nav bar. It's design should be in line with a modern computer tech company, but also give a friendly approachable family friendly feel - our local customers are our friends. I'd like a news / blog area where I can make regular updates or articles. Our front page should prominently display our opening times (Mon-Fri 1000-1800, Saturday 1000-1500, Sundays closed, our contact number (07907830976) and our address (61 Rotten Row, Pinchbeck, PE11 3RQ) and email address (dannstarrelectronics@gmail.com) we should feature a "book a repair" button which points here: https://app.repairkeeper.co.uk/enquire/dannstarr-electronics

I'd like to explore smart ways in which I can lay out my pricing for our most common repairs, and be able to easily update them, perhaps via an external file? i'd like to know what options I have in that regard.

I would like to host it for free via github pages, but it should be built for future plugins such as an AI chatbot (we will build as it's own standalone project that we can integrate into any website) maybe a store, and later possibly even our own custom calendar booking app that we build and host ourselves (which will have the ability to be used by other developers in their projects too)

Ask me any questions you feel would help you get the best tailored website for me, and for any additional information that you'd like me to provide.

---

## Workflow Principles

Follow these when working on this project:

- **Plan first** for non-trivial tasks (3+ steps, architecture decisions, multiple files). Write the plan, get alignment, then execute.
- **Re-plan when stuck.** If something goes sideways mid-task, stop, reassess, and update the plan rather than hacking around the problem.
- **Use subagents freely** for research, exploration, and parallel analysis. Don't clog the main context with exploratory reads.
- **Verify before marking done.** Check diffs, run the build, review logs. Don't assume it worked — confirm it.
- **Keep it simple.** Prefer straightforward, elegant solutions. Avoid hacks, unnecessary abstractions, and overengineering. Three similar lines beats a premature abstraction.
- **Fix bugs end-to-end.** When the path to root cause is clear, investigate and fix properly rather than patching symptoms.
- **Learn from corrections.** When Dan corrects your approach, remember why so you don't repeat the same mistake.

---

## Updating Repair Prices (must do both steps)

Prices live in `src/data/repairs.yaml`. Every price row's **Book** button deep-links to the separate shop
(`shop.dannstarr.co.uk/book/<category>/<device>/<repair>/<tier>`, repo `TechFath3r/DSEWebstore`,
local checkout `../DSEWebstore`). The shop only accepts slugs it finds in its own copy of the catalogue,
`DSEWebstore/data/repair-booking-catalogue.json`. If you update the YAML but not the shop's copy, new or
renamed rows show a Book button that lands on "This repair isn't available to book online".

1. **Edit `src/data/repairs.yaml`** (on an up-to-date `main`). Use the existing structure: a `price`, `tiers`
   (`label` + `price`), or `quote: true`. Re-use existing tier labels where they mean the same thing
   (e.g. "Used original screen"). Booking slugs come from the repair name and tier label, so renaming a
   repair or tier changes its link too.
2. **Check:** `npm test` and `npm run build` must pass. The build fails on duplicate booking slugs.
3. **Regenerate the catalogue for the shop**, with the booking base URL set so `bookingUrl` is filled in:
   ```bash
   cd ../DSEWebstore && git checkout main && git pull --ff-only && cd ../ClaudeDSE
   PUBLIC_BOOKING_BASE_URL=https://shop.dannstarr.co.uk/book npm run build
   python3 -m json.tool --indent 2 --no-ensure-ascii dist/repair-booking-catalogue.json > ../DSEWebstore/data/repair-booking-catalogue.json
   truncate -s -1 ../DSEWebstore/data/repair-booking-catalogue.json   # file has no trailing newline
   ```
   Check `git -C ../DSEWebstore diff`: it should show only your changes plus `generatedAt`.
   Anything else means the shop copy had drifted. Look into it before committing.
4. **Push both repos to `main`** (each deploys automatically): ClaudeDSE → GitHub Pages, DSEWebstore → the shop.
   Use matching commit messages, e.g. "Add X" / "Add X booking option".
5. **Verify live** once both deploys finish: open the new row's Book link
   (`https://shop.dannstarr.co.uk/book/<bookingSlug>`). It should show "Book your repair" with the right price.
