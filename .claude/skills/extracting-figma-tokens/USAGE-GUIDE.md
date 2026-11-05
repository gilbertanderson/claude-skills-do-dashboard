# 🎨 How to Use Figma Design Tokens (Kid-Friendly Guide)

> **What are design tokens?** Think of them as a recipe book for your app's look and feel. Instead of hardcoding colors and fonts everywhere, you use these tokens like ingredients. Change one value = update your entire app!

## 📦 What You Get After Extraction

When you extract design tokens from Figma, you get these files:

```
your-theme-tokens/
├── theme.ts              # Raw values (advanced users)
├── theme.mui.ts          # Material-UI theme (beginners - start here!)
├── theme.mui.json        # JSON version (for dynamic loading)
├── example-mui-usage.tsx # Copy-paste examples
└── icons/                # Icon components (if extracted)
```

---

## 🚀 Quick Start (5 Minutes)

### Step 1: Install Material-UI

Open your terminal and run:

```bash
npm install @mui/material @emotion/react @emotion/styled
```

### Step 2: Import the theme

In your main `App.tsx` or `App.js` file:

```typescript
import { ThemeProvider } from '@mui/material/styles';
import { spectralTheme } from './your-theme-tokens/theme.mui';
```

### Step 3: Wrap your app

```typescript
function App() {
  return (
    <ThemeProvider theme={spectralTheme}>
      {/* Everything in here can now use your theme colors! */}
      <YourComponents />
    </ThemeProvider>
  );
}
```

### Step 4: Use the colors!

```typescript
import { Button, Typography, Box } from '@mui/material';

function MyComponent() {
  return (
    <>
      {/* Blue button using primary color from Figma */}
      <Button variant="contained" color="primary">
        Click Me
      </Button>

      {/* Heading using the font size from Figma */}
      <Typography variant="h1">
        My Heading
      </Typography>

      {/* Box with blue background */}
      <Box sx={{ bgcolor: 'primary.main', color: 'white', p: 2 }}>
        Content in a blue box
      </Box>
    </>
  );
}
```

**🎉 That's it!** Your app now uses the exact colors and fonts from Figma.

---

## 🎨 Understanding Colors

### How to use color names

```typescript
// Primary colors (usually your brand blue/main color)
<Button color="primary">Blue Button</Button>
<Box sx={{ bgcolor: 'primary.main' }}>Blue box</Box>
<Box sx={{ bgcolor: 'primary.light' }}>Light blue box</Box>
<Box sx={{ bgcolor: 'primary.dark' }}>Dark blue box</Box>

// Secondary colors (usually an accent color)
<Button color="secondary">Secondary Button</Button>

// Text colors (for readable text)
<Typography color="text.primary">Main text</Typography>
<Typography color="text.secondary">Lighter text</Typography>
<Typography color="text.disabled">Disabled text</Typography>

// Grey scale
<Box sx={{ bgcolor: 'grey.100' }}>Lightest grey</Box>
<Box sx={{ bgcolor: 'grey.500' }}>Medium grey</Box>
<Box sx={{ bgcolor: 'grey.800' }}>Dark grey</Box>
```

### Color anatomy

Each color has **shades**:

- `.light` → Lighter version (for hover effects, backgrounds)
- `.main` → The main color (default)
- `.dark` → Darker version (for active states, emphasis)

---

## ✍️ Understanding Typography (Fonts)

### Typography variants

```typescript
// Headings (big to small)
<Typography variant="h1">Biggest Heading</Typography>
<Typography variant="h2">Second Biggest</Typography>
<Typography variant="h6">Smallest Heading</Typography>

// Body text
<Typography variant="body1">Regular paragraph text</Typography>
<Typography variant="body2">Smaller paragraph text</Typography>

// Special text
<Typography variant="caption">Small caption text</Typography>
<Typography variant="button">BUTTON TEXT</Typography>
```

### What's included

Each typography style has:
- **Font family** - Which font to use (e.g., "Open Sans")
- **Font size** - How big the text is (e.g., 18px)
- **Font weight** - How bold (e.g., 600 = semi-bold)
- **Line height** - Space between lines (e.g., 24px)
- **Letter spacing** - Space between letters (e.g., 0.25px)

---

## 📏 Understanding Spacing

### How spacing works in MUI

MUI uses a **multiplier system**. Your theme has a base spacing unit (usually 8px).

```typescript
// sx prop spacing shortcuts
<Box sx={{ p: 1 }}>Padding: 1 × 8px = 8px</Box>
<Box sx={{ p: 2 }}>Padding: 2 × 8px = 16px</Box>
<Box sx={{ p: 3 }}>Padding: 3 × 8px = 24px</Box>

// Specific sides
<Box sx={{ pt: 2 }}>Padding-top: 16px</Box>
<Box sx={{ pb: 2 }}>Padding-bottom: 16px</Box>
<Box sx={{ pl: 2 }}>Padding-left: 16px</Box>
<Box sx={{ pr: 2 }}>Padding-right: 16px</Box>

// Margin works the same way
<Box sx={{ m: 2 }}>Margin: 16px</Box>
<Box sx={{ mt: 1 }}>Margin-top: 8px</Box>
```

### Common spacing values

- `p: 0.5` → 4px (tiny)
- `p: 1` → 8px (small)
- `p: 2` → 16px (medium - most common)
- `p: 3` → 24px (large)
- `p: 4` → 32px (extra large)

---

## 🎯 Real-World Examples

### Example 1: A Card Component

```typescript
import { Card, CardContent, Typography, Button } from '@mui/material';

function MyCard() {
  return (
    <Card sx={{ maxWidth: 400, p: 2 }}>
      <CardContent>
        {/* Uses h1 heading style from Figma */}
        <Typography variant="h1" gutterBottom>
          Card Title
        </Typography>
        
        {/* Uses body1 text style from Figma */}
        <Typography variant="body1" color="text.secondary" paragraph>
          This is some description text. It uses the exact font and size
          from your Figma design file.
        </Typography>
        
        {/* Uses primary blue from Figma */}
        <Button variant="contained" color="primary">
          Learn More
        </Button>
      </CardContent>
    </Card>
  );
}
```

### Example 2: A Navigation Bar

```typescript
import { AppBar, Toolbar, Typography, Button, Box } from '@mui/material';

function NavBar() {
  return (
    <AppBar position="static">
      <Toolbar>
        {/* Logo text using h6 style */}
        <Typography variant="h6" sx={{ flexGrow: 1 }}>
          My App
        </Typography>
        
        {/* Navigation buttons with spacing */}
        <Box sx={{ display: 'flex', gap: 2 }}>
          <Button color="inherit">Home</Button>
          <Button color="inherit">About</Button>
          <Button color="inherit">Contact</Button>
        </Box>
      </Toolbar>
    </AppBar>
  );
}
```

### Example 3: A Form

```typescript
import { TextField, Button, Box } from '@mui/material';

function ContactForm() {
  return (
    <Box
      component="form"
      sx={{
        display: 'flex',
        flexDirection: 'column',
        gap: 2,         // 16px spacing between elements
        maxWidth: 400,
      }}
    >
      <TextField
        label="Your Name"
        variant="outlined"
        fullWidth
      />
      
      <TextField
        label="Your Email"
        type="email"
        variant="outlined"
        fullWidth
      />
      
      <TextField
        label="Message"
        multiline
        rows={4}
        variant="outlined"
        fullWidth
      />
      
      <Button
        variant="contained"
        color="primary"
        size="large"
      >
        Send Message
      </Button>
    </Box>
  );
}
```

---

## 🔧 Common Customizations

### How to change a color globally

Edit `theme.mui.ts`:

```typescript
palette: {
  primary: {
    main: '#007ea8',  // ← Change this to change ALL primary colors
    light: '#00b8f3',
    dark: '#006385',
  }
}
```

Now every `<Button color="primary">` and `bgcolor: 'primary.main'` uses the new color!

### How to add your own custom color

Add it to the palette:

```typescript
palette: {
  primary: { ... },
  secondary: { ... },
  
  // Add your custom color
  success: {
    main: '#4caf50',    // Green for success messages
    light: '#80e27e',
    dark: '#087f23',
  },
  
  danger: {
    main: '#f44336',    // Red for errors
  }
}
```

Use it:

```typescript
<Button sx={{ bgcolor: 'success.main' }}>Success</Button>
<Box sx={{ bgcolor: 'danger.main' }}>Error</Box>
```

### How to override a component style globally

In `theme.mui.ts`, add a `components` section:

```typescript
export const themeOptions: ThemeOptions = {
  palette: { ... },
  typography: { ... },
  
  // Override component defaults
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          borderRadius: 8,        // Make all buttons rounded
          textTransform: 'none',  // Don't uppercase button text
        }
      }
    }
  }
}
```

---

## 🎓 Advanced: Using Raw Tokens

If you're not using Material-UI, use the raw tokens from `theme.ts`:

### With Styled Components

```typescript
import styled from 'styled-components';
import { theme } from './theme';

const Button = styled.button`
  background-color: ${theme.colors.primary.main};
  color: ${theme.colors.whiteText.primary};
  font-family: ${theme.typography.fontFamily.body};
  font-size: ${theme.typography.fontSize.md};
  padding: ${theme.spacing.md};
  border-radius: 4px;
`;
```

### With plain CSS

```css
:root {
  --color-primary: #007ea8;
  --color-text: #333333;
  --font-body: 'Open Sans', sans-serif;
  --spacing-md: 16px;
}

.my-button {
  background-color: var(--color-primary);
  color: white;
  font-family: var(--font-body);
  padding: var(--spacing-md);
}
```

---

## ❓ Troubleshooting

### Error: "Module not found: Can't resolve './theme.mui'"

**Problem:** The import path is wrong.

**Fix:** Check where your theme files are located. If they're in `src/theme/theme.mui.ts`, import like this:

```typescript
import { spectralTheme } from './theme/theme.mui';
```

### Colors aren't showing up

**Problem:** You forgot to wrap your app with ThemeProvider.

**Fix:** Make sure your App.tsx has:

```typescript
<ThemeProvider theme={spectralTheme}>
  <YourApp />
</ThemeProvider>
```

### Text looks wrong

**Problem:** MUI needs a CSS baseline to reset browser defaults.

**Fix:** Add `CssBaseline` inside ThemeProvider:

```typescript
import { CssBaseline } from '@mui/material';

<ThemeProvider theme={spectralTheme}>
  <CssBaseline />  {/* Add this! */}
  <YourApp />
</ThemeProvider>
```

### How do I see what colors are available?

**Check the theme file:** Open `theme.mui.ts` and look at the `palette` section. Every color listed there can be used.

Or use console in your component:

```typescript
import { useTheme } from '@mui/material/styles';

function MyComponent() {
  const theme = useTheme();
  console.log(theme.palette);  // See all colors
  console.log(theme.typography);  // See all fonts
  return <div>Check your console!</div>;
}
```

---

## 📚 Quick Reference Cheat Sheet

### Colors
```typescript
color="primary"              // Main brand color
color="secondary"            // Accent color
color="text.primary"         // Main text color
color="text.secondary"       // Lighter text
bgcolor: 'primary.main'      // Background: main brand color
bgcolor: 'primary.light'     // Background: lighter brand color
bgcolor: 'grey.100'          // Background: lightest grey
```

### Typography
```typescript
variant="h1"    // Biggest heading
variant="h6"    // Smallest heading
variant="body1" // Normal text
variant="body2" // Smaller text
```

### Spacing (multiply by 8)
```typescript
p: 1    // Padding: 8px
p: 2    // Padding: 16px
p: 3    // Padding: 24px
m: 2    // Margin: 16px
gap: 2  // Gap: 16px
```

### Common sx props
```typescript
sx={{
  p: 2,                    // Padding all sides
  pt: 1, pb: 1,           // Padding top/bottom only
  m: 2,                    // Margin all sides
  bgcolor: 'primary.main', // Background color
  color: 'white',          // Text color
  borderRadius: 2,         // Rounded corners
  boxShadow: 1,           // Drop shadow
}}
```

---

## 🌟 Next Steps

1. **Play with the example file** - Open `example-mui-usage.tsx` and modify it
2. **Build a simple page** - Try making a card or form using the examples above
3. **Customize the theme** - Add your own colors or change existing ones
4. **Extract icons** - If you have icons in Figma, extract them as React components

**Need help?** Check the [Material-UI documentation](https://mui.com/material-ui/getting-started/)

**Found a color that's wrong?** Re-run the Figma extraction to sync with the latest design updates!
