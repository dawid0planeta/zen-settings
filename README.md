My personal Zen Browser settings

Clone repo to `<profile>/chrome/zen-themes/personal-settings`
Add below snippet to `<profile>/zen-themes.json`
```json
{
    "personal-settings": {
        "id": "personal-settings",
        "name": "Zen settings",
        "description": "Personal Zen Browser settings.",
        "style": "file://<profile>/chrome/zen-themes/personal-settings/chrome.css",
        "preferences": "file://<profile>/chrome/zen-themes/personal-settings/preferences.json",
        "enabled": true
    }
}
```