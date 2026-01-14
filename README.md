# Texas Home Services Finder

A modern web application helping Texas homeowners find local service providers for home improvement needs.

## Quick Start

### Prerequisites
- Node.js 18+ installed
- Google Places API key (with Places API and Places Photos API enabled)

### Installation

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.local.example .env.local
# Edit .env.local and add your Google Places API key

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the application.

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Icons:** Lucide React
- **API:** Google Places API
- **Deployment:** Netlify

## Project Structure

```
├── app/
│   ├── page.tsx                 # Homepage
│   ├── search/page.tsx          # Search results page
│   ├── api/
│   │   ├── search/route.ts      # Search API endpoint
│   │   ├── place/[id]/route.ts  # Place details endpoint
│   │   └── photo/route.ts       # Photo proxy endpoint
│   ├── layout.tsx               # Root layout
│   └── globals.css              # Global styles
├── components/
│   ├── SearchBar.tsx            # Location search input
│   ├── CategoryCard.tsx         # Service category card
│   ├── CategoryGrid.tsx         # Category cards grid
│   ├── ResultCard.tsx           # Business result card
│   ├── ResultsGrid.tsx          # Results grid
│   ├── BusinessDetail.tsx       # Business detail modal
│   └── LoadingSkeleton.tsx      # Loading skeleton
├── lib/
│   ├── google-places.ts         # Google Places API helpers
│   ├── types.ts                 # TypeScript interfaces
│   ├── constants.ts             # App constants
│   └── utils.ts                 # Utility functions
└── public/                      # Static assets
```

## Service Categories

The app supports 7 home service categories:
1. Concrete
2. Electrical
3. Plumbing
4. Roofing
5. HVAC / A/C
6. Painting
7. General Contractor

## Geographic Coverage

Currently serving:
- **Houston Metro:** Harris, Fort Bend, Montgomery, Brazoria, Galveston counties
- **Austin Metro:** Travis, Williamson, Hays counties
- **Dallas-Fort Worth Metro:** Dallas, Tarrant, Collin, Denton counties

## Development

### Adding New Features

1. Check `PROJECT_STATUS.md` for current development phase
2. Follow existing patterns for components and API routes
3. Use TypeScript types from `lib/types.ts`
4. Follow design system (see Design section below)

### API Routes

All Google Places API calls are made server-side to keep the API key secure:

- `POST /api/search` - Search for service providers
- `GET /api/place/[id]` - Get detailed business information
- `GET /api/photo?ref={ref}&width={width}` - Proxy photo requests

### Environment Variables

Required environment variables:
- `GOOGLE_PLACES_API_KEY` - Your Google Places API key

## Design System

### Colors
- **Primary:** Blue (#0284c7) - Trust, professionalism
- **Accent:** Amber (#eab308) - Warmth, home
- **Neutral:** Gray scale for backgrounds and text

### Typography
- System font stack for optimal performance
- Clear hierarchy with size and weight

### Components
- Cards: 8-12px border radius, subtle shadows
- Spacing: Generous padding and whitespace
- Transitions: Smooth hover effects
- Responsive: Mobile-first approach

### Breakpoints
- Mobile: < 768px (1 column)
- Tablet: 768px - 1024px (2 columns)
- Desktop: > 1024px (3-4 columns)

## Deployment

### Netlify

The app is configured for Netlify deployment:

```bash
# Build for production
npm run build

# Deploy to Netlify
# Netlify will automatically detect Next.js and configure accordingly
```

Make sure to set `GOOGLE_PLACES_API_KEY` in Netlify environment variables.

## Out of Scope (MVP)

The following features are intentionally excluded from the MVP:
- User authentication/accounts
- Favorites or saved businesses
- Booking/scheduling system
- Review submission
- Map view of results
- Advanced filters
- Business owner dashboard

## Contributing

1. Check `PROJECT_STATUS.md` for task assignments
2. Create components following existing patterns
3. Maintain TypeScript strict mode
4. Follow design system guidelines
5. Test responsiveness on all breakpoints

## License

Private project - All rights reserved
