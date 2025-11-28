# Markdown to Google Docs Converter

A Python script running in Google Colab that converts markdown meeting notes into a well-formatted Google Doc.

## Description

This tool parses markdown content and creates a professionally formatted Google Doc with:
- Proper heading hierarchy (H1, H2, H3 styles)
- Nested bullet point lists with correct indentation
- Checkboxes converted from markdown `- [ ]` syntax
- Styled @mentions (bold + blue color)
- Distinct footer styling (italic + gray color)

## Features

- **Heading Styles**: Automatically applies Google Docs heading styles
  - `# Title` → Heading 1
  - `## Section` → Heading 2
  - `### Sub-section` → Heading 3
- **Bullet Points**: Maintains nested hierarchy with proper indentation
- **Checkboxes**: Converts `- [ ]` markdown checkboxes to Google Docs checkboxes
- **@Mentions**: Styles mentions with bold text and blue color for visibility
- **Footer**: Distinct styling for footer information (italic, gray text)

## Required Dependencies

The notebook automatically installs the required dependencies:

```
google-api-python-client
google-auth-httplib2
google-auth-oauthlib
```

## Setup Instructions

1. **Open the notebook in Google Colab**
   - Go to [Google Colab](https://colab.research.google.com/)
   - Click `File` → `Upload notebook`
   - Upload `markdown_to_google_docs.ipynb`

2. **Enable Google Docs API**
   - The first time you run the notebook, it will prompt you to authorize access to your Google account
   - Click "Allow" to grant permission to create and edit Google Docs

## How to Run in Colab

1. **Run all cells in order** (Runtime → Run all)

2. **Authentication**
   - When prompted, click the link to authorize access
   - Copy the authorization code and paste it back into Colab

3. **The notebook will:**
   - Parse the markdown content
   - Create a new Google Doc in your Drive
   - Apply all formatting
   - Display a link to the created document

4. **Optional: Use your own markdown file**
   - Uncomment the last cell to enable file upload
   - Upload your `.md` file when prompted

## Project Structure

```
markdown-to-google-docs/
├── README.md                       # This file
├── markdown_to_google_docs.ipynb   # Main Colab notebook
└── meeting_notes.md                # Sample markdown file (optional)
```

## Code Structure

The notebook is organized into the following classes:

### `MarkdownParser`
Parses markdown content and identifies different element types:
- Headings (H1, H2, H3)
- Bullet points with nesting levels
- Checkboxes
- @mentions
- Footer content

### `GoogleDocsFormatter`
Creates and formats Google Docs:
- Creates new documents via API
- Applies heading styles
- Creates bullet lists and checkboxes
- Styles mentions and footer text

### `convert_markdown_to_google_doc()`
Main function that orchestrates the conversion process.

## Error Handling

The script includes comprehensive error handling for:
- Google API authentication errors
- Document creation failures
- Formatting application errors
- Invalid markdown parsing

## Sample Output

The converter transforms markdown like:

```markdown
# Product Team Sync
## Attendees
- Sarah Chen
## Action Items
- [ ] @sarah: Complete task
```

Into a Google Doc with:
- "Product Team Sync" as Heading 1
- "Attendees" as Heading 2
- Bullet point for "Sarah Chen"
- Checkbox item with "@sarah" styled in bold blue

## License

MIT License

## Author

Created as a software engineering assessment task.
