# Bubble Rock Studio website: notes for Claude

Plain HTML and CSS served by GitHub Pages at https://bubblerockstudio.github.io/.
No build step: edit the files and push to `main`; Pages deploys in about a minute.

- `index.html`: studio home (apps list, about the name, contact).
- `ninetrail/`: Ninetrail's support page (`index.html`) and privacy policy
  (`privacy.html`). App Store Connect links to both, so keep these URLs stable.
- `style.css` (light and dark).
- `logo.svg`: the studio logo (rounded corners), used in the header and as the favicon:
  the view from South Bubble's summit: a lumpy (not round) Bubble Rock on the pink-granite
  ledge, Jordan Pond below between the mountains, and the ocean with islands on the horizon. `logo.png` is the square 1000×1000 version
  used as the GitHub organization's profile picture.

Rules:
- Public identity is Bubble Rock Studio, contact `bubblerockstudio.support@gmail.com`.
  Never add the owner's legal name, personal email, personal GitHub username or address.
- Author commits as `Bubble Rock Studio <bubblerockstudio.support@gmail.com>`.
- The name comes from Bubble Rock in Acadia National Park. Use US spelling.
- A new app gets its own folder (`<app>/index.html`, `<app>/privacy.html`, `<app>/icon.png`)
  and a card on the home page.
- Privacy policies must stay true to what each app actually does.
- An app not yet on the App Store shows "Coming soon to iPhone" on its home-page card
  (`<span class="soon">`). Remove it on that app's release day.
