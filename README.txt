TATTV 20th Edition website (static site)
=========================================
index.html   -> the whole website (HTML + CSS + JavaScript)
images/      -> all photos and logos
assets/      -> the Nirmaan theme video

No build step needed. Deploy this folder as-is (Vercel: Framework Preset = "Other", Root Directory = this folder).

Common edits (all near the top of the <script> in index.html):
  EVENT_DATE, REG_URL, TRAILER_EMBED, PRICES, GLIMPSES, SUBTHEMES, VERT (team), LIN (LinkedIn links)
