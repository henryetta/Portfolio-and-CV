# Osaruiyobo Giwa — Portfolio

Academic portfolio hosted on GitHub Pages.

## Folder structure

```
index.html                  Home page
Osaruiyobo_Giwa_CV.pdf      CV (Download CV button)
assets/project.css          Styling for project pages
projects/*.html             One case-study page per project
images/<project>/           Your photos and screenshots for each project
```

## Adding your project images

Put images in the matching folder with these exact names (JPG):

| Project | Folder |
|---|---|
| GrowthForest | `images/growthforest/` |
| BuddyMove | `images/buddymove/` |
| PET Bottle Label Remover | `images/pet-label-remover/` |
| LocaSort | `images/locasort/` |
| Conversational AV Onboarding in VR | `images/av-onboarding-vr/` |
| I-BB Barrier Rubric Tool | `images/ibb-rubric/` |
| Visible Consent | `images/visible-consent/` |

- `cover.jpg` — main image (shown on the home page card and at the top of the project page). Landscape, ideally 1600 × 900.
- `1.jpg`, `2.jpg`, `3.jpg`, `4.jpg` — optional gallery images on the project page. Any missing ones are simply hidden.

Profile photo: save as `photo.jpg` in the top folder, then in `index.html` replace `<span class="initials">OG</span>` with `<img src="photo.jpg" alt="Osaruiyobo Giwa">`.

GrowthForest and Visible Consent show their live Figma prototypes, and LocaSort shows its YouTube demo, so they don't need a cover image (gallery images are still optional).

## Publishing

1. Create a public repository named `<your-username>.github.io`.
2. Upload everything in this folder (keep the folder structure).
3. Settings → Pages → Deploy from branch `main`, folder `/ (root)`.
4. The site goes live at `https://<your-username>.github.io`.
