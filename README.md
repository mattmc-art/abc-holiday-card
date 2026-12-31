# A&BC holiday card

The Arts & Business Council of Greater Boston 2026 year-in-review card. One static
page, served by DigitalOcean App Platform at holiday.artsandbusinesscouncil.org.

Current: v1.0, "the road" — the copy is Jim Grace's November 19th appeal letter beat
for beat, over eight credited photographs from the A&BC and property archives, with
Jill McEvoy's building drawings and the same logo set as the mailed letter.

Built from ../mock (tmpl-story.html + story_data.py + build-story.py). index.html here
is the generated `story-live.html`, which is the same page without the draft bar.

A git-URL source does NOT auto-deploy on push: after pushing, force a build with
POST /v2/apps/<app-id>/deployments {"force_build": true}.
