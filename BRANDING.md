# ChainVault - Brand Guidelines

## 🎨 Brand Identity

### Name
**ChainVault**

**Tagline:** "Your data, your control"

**Full Description:** "Decentralized encrypted storage on IPFS & Polkadot"

---

## 🔷 Logo Specifications

### Logo Design Concept
The ChainVault logo combines:
- **Vault/Lock** symbolizing security and protection
- **Chain Links** representing blockchain and decentralization
- **Gradient Background** suggesting modernity and Web3

### Logo Sizes
```
Small (sm):   32px × 32px   (Sidebar, mobile)
Medium (md):  48px × 48px   (Desktop navigation)
Large (lg):   80px × 80px   (Landing page, marketing)
```

### CSS Specifications
```css
/* Logo Container */
.logo {
  width: 80px;
  height: 80px;
  border-radius: 20px;
  background: linear-gradient(135deg, #F97316 0%, #EA580C 50%, #C2410C 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 10px 30px rgba(249, 115, 22, 0.2);
  transition: transform 0.2s ease;
}

.logo:hover {
  transform: scale(1.05);
}

/* Logo Icon (SVG) */
.logo-icon {
  width: 40px;
  height: 40px;
  color: white;
}
```

---

## 🎨 Color Palette

### Primary Colors
```
Orange 500:  #F97316  (Primary brand color)
Orange 600:  #EA580C  (Hover states)
Orange 700:  #C2410C  (Active states)
```

### Secondary Colors
```
Gray 950:    #0A0A0A  (Background)
Gray 900:    #1A1A1A  (Cards, panels)
Gray 800:    #2A2A2A  (Borders, dividers)
Gray 400:    #9CA3AF  (Secondary text)
White:       #FFFFFF  (Primary text)
```

### Accent Colors
```
Green 500:   #22C55E  (Success, uploads)
Blue 500:    #3B82F6  (Info, downloads)
Purple 500:  #A855F7  (Shared items)
Red 500:     #EF4444  (Delete, errors)
```

---

## 📝 Typography

### Font Family
```
Primary:     Geist Sans (Body text, headings)
Monospace:   Geist Mono (Code, addresses, CIDs)
```

### Font Sizes
```
Display:     48-72px  (Hero headings)
Heading 1:   32-40px  (Page titles)
Heading 2:   24-28px  (Section titles)
Heading 3:   18-20px  (Card titles)
Body:        14-16px  (Regular text)
Small:       12-14px  (Captions, metadata)
```

---

## 🖼️ Logo Usage

### Logo Files
```
/public/chainvault-logo.svg     (Full 80×80px logo)
/public/favicon.svg             (32×32px favicon)
/components/logo.tsx            (React component)
```

### Logo Component Props
```typescript
<Logo 
  size="sm" | "md" | "lg"    // Size variant
  showText={boolean}          // Show "ChainVault" text
  className={string}          // Additional classes
/>
```

### Logo Variants

**Full Logo with Text** (Landing page, desktop sidebar)
```tsx
<Logo size="lg" showText={true} />
```

**Icon Only** (Mobile, collapsed sidebar)
```tsx
<Logo size="sm" showText={false} />
```

**Medium with Text** (Desktop navigation)
```tsx
<Logo size="md" showText={true} />
```

---

## 🎯 Brand Applications

### Navigation
- **Desktop:** Medium logo with text
- **Mobile:** Small logo without text
- **Sidebar:** Dynamic based on expanded/collapsed state

### Marketing Materials
- **Website Header:** Large logo with full text
- **Social Media:** 80×80px logo (square format)
- **App Icons:** 512×512px, 256×256px, 128×128px versions

### File Formats
- **SVG:** Primary format (scalable, web-optimized)
- **PNG:** Backup format with transparent background
- **ICO:** Favicon format for browser support

---

## 🚫 Logo Don'ts

❌ Don't change the color gradient
❌ Don't distort or stretch the logo
❌ Don't add drop shadows or effects
❌ Don't place on busy backgrounds
❌ Don't rotate the logo
❌ Don't change the lock/vault icon design
❌ Don't use outdated "Nexo" branding

---

## ✅ Brand Voice

### Tone
- **Professional** yet approachable
- **Security-focused** without being intimidating
- **Technical** but accessible
- **Empowering** users with control

### Key Messages
1. "Your data, your control"
2. "Truly decentralized storage"
3. "Encrypted at the source"
4. "Powered by IPFS & Polkadot"
5. "No middlemen, just you"

### Example Copy
```
Landing Page:
"ChainVault - Your data, your control"
"Secure, encrypted, decentralized file storage powered by IPFS and Polkadot"

Upload Modal:
"Upload and encrypt your files securely"
"Your files are encrypted locally before upload"

Settings:
"Manage your encryption keys and preferences"
"Export your key for backup - keep it safe"
```

---

## 📐 Spacing & Layout

### Logo Clearspace
Maintain minimum clearspace equal to 25% of logo width on all sides

```
Minimum clearspace: 20px (for 80px logo)
```

### Logo Placement
- **Top Left:** Primary position (navigation)
- **Center:** Hero sections, loading screens
- **Small:** Footer, mobile headers

---

## 🌐 Web Integration

### HTML Meta Tags
```html
<title>ChainVault - Decentralized Storage</title>
<meta name="description" content="Secure, encrypted, decentralized file storage powered by IPFS and Polkadot" />
<link rel="icon" href="/favicon.svg" type="image/svg+xml" />
<link rel="apple-touch-icon" href="/chainvault-logo.svg" />
```

### Open Graph Tags
```html
<meta property="og:title" content="ChainVault - Decentralized Storage" />
<meta property="og:description" content="Your data, your control" />
<meta property="og:image" content="/chainvault-logo.svg" />
<meta property="og:type" content="website" />
```

### Social Media
```
Twitter: @ChainVault
GitHub: github.com/chainvault
Discord: discord.gg/chainvault
```

---

## 🎨 UI Component Styling

### Buttons
```css
Primary:
  background: #F97316 (Orange 500)
  hover: #EA580C (Orange 600)
  active: #C2410C (Orange 700)

Secondary:
  border: 1px solid #2A2A2A
  background: transparent
  hover: #1A1A1A
```

### Cards
```css
background: #0A0A0A (Gray 950)
border: 1px solid #1A1A1A (Gray 900)
border-radius: 12px
padding: 24px
```

### Badges
```css
Color-coded by status:
Success:    bg-green-500/10, text-green-400
Info:       bg-blue-500/10, text-blue-400
Warning:    bg-orange-500/10, text-orange-400
Error:      bg-red-500/10, text-red-400
```

---

## 📱 Responsive Guidelines

### Breakpoints
```
Mobile:     < 768px
Tablet:     768px - 1024px
Desktop:    > 1024px
```

### Logo Responsive Behavior
```
Mobile:     Icon only (32px)
Tablet:     Medium with text (48px)
Desktop:    Large with text (64-80px)
```

---

## 🔐 Brand Assets

All brand assets are located in:
```
/public/chainvault-logo.svg    - Full logo
/public/favicon.svg            - Favicon
/components/logo.tsx           - Logo component
```

---

## 📄 Version History

**v1.0.0** - October 29, 2025
- Initial ChainVault rebrand from "Nexo"
- Logo design with vault and chain concept
- Orange gradient color scheme
- Comprehensive brand guidelines

---

## 📞 Brand Contact

For brand guidelines questions or asset requests:
- Email: brand@chainvault.io
- Design Team: design@chainvault.io

---

**Built with ❤️ for the decentralized web**
