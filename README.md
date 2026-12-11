# appstudiodesign.com

Static site for App Studio Design, served by GitHub Pages from the public repo
https://github.com/loveiirun/appstudiodesign-site (branch `main`, root folder) with the custom
domain `appstudiodesign.com` (see the `CNAME` file). Keep this folder and that repo in sync.
No build step: plain HTML and CSS, no trackers, no analytics, no forms.

Pages:
- https://appstudiodesign.com/  (studio home page with the app grid)
- https://appstudiodesign.com/hotelcircuit/  (HotelCircuit landing page)
- https://appstudiodesign.com/hotelcircuit/privacy.html  (App Store "Privacy Policy URL")
- https://appstudiodesign.com/hotelcircuit/support.html  (App Store "Support URL")
- https://appstudiodesign.com/pantryai/  (PantryAI coming-soon page)
- https://appstudiodesign.com/iron-meridian/  (Iron Meridian coming-soon page)

The app links to the privacy and support URLs from Profile > About. Do not move or rename them.

## Adding a new app

1. Create a folder with a short lowercase slug, e.g. `new-app/`, and add `new-app/index.html`.
   Copy `pantryai/index.html` as a starting point for a coming-soon page.
2. Add a card to the app grid in `index.html`, before the dashed "More apps" placeholder card:

   ```html
   <article class="card">
     <div class="card-top">
       <div class="app-icon">
         <!-- optional inline SVG icon -->
       </div>
       <div>
         <h3><a href="/new-app/">New App</a></h3>
         <p class="kind">Category &middot; iPhone</p>
       </div>
     </div>
     <span class="badge planned" style="align-self:flex-start">Coming soon</span>
     <p class="desc">One-line description.</p>
     <div class="links"><a href="/new-app/">Learn more &rarr;</a></div>
   </article>
   ```

3. Optional color: add a tint class in `style.css` (`--a` and `--b` set the icon gradient), or
   set `style="--a:#...; --b:#..."` on the card. Without one, the card uses the gray placeholder colors.
4. Use `badge soon` for "Coming soon to the App Store" and `badge planned` for "Coming soon".
   Add `featured` to a card to make it span the full row.
