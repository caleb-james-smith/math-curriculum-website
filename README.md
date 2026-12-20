# Math Curriculum Website

A static curriculum planning website for K–12, undergraduate, and graduate mathematics education. Browse default course tracks, then customize them by reordering, adding, or removing courses. Your changes are saved in the browser.

## Live Demo

**<https://caleb-james-smith.github.io/math-curriculum-website/>**

## Pages

| Page | Tracks available |
|---|---|
| K-12 | Regular, 1 Year Advanced, 2 Years Advanced |
| Undergraduate | 4-Year Plan, 3-Year Plan (1 year credit) |
| Graduate | Algebra & Number Theory, Analysis & Topology, Applied Math & Physics, Probability & Statistics |

## Running Locally

No build step required. Serve the website with a static server and specify the port number (here, we are using port 8000):

```bash
# Python
python3 -m http.server 8000

# Node (npx)
npx serve -l 8000
```

Then visit http://localhost:8000.

## Deploying to GitHub Pages

1. Push your changes to the `main` branch.
2. In the repository on GitHub, go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**, choose `main`, and set the folder to `/ (root)`.
4. Save. GitHub Pages will publish the site at `https://<username>.github.io/<repo>/`.

## Editing Default Curriculum Content

Default course data lives in the `data/` folder, with one JSON file per page:

| Page | File |
|---|---|
| K-12 | `data/k12.json` |
| Undergraduate | `data/undergrad.json` |
| Graduate | `data/grad.json` |

Each file maps track IDs to tracks. A track has a `groups` array (grade bands or years), and each group has a `courses` array:

```json
{
  "regular": {
    "label": "Regular",
    "description": "Short track description.",
    "groups": [
      {
        "id": "g-elem",
        "label": "Elementary School",
        "subtitle": "Grades K–5",
        "courses": [
          { "id": "k12-r-1", "name": "Course Name", "description": "Short description." }
        ]
      }
    ]
  }
}
```

Add, remove, or reorder entries in `courses` to change the defaults. Keep `id` values unique within a track. JSON does not allow comments or trailing commas.

> **Note:** Editing these files only affects the defaults shown to first-time visitors or after "Reset to Default". Existing localStorage saves are not affected until the user resets.

## Customizing the Site

- **Colors / theme**: Edit the CSS custom properties at the top of `css/style.css`.
- **Adding a new track**: Add an entry to the appropriate file in `data/`, then add a tab button in the corresponding HTML file.
- **Adding a new level page**: Create a new HTML file following the pattern of `k12.html`, add its data as `data/<page>.json` (matching the page name passed to `initCurriculum`), and link it from `index.html`.
