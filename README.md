# Romeo Lane Meerut

A modern, elegant landing page for Romeo Lane - an upscale fine dining restaurant located in Meerut, India. This website showcases the restaurant's premium ambiance, chef-crafted menu, and provides an easy way for customers to make reservations.

## Features

- **Responsive Design** - Fully optimized for desktop, tablet, and mobile devices
- **Smooth Animations** - Elegant transitions and micro-interactions using Framer Motion
- **Interactive Gallery** - Showcase restaurant ambiance and dishes
- **Online Reservation** - Direct contact options for table bookings
- **Menu Highlights** - Featured dishes with beautiful presentation
- **Modern UI/UX** - Clean, sophisticated design with premium aesthetics

## Tech Stack

- **React 19** - Modern UI library
- **TypeScript** - Type-safe development
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Lucide React** - Beautiful icon set

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/RomeoLane-main.git
cd RomeoLane-main
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## Build for Production

To create a production build:

```bash
npm run build
```

The optimized files will be in the `dist` directory.

To preview the production build locally:

```bash
npm run preview
```

## Project Structure

```
RomeoLane-main/
├── components/          # React components
│   ├── Navbar.tsx      # Navigation bar with mobile menu
│   ├── Hero.tsx        # Hero section with CTA
│   ├── Experience.tsx  # Restaurant experience section
│   ├── WhyUs.tsx       # Why choose us section
│   ├── MenuHighlights.tsx  # Featured menu items
│   ├── Reservation.tsx # Contact and reservation section
│   ├── Gallery.tsx     # Image gallery
│   └── Footer.tsx      # Footer with links
├── App.tsx             # Main app component
├── index.tsx           # Entry point
├── types.ts            # TypeScript type definitions
├── index.html          # HTML template
└── vite.config.ts      # Vite configuration
```

## Customization

### Colors

The color scheme is defined in `index.html` using Tailwind's configuration:

- **Brand Dark**: `#0f172a` (Slate 900)
- **Brand Gold**: `#d4af37` (Gold accent)
- **Brand Charcoal**: `#1e293b` (Slate 800)

### Fonts

The project uses Google Fonts:
- **Playfair Display** - Elegant serif for headings
- **Lato** - Clean sans-serif for body text

### Contact Information

Update the phone number in the following files:
- `components/Navbar.tsx`
- `App.tsx` (sticky mobile button)
- `components/Reservation.tsx`

## Deployment

This project can be deployed to various platforms:

### Vercel
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm run build
# Drag and drop the 'dist' folder to Netlify
```

### GitHub Pages
```bash
npm run build
# Deploy the 'dist' folder to gh-pages branch
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For any inquiries about Romeo Lane restaurant:
- **Phone**: +91 9520934111
- **Location**: Meerut, India

---

Built with ❤️ for Romeo Lane Meerut
