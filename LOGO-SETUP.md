# Logo Installation Guide

## 📥 How to Add Your Logo

### Step 1: Save the Logo Image
1. Save the logo image you provided as: `chainvault-logo.png`
2. Place it in the `/public` folder of your project
3. Path should be: `d:\Project\web3-cloud-backup (1)\public\chainvault-logo.png`

### Step 2: Logo Specifications
The logo component expects:
- **Format**: PNG with transparent background (or black background)
- **Size**: 80x80 pixels (recommended)
- **Name**: `chainvault-logo.png`
- **Location**: `/public/` folder

### Alternative: Use SVG Version
If you prefer to use an SVG version, update the Logo component:

```tsx
// In components/logo.tsx, change line 31:
src="/chainvault-logo.svg"  // instead of .png
```

### Current Status
✅ Logo component updated to use image
✅ Supports 3 sizes: sm (32px), md (48px), lg (80px)
✅ Hover effects and animations included
✅ Next.js Image optimization enabled

### Temporary Fallback
Until you add the image, you can use the SVG version in `/public/chainvault-logo.svg`

### Quick Copy Command
```bash
# Copy your logo to the correct location
copy "path\to\your\logo.png" "d:\Project\web3-cloud-backup (1)\public\chainvault-logo.png"
```

## 🎨 Logo Image Specs (from your attachment)
- Isometric cube design
- Black background with rounded corners
- Gold/tan colored box with black interior
- Perfect for Web3/blockchain branding
