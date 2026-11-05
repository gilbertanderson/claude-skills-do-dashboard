# Extracting Figma Tokens - Claude Code Skill

**Project type:** Claude Code skill (agent instructions + workflow)  
**Purpose:** Extract design tokens and icons from Figma files, generating TypeScript theme files and React components  
**Key dependency:** Figma MCP server (local desktop connection)

## What This Is

This is a **skill** for Claude Code that teaches Claude how to:

1. Connect to Figma via the MCP (Model Context Protocol) server
2. Extract design variables (colors, typography, spacing) from Figma files
3. Extract icon assets as SVG data
4. Generate type-safe TypeScript theme files
5. Generate React icon components with proper props
6. Handle large extractions using parallel subagent batching
7. Never hallucinate values - all data comes from actual Figma

This skill is **invoked automatically** when a user provides a Figma link and requests token extraction.

## Architecture

```
extracting-figma-tokens/
├── README.md                         # Main documentation (installation, usage)
├── SKILL.md                          # Agent instructions (the skill itself)
├── ARCHITECTURE.md                   # This file - technical documentation
├── USAGE-GUIDE.md                    # Kid-friendly guide for using extracted tokens
└── examples/                         # Sample output files
    ├── theme.ts                      # Example raw TypeScript tokens
    ├── theme.mui.ts                  # Example MUI TypeScript theme
    ├── theme.mui.json                # Example MUI JSON theme
    └── README.md                     # Explanation of examples
```

### How It Works

**Skill loading:** Claude Code discovers skills in `.claude/skills/` directories. When a user message matches the skill's description (Figma link + extraction keywords), Claude loads `SKILL.md` into context.

**Skill execution:** The skill provides step-by-step instructions for:
- Parsing Figma URLs (file ID, node ID)
- Calling Figma MCP tools (get_variable_defs, get_screenshot, get_metadata)
- Batching large extractions using subagents (>10 variables or >5 icons)
- Generating TypeScript code with proper types
- Creating React components with standardized props

**Batching strategy:** To avoid context window exhaustion:
- Variables: batched in groups of 10, one subagent per batch
- Icons: batched in groups of 5, one subagent per batch
- All subagents dispatched in parallel (single message, multiple Agent calls)

## Key Concepts

### 1. Never Hallucinate Values

The skill's iron rule: **every value must come from Figma MCP tool responses**.

❌ **Wrong:**
```typescript
// Generating placeholder values
export const colors = {
  primary: '#0066CC', // TODO: Get from Figma
  secondary: '#666',  // placeholder
};
```

✅ **Right:**
```typescript
// First: Call get_variable_defs to get actual values
// Then: Generate code using those exact values
export const colors = {
  primary: '#0066CC',    // From Figma variable "color/primary"
  secondary: '#6C757D',  // From Figma variable "color/secondary"
};
```

### 2. Batching for Scale

**Problem:** Extracting 50 color tokens in the main conversation fills the context window with raw data.

**Solution:** Dispatch subagents to process batches in parallel.

**Example workflow for 52 variables:**
1. Main conversation: Call `get_variable_defs` once → returns all 52
2. Main conversation: Group by category, batch by size
   - Colors: 32 variables → 4 batches (10, 10, 10, 2)
   - Typography: 12 variables → 2 batches (10, 2)
   - Spacing: 8 variables → direct processing (under threshold)
3. Main conversation: Dispatch 6 subagents in parallel
4. Each subagent: Generate TypeScript for its batch
5. Main conversation: Merge results into `theme.ts`

**Key implementation detail:** All subagents must be dispatched in a **single message** with multiple `Agent` tool calls. Sequential dispatch wastes time.

### 3. Semantic Token Naming

Figma's API returns internal IDs like `VariableID:123:abc`. The skill maps these to semantic names.

**Mapping strategy:**
1. Check Figma collection name (e.g., "Colors" collection)
2. Check variable name in Figma (e.g., "primary/main")
3. Use semantic structure: `colors.primary.main`

❌ **Wrong:** Flat structure with IDs
```typescript
export const colorPrimaryMain = '#0066CC';
export const colorSecondaryMain = '#6C757D';
```

✅ **Right:** Nested structure with semantic names
```typescript
export const colors = {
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
};
```

### 4. Icon Component Pattern

Each icon becomes a self-contained React component with standardized props.

**Required structure:**
- `IconProps` interface (size, color, className)
- React.FC component
- SVG element with viewBox from Figma
- Props wired to svg attributes
- `aria-hidden="true"` for decorative icons

**Example:**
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
      viewBox="0 0 24 24"  // From Figma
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

## MCP Tools Used

### `get_variable_defs`

**Purpose:** Extract design variables (colors, typography, spacing) from a Figma node

**Usage:**
```typescript
get_variable_defs({
  nodeId: "60257-25298",          // From Figma URL
  clientLanguages: "typescript",
  clientFrameworks: "react"
})
```

**Returns:** JSON with variable collections, names, values, and modes (light/dark)

**When to call:** Once at the start to get all variables, then batch processing happens in subagents

### `get_screenshot`

**Purpose:** Extract SVG data for vector graphics (icons)

**Usage:**
```typescript
get_screenshot({
  nodeId: "123:456",  // Specific icon node
  contentsOnly: true  // Render node in isolation
})
```

**Returns:** SVG markup with paths, viewBox, and attributes

**When to call:** Once per icon, typically in subagents for large icon sets

### `get_metadata`

**Purpose:** List child nodes in a Figma file (to discover icons)

**Usage:**
```typescript
get_metadata({
  nodeId: "123:1",  // Parent node or page
  clientLanguages: "typescript",
  clientFrameworks: "react"
})
```

**Returns:** XML structure with node IDs, names, and types

**When to call:** Before icon extraction to identify icon nodes

## Common Patterns

### Pattern 1: Small Extraction (Direct)

**When:** ≤10 variables AND ≤5 icons

**Flow:**
1. Call `get_variable_defs` → process directly
2. Call `get_metadata` → identify icons
3. Call `get_screenshot` for each icon → process directly
4. Generate `theme.ts` and `icons/*.tsx` in main conversation

**Characteristics:**
- Fast (10-20 seconds)
- No subagents
- Simple conversation flow

### Pattern 2: Variable Batching

**When:** >10 variables

**Flow:**
1. Call `get_variable_defs` → returns all variables
2. Group by category (colors, typography, spacing)
3. Batch each category into groups of 10
4. Dispatch subagents in parallel (one per batch)
5. Each subagent generates TypeScript for its batch
6. Merge results into `theme.ts`

**Example dispatch (32 colors):**
```typescript
// Single message with 4 Agent calls
Agent({ description: "Colors batch 1/4", prompt: "..." })
Agent({ description: "Colors batch 2/4", prompt: "..." })
Agent({ description: "Colors batch 3/4", prompt: "..." })
Agent({ description: "Colors batch 4/4", prompt: "..." })
```

### Pattern 3: Icon Batching

**When:** >5 icons

**Flow:**
1. Call `get_metadata` → identify all icon nodes
2. Batch icons into groups of 5
3. Dispatch subagents in parallel (one per batch)
4. Each subagent:
   - Calls `get_screenshot` for each icon in its batch
   - Generates React component for each
   - Writes `.tsx` files
5. Main conversation creates `icons/index.ts` barrel export

**Example dispatch (18 icons):**
```typescript
// Single message with 4 Agent calls
Agent({ description: "Icons batch 1/4 (5 icons)", prompt: "..." })
Agent({ description: "Icons batch 2/4 (5 icons)", prompt: "..." })
Agent({ description: "Icons batch 3/4 (5 icons)", prompt: "..." })
Agent({ description: "Icons batch 4/4 (3 icons)", prompt: "..." })
```

### Pattern 4: Combined Large Extraction

**When:** >10 variables AND >5 icons

**Flow:**
1. Variable extraction with batching (Pattern 2)
2. Icon extraction with batching (Pattern 3)
3. Both run in parallel
4. Main conversation merges results

**Characteristics:**
- 8-12 subagents total
- 60-120 second execution
- Complex coordination but clean output

## Testing the Skill

**Testing infrastructure is not yet implemented.** Manually verify output by:

### Manual Validation

1. **Check TypeScript compilation:**
   ```bash
   cd <extraction-output-dir>
   npx tsc --noEmit theme.ts
   # Should show no errors
   ```

2. **Verify no placeholders:**
   ```bash
   grep -r "TODO\|FIXME\|placeholder" theme.ts icons/
   # Should return no results
   ```

3. **Check icon structure:**
   - Each icon file has `IconProps` interface
   - Props include `size`, `color`, `className`
   - SVG elements have `viewBox` attribute

4. **Visual inspection:**
   - Review generated color values match Figma
   - Check typography values are correct
   - Verify icon SVG paths are present (not empty)

### Expected Output

See the [examples/](examples/) directory for reference implementations:
- `theme.ts` - Raw token structure
- `theme.mui.ts` - MUI TypeScript theme
- `theme.mui.json` - MUI JSON theme

## Troubleshooting

### Skill Not Loading

**Symptom:** Claude doesn't recognize Figma extraction requests

**Check:**
1. Skill is in `~/.claude/skills/extracting-figma-tokens/`
2. `SKILL.md` exists and has proper frontmatter
3. User message includes Figma link AND extraction keywords

**Fix:** Copy skill to global location:
```bash
cp -r extracting-figma-tokens ~/.claude/skills/
```

### MCP Connection Failed

**Symptom:** "Cannot connect to Figma MCP server"

**Check:**
1. Figma Desktop app is running
2. Figma MCP server is configured in Claude Code settings
3. Figma file is open in Desktop app

**Fix:** Restart Figma Desktop, verify MCP server config

### Placeholder Code Generated

**Symptom:** Generated code has TODOs or hardcoded values

**Root cause:** Skill instructions not followed - values invented instead of extracted

**Check:**
```bash
grep -r "TODO\|FIXME" theme.ts icons/
# Should return no results
```

**Fix:** Re-extract with explicit instruction to call MCP tools for every value

### Subagents Not Spawning

**Symptom:** Large extraction (50+ variables) processed directly, context fills up

**Root cause:** Batching threshold not triggered or subagents dispatched sequentially

**Check:**
- Variable count >10? Should trigger batching
- Icon count >5? Should trigger batching
- Subagents dispatched in single message? Should be parallel

**Fix:** Update skill to check counts before processing, ensure parallel dispatch

### TypeScript Compilation Errors

**Symptom:** `npx tsc --noEmit theme.ts` shows errors

**Common issues:**
- Missing interface exports
- Type/value mismatch
- Incorrect nested structure

**Fix:** Check generated interfaces match value structure exactly

## Maintenance

### Updating the Skill

1. Edit `SKILL.md` with changes
2. Test with small extraction (verify no regressions)
3. Test with large extraction (verify batching works)
4. Manually validate outputs (see "Testing the Skill" section)
5. Update this ARCHITECTURE.md with any new patterns

### Adding New Token Types

Example: Adding border radius tokens

1. Update `SKILL.md` Step 3 to include border radius in variable extraction
2. Add TypeScript interface for border radius in Step 4 examples
3. Add example to `examples/` directory
4. Document the pattern here in ARCHITECTURE.md

### Changing Batch Sizes

Current thresholds:
- Variables: 10 per batch
- Icons: 5 per batch

To change:
1. Update thresholds in `SKILL.md` Step 3 and Step 5
2. Test with different file sizes
3. Document new thresholds here in ARCHITECTURE.md

## Example Output

### Small Extraction (8 colors, 3 typography, 4 icons)

**Files created:**
```
theme.ts                    # ~100 lines
icons/SearchIcon.tsx        # ~40 lines
icons/CloseIcon.tsx         # ~40 lines
icons/MenuIcon.tsx          # ~40 lines
icons/UserIcon.tsx          # ~40 lines
icons/index.ts              # ~10 lines
```

**Execution:** ~15 seconds, no subagents

### Large Extraction (52 variables, 18 icons)

**Files created:**
```
theme.ts                    # ~400 lines
icons/Icon1.tsx             # 18 files × ~40 lines
...
icons/Icon18.tsx
icons/index.ts              # ~25 lines
```

**Execution:** ~90 seconds, 10 subagents (6 variable batches, 4 icon batches)

## Best Practices

### For Users

1. **Open Figma file first** - Ensure file is open in Figma Desktop before extraction
2. **Provide node-id** - Include full URL with node-id parameter
3. **Start small** - Test with a single page before extracting entire design system
4. **Validate output** - Manually verify TypeScript compiles and values match Figma

### For Skill Development

1. **Never skip MCP calls** - Every value must come from Figma
2. **Batch early** - Check counts before processing, not during
3. **Parallel dispatch** - All subagents in single message
4. **Clear errors** - Surface connection/auth issues immediately
5. **Complete reports** - Always generate extraction report at end

## Integration Examples

### Using Generated Theme

```typescript
// In your React app
import { theme } from './theme';

function Button() {
  return (
    <button style={{
      backgroundColor: theme.colors.primary.main,
      color: theme.colors.text.primary,
      padding: theme.spacing.md,
      fontFamily: theme.typography.body.fontFamily,
    }}>
      Click me
    </button>
  );
}
```

### Using Generated Icons

```typescript
// In your React app
import { SearchIcon, CloseIcon } from './icons';

function SearchBar() {
  return (
    <div>
      <SearchIcon size={20} color="#666" />
      <input type="text" placeholder="Search..." />
      <CloseIcon size={16} color="currentColor" className="close-btn" />
    </div>
  );
}
```

## Related Resources

- **Figma MCP Server:** Local connection to Figma Desktop
- **Claude Code Skills:** Agent instruction format
- **MCP Protocol:** Tool-based model-context integration
- **TypeScript:** Type-safe theme definitions
- **React:** Icon component framework

## Version History

**Current:** v1.0
- Variable extraction with batching (>10 vars)
- Icon extraction with batching (>5 icons)
- TypeScript theme generation
- React icon components
- Parallel subagent dispatch
- Validation scripts

## Future Enhancements

Potential improvements:
1. **Component generation** - Extract Figma components as React components (not just tokens)
2. **Animation tokens** - Extract Figma motion/animation properties
3. **Responsive tokens** - Extract breakpoint-specific values
4. **Theme variants** - Better light/dark mode handling
5. **CSS generation** - Option to generate CSS variables instead of TypeScript
6. **Batch resumption** - Resume partial extractions if interrupted

## Contributing

To improve this skill:

1. Fork/clone this directory
2. Make changes to `SKILL.md`
3. Test with real Figma files (small and large)
4. Manually validate outputs
5. Document changes in ARCHITECTURE.md
6. Submit PR or share updated skill

## Support

**Issues:**
- Skill not loading → Check installation path
- MCP connection → Verify Figma Desktop running
- Generated code errors → Manually validate with TypeScript compiler
- Performance issues → Check subagent parallelization

**Questions:**
- How batching works → See "Batching for Scale" section
- Token mapping → See "Semantic Token Naming" section  
- Icon extraction → See "Icon Component Pattern" section
- Testing → See "Testing the Skill" section

---

**Last updated:** 2026-06-18  
**Skill version:** 1.0  
**Compatible with:** Claude Code 2.0+, Figma Desktop MCP server
