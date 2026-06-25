# MCPhoneApp GitHub Content Files

Upload the `content/` folder to the root of your GitHub repo:

```text
MCPhoneApp/
└── content/
    ├── home.json
    ├── mc_app.json
    ├── messages.json
    ├── camera.json
    ├── gallery.json
    ├── notes.json
    └── settings.json
```

After uploading, run `/refreshphone` in Discord.

## Editing screens

Each JSON file is one phone screen.

- `title`: big app title shown on the phone screen.
- `subtitle`: smaller text under the title.
- `body`: lines of screen text.
- `apps`: home-screen app icons.
- `buttons`: clickable navigation buttons under the Discord message.
- `next_screen`: the JSON screen id/file to open next.

Example: `next_screen: "notes"` loads `content/notes.json`.

You can add new screens by creating a new `.json` file and linking to it with a button.
