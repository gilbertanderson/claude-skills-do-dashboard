# Extracting Figma Tokens - Claude Code Skill

Extract design tokens (colors, typography, spacing, icons) from Figma files and generate TypeScript theme files with React icon components.

**What this skill does:** Connects to Figma via MCP, extracts all design variables and icons, and generates three formats: raw TypeScript tokens, Material-UI TypeScript theme, and Material-UI JSON theme. Never hallucinates values - everything comes from actual Figma data.

---

## 🚀 Quick Start (5 Minutes)

### 1. Install (30 seconds)

```bash
# Copy skill to global location
cp -r extracting-figma-tokens ~/.claude/skills/

# Verify
ls ~/.claude/skills/extracting-figma-tokens/SKILL.md
# Should exist
```

### 2. Prerequisites (1 minute)

Make sure you have:

- ✅ **Claude Code** installed and running
- ✅ **Figma Desktop app** open
- ✅ **Figma MCP server** configured in Claude Code settings
- ✅ **Figma file** open in Desktop app with design tokens

**Quick test:** Ask Claude "Can you connect to Figma?" — it should respond affirmatively.

### 3. First Extraction (2 minutes)

In Claude Code, paste a message like this:

```
Extract theme tokens from this Figma file:
https://figma.com/design/YOUR_FILE_ID/Your-Design?node-id=123-456

Include colors, typography, spacing, and any icons.
```

**Replace with your actual Figma URL** (must include node-id parameter).

Claude will:
1. Parse the URL
2. Connect to Figma via MCP
3. Extract all design tokens
4. Generate three theme files: `theme.ts`, `theme.mui.ts`, `theme.mui.json`
5. Extract icons as React components
6. Show an extraction report

### 4. Use the Generated Code (30 seconds)

```typescript
// Import the theme
import { theme } from './theme';
import { SearchIcon } from './icons';

// Use it
function MyComponent() {
  return (
    <button style={{
      backgroundColor: theme.colors.primary.main,
      padding: theme.spacing.md,
    }}>
      <SearchIcon size={20} color={theme.colors.text.primary} />
      Search
    </button>
  );
}
```

---

## Installation

### macOS / Linux

```bash
cp -r extracting-figma-tokens ~/.claude/skills/
```

### Windows

```powershell
Copy-Item -Recurse extracting-figma-tokens "$env:USERPROFILE\.claude\skills\"
```

The skill is now available in all your Claude Code sessions.

---

## Usage

Claude will automatically use this skill when you:

1. **Provide a Figma link** with phrases like:
   - "Extract theme from this Figma file"
   - "Get design tokens from @https://figma.com/design/..."
   - "Extract colors and icons from Figma"
   - "Convert Figma variables to TypeScript"

2. **Example requests:**

   **Just colors:**
   ```
   Extract color tokens from https://figma.com/design/ABC123?node-id=1-2
   ```

   **Colors + typography:**
   ```
   Extract colors and typography from this design system:
   https://figma.com/design/ABC123?node-id=1-2
   ```

   **Full theme:**
   ```
   Extract complete theme (colors, typography, spacing, icons) from:
   https://figma.com/design/ABC123?node-id=1-2
   ```

---

## What Gets Generated

The skill creates:

```
your-project/
├── theme.ts              # Raw TypeScript tokens
├── theme.mui.ts          # Material-UI TypeScript theme
├── theme.mui.json        # Material-UI JSON theme
└── icons/                # React icon components
    ├── SearchIcon.tsx
    ├── CloseIcon.tsx
    ├── ...
    └── index.ts
```

### theme.ts (Raw Tokens)

TypeScript interfaces and nested objects:

```typescript
export interface ThemeColors {
  primary: {
    main: string;
    light: string;
    dark: string;
  };
  // ...
}

export const colors: ThemeColors = {
  primary: {
    main: '#0066CC',
    light: '#3385D6',
    dark: '#004C99',
  },
  // ...
};
```

### theme.mui.ts (Material-UI TypeScript)

Ready-to-use MUI theme:

```typescript
import { createTheme, ThemeOptions } from '@mui/material/styles';

export const spectralTheme = createTheme({
  palette: {
    primary: {
      main: '#0066CC',
      light: '#3385D6',
      dark: '#004C99',
    },
  },
  typography: {
    h1: {
      fontSize: '24px',
      fontWeight: 600,
    },
  },
});
```

### theme.mui.json (Material-UI JSON)

JSON format for dynamic loading:

```json
{
  "palette": {
    "primary": {
      "main": "#0066CC",
      "light": "#3385D6",
      "dark": "#004C99"
    }
  },
  "typography": {
    "h1": {
      "fontSize": "24px",
      "fontWeight": 600
    }
  }
}
```

### Icon Components

Each icon becomes a React component with props:

```tsx
export const SearchIcon: React.FC<IconProps> = ({
  size = 24,
  color = 'currentColor',
  className,
}) => {
  return (
    <svg width={size} height={size} viewBox="0 0 24 24">
      {/* SVG paths from Figma */}
    </svg>
  );
};
```

---

## Features

### 🎯 Never Hallucinates

Every value comes from actual Figma data:
- Colors extracted via `get_variable_defs`
- Icons extracted via `get_screenshot` for real SVG
- No placeholder TODOs or invented values

### ⚡ Automatic Batching

The skill automatically uses subagents to handle large extractions:

- **Variables**: Batches of 10 per subagent when >10 total
- **Icons**: Batches of 5 per subagent when >5 total
- **Parallel execution**: All subagents run concurrently for speed

**Small extractions (≤10 variables, ≤5 icons):**
- Fast execution (~15 seconds)
- No subagents needed

**Large extractions (50+ variables, 10+ icons):**
- Longer execution (~90 seconds)
- Multiple subagents work in parallel

### 🎨 Material-UI Support

Three output formats by default:
- Raw TypeScript tokens (for any framework)
- MUI TypeScript theme (type-safe)
- MUI JSON theme (for runtime loading)

### 🏗️ Smart Token Organization

- Semantic naming (primary, secondary) vs raw IDs
- Nested structure (colors.primary.main)
- Light/dark mode support
- Individual exports + combined theme object

---

## Troubleshooting

### Skill not loading?

**Check:**
- Skill is in `~/.claude/skills/extracting-figma-tokens/`
- `SKILL.md` exists in that directory
- Restart Claude Code if needed

### "Cannot connect to Figma MCP server"

**Fix:**
1. Make sure Figma Desktop app is running
2. Check Claude Code settings for Figma MCP server configuration
3. Restart Claude Code if needed

### "No access to this Figma file"

**Fix:**
1. Open the Figma file in Figma Desktop app first
2. Make sure you're logged into Figma
3. Check file permissions

### Generated code has TODOs

**This shouldn't happen.** If it does:
1. Check your Figma file has actual variables defined
2. Verify the node-id in the URL is correct
3. Try a different node (like a page or frame with variables)

### Empty theme.ts

**Fix:** Wrong node-id - try a different page/frame in your Figma file.

### Missing icons

**Fix:** Icons may be in a different node - specify the icon frame's node-id.

### TypeScript compilation errors

**Fix:** Check that generated interfaces match value structure. The skill should generate valid TypeScript automatically.

### Slow extraction

**Normal for large files** (50+ tokens). The skill automatically batches large extractions to prevent context window issues.

---

## Documentation

- **[USAGE-GUIDE.md](USAGE-GUIDE.md)** - Kid-friendly guide for using extracted tokens in your projects (with MUI examples)
- **[ARCHITECTURE.md](ARCHITECTURE.md)** - How the skill works internally (for developers and curious users)
- **[SKILL.md](SKILL.md)** - Agent instructions (technical details)
- **[examples/](examples/)** - Sample outputs for all three formats

---

## Tips & Best Practices

### Extraction Strategy

**Start small:**
```
Extract colors from this Figma page: [URL]
```

**Then expand:**
```
Extract all theme tokens (colors, typography, spacing) 
and icons from this Figma file: [URL]
```

### Typical Workflow

1. **Design in Figma** - Create variables and components
2. **Extract with Claude** - Paste Figma URL with extraction request
3. **Import in code** - Use theme and icons in your app
4. **Re-extract on updates** - When design tokens change

### Using Generated Themes

See [USAGE-GUIDE.md](USAGE-GUIDE.md) for detailed examples of:
- Setting up Material-UI with your theme
- Using colors, typography, and spacing
- Building real-world components (cards, forms, navigation)
- Customizing the theme
- Troubleshooting common issues

---

## Example Output Report

After extraction, you'll see a report like:

```
## Extraction Report

### Colors
✅ Extracted 24 color tokens
  - 12 primitive tokens (blue-500, gray-700, etc.)
  - 12 semantic tokens (primary, secondary, text variants)
  - Modes: light, dark

### Typography
✅ Extracted 8 typography tokens
  - 3 heading variants (h1, h2, h3)
  - 2 body variants (body1, body2)
  - 3 special variants (caption, overline, button)

### Spacing
✅ Extracted 6 spacing tokens (xs through xxl)

### Icons
✅ Generated 15 icon components
  - All icons include size, color, className props
  - Placed in icons/ directory

### Files Created
- `theme.ts` (raw TypeScript tokens)
- `theme.mui.ts` (Material-UI TypeScript theme)
- `theme.mui.json` (Material-UI JSON theme)
- `icons/SearchIcon.tsx`
- ... (14 more icon files)
- `icons/index.ts` (barrel export)
```

---

## Updates

To update the skill to a newer version:

```bash
# Remove old version
rm -rf ~/.claude/skills/extracting-figma-tokens

# Copy new version
cp -r extracting-figma-tokens ~/.claude/skills/
```

---

## Support

For issues or questions:

1. Check the Troubleshooting section above
2. Read the [USAGE-GUIDE.md](USAGE-GUIDE.md) for practical examples
3. Read the [ARCHITECTURE.md](ARCHITECTURE.md) for how it works internally
4. Check your Figma MCP server configuration
5. Ensure Figma Desktop app is running and file is open

---

**Made for Claude Code** | Extract design tokens the right way

**Time to first extraction:** ~5 minutes  
**Time to production use:** ~7 minutes
