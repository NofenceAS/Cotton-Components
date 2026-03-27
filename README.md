# Cotton Components

Standalone component previews and metadata for the [Nofence Identity Portal](https://identity.nofence.com/experience/hand-over) handover system.

## Adding a Component

1. Create a folder named after your component (kebab-case): `my-component/`
2. Add two files:
   - `meta.json` — Component metadata, props, tokens, and Figma link
   - `preview.html` — Self-contained HTML preview (Tailwind CDN + Alpine.js)
3. Push to `main`
4. In the portal repo, bump the submodule: `git submodule update --remote`

## Folder Structure

```
button/
  meta.json        # Component metadata
  preview.html     # Standalone HTML preview
radio-pills/
  meta.json
  preview.html
```

## `meta.json` Schema

```json
{
  "name": "Component Name",
  "slug": "component-name",
  "category": "Actions | Forms | Layout | Feedback | Navigation",
  "icon": "lucide-icon-name",
  "status": "ready | draft | deprecated",
  "description": "What this component does.",
  "figmaLink": "https://www.figma.com/design/...",
  "cottonTag": "c-category.component-name",
  "codeExample": "<c-category.component-name variant=\"primary\">Content</c-category.component-name>",
  "props": [
    {
      "name": "propName",
      "type": "select | text | boolean",
      "options": ["opt1", "opt2"],
      "default": "opt1",
      "description": "What this prop controls"
    }
  ],
  "tokens": {
    "colors": [
      { "name": "Token Name", "value": "#hex", "usage": "Where it's used" }
    ],
    "spacing": [
      { "name": "Padding", "value": "12px 18px (py-3 px-[18px])" }
    ]
  }
}
```

### Field Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | yes | Display name |
| `slug` | string | yes | URL-safe ID, must match folder name |
| `category` | string | yes | Grouping key |
| `icon` | string | yes | [Lucide](https://lucide.dev) icon name |
| `status` | string | yes | `ready`, `draft`, or `deprecated` |
| `description` | string | yes | Short description |
| `figmaLink` | string | no | URL to Figma source |
| `cottonTag` | string | yes | Django Cotton tag name |
| `codeExample` | string | yes | Usage snippet |
| `props` | array | yes | Interactive props (drives the handover UI controls) |
| `tokens` | object | no | Design tokens: colors, spacing |

## `preview.html` Requirements

Each preview must be a **self-contained HTML file** that:

1. Loads **Tailwind CSS** via CDN (`cdn.tailwindcss.com`) with Nofence brand colors
2. Loads **Alpine.js** via CDN for reactive prop updates
3. Listens for `postMessage` events to update props from the portal controls:

```javascript
window.addEventListener('message', (e) => {
  if (e.data && e.data.type === 'UPDATE_PROPS') {
    Object.assign(this.props, e.data.props);
  }
});
```

4. Uses Nofence brand colors: `#0F4030` (primary dark), `#75A432` (accent), `#659028` (accent hover)
5. Uses Nofence fonts: Host Grotesk (display), Inter (body)

## Nofence Brand Colors (Tailwind Config)

```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        brand: { 500: '#75A432', 600: '#659028', 50: '#eff6e9' },
        nofence: { dark: '#0F4030', darker: '#0C3729' }
      }
    }
  }
}
```
