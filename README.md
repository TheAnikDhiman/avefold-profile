# Anik Dhiman | Interactive profile card

A single-page profile built for the AveFold software engineering assignment. Switch between day and night to see the same pixel-art landscape under two different skies.

## Run locally

Open [index.html](./index.html) in a modern browser. The HTML, CSS, JavaScript and artwork are all in one file. No installation or build step is required.

To test clipboard access on localhost, run the following command from the project folder with Python installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000).

## Try the card

- **Change the theme.** The page follows the system theme until you choose a preference. It remembers your choice when browser storage is available.
- **Pause the landscape.** The canvas renders moving clouds and birds by day, then twinkling stars and cabin lights at night. Animation stops when the tab is hidden or the projects dialog is open. Reduced motion displays a still scene.
- **View projects.** Explore TalentScout AI, Sentinel and DocuMind. Use Tab to move through the dialog and Escape to close it.
- **Copy Email.** If clipboard access fails, the card selects the address for manual copying.

## Testing

OpenAI Codex assisted with implementation and testing. Headless Chrome checks covered both themes at widths of 320, 375, 768 and 1440 pixels, along with keyboard navigation, theme persistence and animation controls. Clipboard success and failure were simulated. The tests checked that links opened in new tabs, without checking the availability of external sites.
