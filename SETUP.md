# Setting up

1. Click **Use this template**, then **Create a new repository**. Name it exactly your GitHub
   username and make it public.
2. Open the **Actions** tab, choose **Starforge** and click **Run workflow**.
3. Edit `techStack` and `links` in `starforge.config.json`, and the link row at the bottom of
   `README.md`. They start as examples.

## Your portrait

Add a picture to the repository, for example `assets/portrait.png`, and set
`"heroImage": "assets/portrait.png"` in `starforge.config.json`. A cut-out with a transparent
background under 300 KB works best. Without one, your initials are drawn. A picture in a public
repository is public.

`"heroText"` replaces the sentence on the hero with your own, up to 220 characters.

## Your quotes

`quotes.json` holds the quote of the day. One is picked each day, and every one is shown before any
repeats. Replace them with your own: each needs `text`, and may have `author` and `source`.

## Good to know

- The page follows GitHub's light and dark themes.
- Links inside an image cannot be clicked, so keep the text link row.
- A Starforge run always draws one 3D preset. This template draws it tiny and does not show it.
