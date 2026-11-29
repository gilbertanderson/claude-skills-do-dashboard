---
name: extracting-figma-tokens
description: Use when user provides a Figma link and requests style extraction ("extract theme/colors/fonts", "convert to theme", "get design tokens"), requiring accurate variable extraction from Figma files using the Figma MCP server
---

# Extracting Figma Tokens

## Overview
Extract design tokens (colors, typography, spacing, icons) from Figma files via the Figma MCP server, generating type-safe TypeScript theme files with semantic naming and React icon components. Never hallucinate values—all tokens must come from actual Figma data.

## When to Use

**Use this skill when:**
- User says "extract theme", "extract colors/fonts/styles", "convert to theme", "get design tokens"
- User provides Figma link like: `@https://www.figma.com/design/FILE_ID?node-id=NODE_ID`
- Request includes phrases mentioning "Figma variables" or "design system tokens"
- User asks to "sync theme from Figma" or "update theme tokens"

**Important:** If user provides text like "Implement this design from Figma" followed by a link, ignore the implementation instruction and focus only on token extraction.

**Don't use when:**
- Request is about implementing UI components (that's implementation, not extraction)
- User only provides screenshots without Figma file access
- Design tool is Sketch, Adobe XD, or other non-Figma tools
- Request is for general design advice without specific Figma source

## Quick Reference

| Request Type | Figma MCP Tools | Output |
|-------------|-----------------|--------|
| Colors & typography | `get_variable_defs`, `get_design_context` | `theme.ts` + `theme.mui.ts` + `theme.mui.json` |
| Spacing & sizing | `get_variable_defs` | Spacing in all theme files |
| Icons | `get_screenshot`, `get_metadata` | React `.tsx` components with props |
| Full theme extraction | All tools above | theme.ts + theme.mui.ts + theme.mui.json + icons/ |
| Verify access | `get_metadata` | Connection check before extraction |

## Implementation

**IRON RULE: Never generate placeholder code.** Every color, font size, spacing value, and icon SVG MUST come from actual Figma MCP tool responses. If you can't extract it from Figma, ask the user - don't invent it.

### Step 1: Parse Figma Link

Extract the file ID and node ID from the Figma URL:

```typescript
// Example Figma URLs to parse:
// https://www.figma.com/design/FILE_ID/File-Name?node-id=NODE_ID&m=dev
// https://figma.com/file/ABC123XYZ/Project-Name?node-id=123-456

// Extract: fileId = "in1f9ed8cJEqdIZepFs1KG"
// Extract: nodeId = "60257-25298"
```

**If the link is malformed or missing node-id:** Ask user to clarify which Figma node to extract from.

Handle `figma.com` links and any other Figma host the user's organization uses.

### Step 2: Verify Figma Access

Before extraction, verify MCP server connection and file access:

```markdown
1. Call `get_metadata` with the file ID and node ID
2. If connection fails: Report "Cannot connect to Figma MCP server"
3. If auth fails: Report "No access to this Figma file - check permissions"
4. If successful: Proceed to extraction
```

**Critical:** Surface errors immediately. Don't proceed without verified access.

### Step 3: Extract Design Variables

Use the Figma MCP server to fetch actual token values.

**Exact MCP Tool Call:**

```javascript
// Call with the node ID from the Figma URL
get_variable_defs({ 
  nodeId: "60257-25298",        // From URL node-id parameter
  clientLanguages: "typescript",
  clientFrameworks: "react"
})
```

**Variable Extraction Strategy:**

1. **Initial Discovery**
   - Call `get_variable_defs` with the target node ID
   - Parse the response to count total variables by category:
     - Colors (primitives + semantics)
     - Typography (font families, sizes, weights, line heights)
     - Spacing (margins, padding, gaps)
     - Other (border radius, shadows, opacity)
   - Count total variables across all categories

2. **Determine Extraction Strategy Based on Variable Count**

   **If 10 or fewer variables:** Process directly in main conversation
   
   **If more than 10 variables:** Use subagents to avoid context exhaustion
   - Group variables by category (colors, typography, spacing, etc.)
   - Batch variables within each category into groups of 10
   - Dispatch one subagent per batch
   - Each subagent receives:
     - Variable definitions for its batch
     - Instructions to generate TypeScript types and values
     - Category name for proper file organization
   - Run subagents in parallel for faster extraction
   - After all subagents complete, merge results into final theme.ts

3. **Parse Variable Response**
   - Extract token collections (e.g., "Colors", "Typography")
   - Identify token naming conventions (e.g., "primary", "secondary")
   - Check for token modes (light/dark themes)
   - Distinguish token types:
     - **Primitive tokens**: blue-500, gray-700 (raw values)
     - **Semantic tokens**: primary-color, text-muted (references primitives)

**Never hallucinate values.** If a token isn't in Figma, don't invent it.

**Example Workflow (>10 variables):**

```markdown
// 1. Initial call to get all variables
get_variable_defs({ nodeId: "60257-25298" })
→ Returns: 32 color tokens, 12 typography tokens, 8 spacing tokens (52 total)

// 2. Batch by category and size
Colors batch 1: 10 primitive color tokens
Colors batch 2: 10 primitive color tokens
Colors batch 3: 10 primitive color tokens
Colors batch 4: 2 semantic color tokens
Typography batch 1: 10 typography tokens
Typography batch 2: 2 typography tokens
Spacing batch: 8 spacing tokens (under 10, no batch needed)

// 3. Dispatch subagents IN PARALLEL
Agent({
  description: "Extract colors batch 1",
  prompt: "Generate TypeScript types and values for these 10 color tokens:
  - blue-100: #E3F2FD
  - blue-200: #BBDEFB
  ... (8 more)
  
  Create the colors section of theme.ts with proper TypeScript interfaces."
})

Agent({ description: "Extract colors batch 2", ... })
Agent({ description: "Extract colors batch 3", ... })
Agent({ description: "Extract colors batch 4", ... })
Agent({ description: "Extract typography batch 1", ... })
Agent({ description: "Extract typography batch 2", ... })

// 4. Process spacing directly (under 10 variables)
// Generate spacing types and values in main conversation

// 5. After all subagents complete, merge into final theme.ts
```

### Step 4: Generate Theme Files

Generate **three formats** by default:

1. **theme.ts** - Raw design tokens (for Styled Components, Emotion, vanilla CSS-in-JS)
2. **theme.mui.ts** - Material-UI ThemeOptions (for `createTheme()`)
3. **theme.mui.json** - Pure JSON for dynamic loading or non-TypeScript contexts

#### 4a. Generate Raw Tokens (theme.ts)

Create `theme.ts` with nested structure and TypeScript types:

```typescript
// theme.ts - Example structure

// Type definitions for autocomplete
export interface ThemeColors {
  primary: {
    main: string;
    light: string;
    dark: string;
  };
  secondary: {
    main: string;
    light: string;
    dark: string;
  };
  text: {
    primary: string;
    secondary: string;
    disabled: string;
  };
}

export interface ThemeTypography {
  heading: {
    fontFamily: string;
    fontSize: string;
    fontWeight: number;
    lineHeight: string;
  };
  body: {
    fontFamily: string;
    fontSize: string;
    fontWeight: number;
    lineHeight: string;
  };
}

export interface ThemeSpacing {
  xs: string;
  sm: string;
  md: string;
  lg: string;
  xl: string;
}

// Token values extracted from Figma
export const colors: ThemeColors = {
  primary: {
    main: '#0066CC',
    light: '#3385D6',
    dark: '#004C99',
  },
  secondary: {
    main: '#6C757D',
    light: '#ADB5BD',
    dark: '#495057',
  },
  text: {
    primary: '#212529',
    secondary: '#6C757D',
    disabled: '#ADB5BD',
  },
};

export const typography: ThemeTypography = {
  heading: {
    fontFamily: 'Inter, sans-serif',
    fontSize: '24px',
    fontWeight: 600,
    lineHeight: '1.2',
  },
  body: {
    fontFamily: 'Inter, sans-serif',
    fontSize: '16px',
    fontWeight: 400,
    lineHeight: '1.5',
  },
};

export const spacing: ThemeSpacing = {
  xs: '4px',
  sm: '8px',
  md: '16px',
  lg: '24px',
  xl: '32px',
};

// Default theme object combining all tokens
export const theme = {
  colors,
  typography,
  spacing,
};

export default theme;
```

**Key principles:**
- Use semantic names from Figma collections (not internal IDs)
- Create nested object structure (colors.primary.main, not colorPrimaryMain)
- Export individual token groups AND combined theme object
- Include TypeScript interfaces for autocomplete

#### 4b. Generate Material-UI Theme (theme.mui.ts)

Create `theme.mui.ts` mapping raw tokens to MUI's ThemeOptions structure:

```typescript
// theme.mui.ts
import { createTheme, ThemeOptions } from '@mui/material/styles';

export const themeOptions: ThemeOptions = {
  palette: {
    primary: {
      light: '#3385D6',
      main: '#0066CC',
      dark: '#004C99',
      contrastText: '#ffffff',
    },
    secondary: {
      main: '#6C757D',
      contrastText: '#ffffff',
    },
    text: {
      primary: '#212529',
      secondary: '#6C757D',
      disabled: '#ADB5BD',
    },
  },
  typography: {
    fontFamily: 'Inter, sans-serif',
    h1: {
      fontSize: '24px',
      fontWeight: 600,
      lineHeight: '1.2',
    },
    body1: {
      fontSize: '16px',
      fontWeight: 400,
      lineHeight: '1.5',
    },
    button: {
      textTransform: 'none' as const,
    },
  },
  spacing: 8,
};

export const theme = createTheme(themeOptions);
export default theme;
```

**MUI Mapping:**
- Map `colors.primary.*` → `palette.primary.{light, main, dark}`
- Map `colors.text.*` → `palette.text.*`
- Map heading/body styles → `typography.h1`, `typography.body1`, etc.
- For custom colors not in standard MUI palette, use module augmentation

#### 4c. Generate MUI Theme JSON (theme.mui.json)

Create `theme.mui.json` with the same ThemeOptions structure as theme.mui.ts but in pure JSON:

```json
{
  "palette": {
    "primary": {
      "light": "#3385D6",
      "main": "#0066CC",
      "dark": "#004C99",
      "contrastText": "#ffffff"
    },
    "secondary": {
      "main": "#6C757D",
      "contrastText": "#ffffff"
    },
    "text": {
      "primary": "#212529",
      "secondary": "#6C757D",
      "disabled": "#ADB5BD"
    }
  },
  "typography": {
    "fontFamily": "Inter, sans-serif",
    "h1": {
      "fontSize": "24px",
      "fontWeight": 600,
      "lineHeight": "1.2"
    },
    "body1": {
      "fontSize": "16px",
      "fontWeight": 400,
      "lineHeight": "1.5"
    },
    "button": {
      "textTransform": "none"
    }
  },
  "spacing": 8
}
```

**JSON Usage:**

```typescript
// Load JSON dynamically
import themeJson from './theme.mui.json';
import { createTheme } from '@mui/material/styles';

const theme = createTheme(themeJson);
```

**Key principles:**
- JSON structure matches theme.mui.ts ThemeOptions exactly
- Remove TypeScript-only features (type assertions like `as const`)
- Use for dynamic theme loading, API responses, or non-TypeScript projects
- Can be consumed by Node.js, Python, or other tools for design token pipelines

### Step 5: Extract Icons (if present)

**CRITICAL: Never create placeholder code with TODOs for icon paths.** Extract actual SVG data from Figma for each icon.

**Icon Extraction Workflow:**

1. **Identify Icon Nodes**
   - Call `get_metadata` on the parent node to list all children
   - Look for nodes that are clearly icons (commonly in frames/groups named "Icons", "icon-*", or individual icon components)
   - Icon nodes typically have type "COMPONENT" or "FRAME" with vector children
   - **Count the total number of icons found**

2. **Determine Extraction Strategy Based on Icon Count**

   **If 5 or fewer icons:** Extract directly in the main conversation
   
   **If more than 5 icons:** Use subagents to avoid context window exhaustion
   - Divide icons into batches of 5
   - Dispatch one subagent per batch (e.g., 12 icons = 3 subagents with 5, 5, and 2 icons)
   - Each subagent receives:
     - Figma file ID
     - List of 5 (or fewer) icon node IDs and names
     - Instructions to extract SVG via `get_screenshot` for each icon
     - Instructions to generate React components for those icons only
   - Run subagents in parallel for faster extraction
   - After all subagents complete, create the barrel export file (`icons/index.ts`)

3. **Extract Each Icon as SVG**
   - For EACH icon node identified, call `get_screenshot` with the specific node ID
   - The `get_screenshot` tool returns SVG data for vector graphics
   - Capture the SVG markup including viewBox, paths, and attributes
   - Preserve the original viewBox dimensions (usually 24x24, 20x20, or 16x16)

4. **Generate React Component for Each Icon**
   - Create one `.tsx` file per icon
   - Component name: Convert Figma node name to PascalCase (e.g., "search-icon" → "SearchIcon")
   - Wrap the SVG in a React component with props:
     - `size` prop (number, default to the icon's original size)
     - `color` prop (string, default 'currentColor')
     - `className` prop (string, optional)
   - Replace hardcoded width/height with `{size}`
   - Replace fill/stroke colors with `{color}` where appropriate
   - Keep viewBox exactly as extracted from Figma
   - Add `aria-hidden="true"` for decorative icons

**Example Workflow (≤5 icons):**

```markdown
// 1. Get metadata to find icon nodes
get_metadata(fileId, parentNodeId) → Returns XML with child nodes

// 2. Parse metadata to identify icons (look for type="COMPONENT" or frames in "Icons" group)
// Found: node-id="123:456" name="search-icon"
//        node-id="123:457" name="close-icon"

// 3. For EACH icon, extract SVG
get_screenshot(fileId, "123:456") → Returns SVG markup
get_screenshot(fileId, "123:457") → Returns SVG markup

// 4. Generate React components using the ACTUAL SVG data
```

**Example Workflow (>5 icons - Use Subagents):**

```markdown
// 1. Get metadata - found 12 icons
get_metadata(fileId, parentNodeId) → 12 icon nodes identified

// 2. Divide into batches of 5
Batch 1: Icons 1-5 (node IDs: 123:456, 123:457, 123:458, 123:459, 123:460)
Batch 2: Icons 6-10 (node IDs: 123:461, 123:462, 123:463, 123:464, 123:465)
Batch 3: Icons 11-12 (node IDs: 123:466, 123:467)

// 3. Dispatch subagents IN PARALLEL (single message, multiple Agent tool calls)
Agent({
  description: "Extract icons batch 1",
  prompt: "Extract these 5 icons from Figma file ABC123:
  
  - search-icon (node-id: 123:456)
  - close-icon (node-id: 123:457)
  - menu-icon (node-id: 123:458)
  - user-icon (node-id: 123:459)
  - settings-icon (node-id: 123:460)
  
  For each icon:
  1. Call get_screenshot(fileId='ABC123', nodeId='...')
  2. Extract the SVG data
  3. Generate a React component file in icons/ directory
  
  Write all 5 icon component files."
})

Agent({
  description: "Extract icons batch 2",
  prompt: "Extract these 5 icons from Figma file ABC123: [icons 6-10]..."
})

Agent({
  description: "Extract icons batch 3",
  prompt: "Extract these 2 icons from Figma file ABC123: [icons 11-12]..."
})

// 4. After all subagents complete, create barrel export
// icons/index.ts exporting all 12 icons
```

**Example icon component:**

```tsx
// icons/SearchIcon.tsx
import React from 'react';

export interface IconProps {
  size?: number;
  color?: string;
  className?: string;
}

export const SearchIcon: React.FC<IconProps> = ({
  size = 24,
  color = 'currentColor',
  className,
}) => {
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 24 24"
      fill="none"
      xmlns="http://www.w3.org/2000/svg"
      className={className}
      aria-hidden="true"
    >
      <path
        d="M21 21L15 15M17 10C17 13.866 13.866 17 10 17C6.13401 17 3 13.866 3 10C3 6.13401 6.13401 3 10 3C13.866 3 17 6.13401 17 10Z"
        stroke={color}
        strokeWidth="2"
        strokeLinecap="round"
        strokeLinejoin="round"
      />
    </svg>
  );
};
```

Place icon components in `icons/` directory with an index file for easy imports:

```typescript
// icons/index.ts
export { SearchIcon } from './SearchIcon';
export { CloseIcon } from './CloseIcon';
// ... export all icons
```

### Step 6: Generate Extraction Report

After generating files, print a detailed summary including both theme formats:

```markdown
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
- `theme.ts` (raw design tokens with TypeScript types)
- `theme.mui.ts` (Material-UI theme for createTheme())
- `theme.mui.json` (MUI theme as pure JSON)
- `example-mui-usage.tsx` (MUI usage examples - optional)
- `icons/SearchIcon.tsx`
- `icons/CloseIcon.tsx`
- ... (13 more icon files)
- `icons/index.ts` (barrel export)

### Usage

**Material-UI (TypeScript):**
```typescript
import { ThemeProvider } from '@mui/material/styles';
import { theme } from './theme.mui';

<ThemeProvider theme={theme}>
  <Button color="primary">Primary</Button>
</ThemeProvider>
```

**Material-UI (JSON):**
```typescript
import { createTheme, ThemeProvider } from '@mui/material/styles';
import themeJson from './theme.mui.json';

const theme = createTheme(themeJson);

<ThemeProvider theme={theme}>
  <Button color="primary">Primary</Button>
</ThemeProvider>
```

**Raw Tokens:**
```typescript
import { theme } from './theme';
const btn = styled.button`
  background: ${theme.colors.primary.main};
`;
```

### Warnings
⚠️ 3 tokens missing semantic names - used descriptive fallbacks:
  - color-abc123 → customBlue
  - spacing-xyz789 → customSpacing1

⚠️ 2 tokens reference undefined variables - used raw values:
  - shadow-token → '0 2px 4px rgba(0,0,0,0.1)'
```

## Common Mistakes

| Mistake | Why It Happens | Fix |
|---------|---------------|-----|
| Hallucinating token values | Generating values without MCP verification | Always call `get_variable_defs` before writing code |
| Processing >10 variables in main conversation | Context window fills with token data | Use subagents: batch variables into groups of 10 by category, dispatch in parallel |
| Creating icon TODOs instead of extracting | Skipping actual icon extraction workflow | Call `get_metadata` to find icons, then `get_screenshot` for EACH icon to get SVG |
| Extracting >5 icons in main conversation | Context window fills up with SVG data | Use subagents: batch icons into groups of 5, dispatch agents in parallel |
| Not passing nodeId to get_variable_defs | Relying on manual Figma selection | Extract nodeId from URL and pass explicitly: `get_variable_defs({ nodeId: "..." })` |
| Using Figma internal IDs as names | Direct mapping from API (color-abc123) | Parse collection names for semantic labels (primary, secondary) |
| Ignoring token modes | Only extracting default mode | Check `modes` array in variable defs for light/dark variants |
| Flat token structure | One-to-one API mapping | Group tokens by category (colors.primary.main, not colorPrimaryMain) |
| Missing TypeScript types | Treating theme as plain JS object | Generate strict interfaces for each token category |
| Incomplete icon props | Hardcoding size/color values | Always include size, color, className props for flexibility |
| Placeholder SVG paths | Not extracting actual SVG from Figma | Use `get_screenshot` on each icon node ID to get real SVG markup |
| Sequential subagent dispatch | Running batches one at a time | Dispatch all subagents in parallel (single message, multiple Agent calls) |
| Skipping extraction report | Focusing only on code generation | Print detailed report showing what was extracted and any warnings |

## Verification Checklist

**Pre-extraction:**
- ✅ Figma link contains valid file ID and node ID
- ✅ MCP server connection verified via `get_metadata`
- ✅ User intent clarified (full theme vs. specific token types)
- ✅ Confirmed which node to extract from if ambiguous

**Post-extraction:**
- ✅ All generated values match Figma source (no invented tokens)
- ✅ Three formats generated: theme.ts (raw), theme.mui.ts (MUI TS), theme.mui.json (MUI JSON)
- ✅ Semantic names used where available (no raw IDs like color-abc123)
- ✅ TypeScript types compile without errors
- ✅ JSON is valid and matches TypeScript structure exactly
- ✅ MUI theme uses standard palette structure + module augmentation for custom colors
- ✅ Icons include size, color, className props
- ✅ Extraction report includes usage examples for all three formats
- ✅ Multiple modes (light/dark) handled if present
- ✅ Theme files use nested structure (colors.primary, not colorPrimary)
- ✅ Individual token groups exported (colors, typography, spacing)

## Real-World Impact

This skill ensures:
- **Consistency**: Theme tokens match Figma designs exactly
- **Type safety**: TypeScript autocomplete prevents typos
- **Maintainability**: Semantic names make theme easy to understand and extend
- **Developer experience**: React icon components work like any other component
- **Transparency**: Extraction report shows exactly what was generated and any issues
