# Examples Folder

Place your reference `.pptx` presentations here.

Claude will use these as style templates when building new presentations — extracting color palettes, layout patterns, and visual style from whichever file best matches the requested topic and tone.

## Naming convention

Name files clearly so Claude can match them to topics:

| File | Use for |
|------|---------|
| `business-pitch.pptx` | Investor decks, company overviews, sales |
| `academic-report.pptx` | Research, university, scientific topics |
| `product-launch.pptx` | Product demos, feature announcements |
| `company-update.pptx` | Internal reports, quarterly reviews |
| `training-workshop.pptx` | Educational content, onboarding |

## How Claude uses these files

1. Scans the folder to see what examples are available
2. Picks the closest match to the requested topic — or asks you to choose
3. Reads the file structure with `python -m markitdown <file>`
4. Uses its color palette and layout style as the foundation for the new presentation

## Adding your own

Just drop any `.pptx` file into this folder and push to GitHub. Claude will automatically pick it up on the next request.
