
==================== package.json ====================
{

  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite --port=3000 --host=0.0.0.0",
    "build": "vite build",
    "preview": "vite preview",
    "clean": "rm -rf dist server.js",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^2.4.0",
    "@tailwindcss/vite": "^4.3.3",
    "@vitejs/plugin-react": "^6.1.1",
    "lucide-react": "^0.546.0",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "vite": "^8.3.0",
    "express": "^4.21.2",
    "dotenv": "^17.2.3"
  },
  "devDependencies": {
    "@types/node": "^22.14.0",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.25.0",
    "tailwindcss": "^4.3.3",
    "tsx": "^4.21.0",
    "typescript": "^7.0.2",
    "@types/express": "^4.17.21"
  }
}

==================== metadata.json ====================
{
  "name": "حلويات ومعجنات الحلبي | Al-Halabi Sweets & Pastries",
  "description": "حلويات ومعجنات الحلبي في بابل - قضاء الهاشمية: حلويات شرقية أصيلة ومعجنات طازجة مع التوصيل لجميع المناطق والطلب المباشر عبر واتساب.",
  "requestFramePermissions": [],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
}

==================== tsconfig.json ====================
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "types": ["vite/client"],
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": [
        "./*"
      ]
    },
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "exclude": ["dist"]
}

==================== vite.config.ts ====================
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import fs from 'fs';
import path from 'path';
import {defineConfig} from 'vite';

export default defineConfig(() => {
  return {
    plugins: [
      react(),
      tailwindcss(),
      // Copies src/assets into dist/ so root-relative URLs like
      // "/src/assets/images/..." (e.g. generate_image output) still resolve
      // in production builds. Do not remove.
      {
        name: 'copy-unbundled-src-assets',
        apply: 'build',
        closeBundle(error?: Error): void {
          if (error) {
            return;
          }
          const distDir = path.resolve(__dirname, 'dist');
          const srcAssets = path.resolve(__dirname, 'src/assets');
          const distAssets = path.resolve(distDir, 'src/assets');
          if (fs.existsSync(distDir) && fs.existsSync(srcAssets)) {
            fs.cpSync(srcAssets, distAssets, {recursive: true, force: true});
          }
        },
      },
    ],
    // Pre-bundle pre-installed React hook libraries at boot so lazy discovery
    // with HMR disabled cannot split React across mismatched .vite/deps hashes.
    optimizeDeps: {
      include: ['react', 'react-dom', 'react-dom/client', 'lucide-react'],
    },
    resolve: {
      dedupe: ['react', 'react-dom'],
      alias: {
        '@': path.resolve(__dirname, '.'),
      },
    },
    server: {
      // HMR is disabled in AI Studio via DISABLE_HMR env var.
      // Do not modify—file watching is disabled to prevent flickering during agent edits.
      hmr: process.env.DISABLE_HMR !== 'true',
      // Disable file watching when DISABLE_HMR is true to save CPU during agent edits.
      watch: process.env.DISABLE_HMR === 'true' ? null : {},
    },
  };
});

==================== index.html ====================
<!doctype html>
<html lang="ar" dir="rtl">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>حلويات ومعجنات الحلبي | Al-Halabi Sweets & Pastries</title>
    <meta
      name="description"
      content="حلويات ومعجنات الحلبي في بابل - قضاء الهاشمية، شارع المستشفى. حلويات شرقية ومعجنات طازجة يومياً مع التوصيل لجميع المناطق والدفع نقداً أو عبر كي كارد."
    />
    <meta property="og:title" content="حلويات ومعجنات الحلبي | Al-Halabi Sweets & Pastries" />
    <meta
      property="og:description"
      content="تشكيلة فاخرة من الحلويات الشرقية والمعجنات الطازجة في بابل - قضاء الهاشمية مع خدمة التوصيل والطلب المباشر عبر واتساب."
    />
    <meta property="og:type" content="website" />
    <meta name="twitter:card" content="summary_large_image" />
    <link rel="icon" href="/src/assets/images/halabi_brand_logo_harmonized_1797530094175.jpg" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>

==================== src/types.ts ====================
export type Lang = 'ar' | 'en';

export type PageRoute = 'home' | 'menu' | 'offers' | 'about' | 'contact';

export type ProductCategory =
  | 'all'
  | 'petit-four'
  | 'sables'
  | 'sweets'
  | 'cakes'
  | 'pieces';

export type PaymentMethod = 'cash' | 'qicard';

export interface ProductVariant {
  id: string;
  labelAr: string;
  labelEn: string;
  priceIqd: number;
}

export interface ProductFlavor {
  id: string;
  labelAr: string;
  labelEn: string;
}

export interface Product {
  id: string;
  category: Exclude<ProductCategory, 'all'>;
  nameAr: string;
  nameEn: string;
  subtitleAr: string;
  subtitleEn: string;
  descriptionAr: string;
  descriptionEn: string;
  ingredientsAr: string;
  ingredientsEn: string;
  image: string;
  featured?: boolean;
  availabilityTagAr?: string;
  availabilityTagEn?: string;
  flavors?: ProductFlavor[];
  variants: ProductVariant[];
}

export interface CartItem {
  key: string; // `${productId}__${flavorId || 'std'}__${variantId}`
  productId: string;
  flavorId?: string;
  variantId: string;
  nameAr: string;
  nameEn: string;
  variantLabelAr: string;
  variantLabelEn: string;
  priceIqd: number;
  image: string;
  quantity: number;
}

export interface OfferItem {
  id: string;
  titleAr: string;
  titleEn: string;
  subtitleAr: string;
  subtitleEn: string;
  includesAr: string[];
  includesEn: string[];
  originalPriceIqd: number;
  offerPriceIqd: number;
  image: string;
  audienceAr: string;
  audienceEn: string;
}

export interface CustomerReview {
  id: string;
  nameAr: string;
  nameEn: string;
  roleAr: string;
  roleEn: string;
  quoteAr: string;
  quoteEn: string;
  rating: number;
  orderContextAr: string;
  orderContextEn: string;
}

export interface GalleryPhoto {
  id: string;
  image: string;
  titleAr: string;
  titleEn: string;
  captionAr: string;
  captionEn: string;
  categoryAr: string;
  categoryEn: string;
}

==================== src/index.css ====================
@import "tailwindcss";

@theme {
  --font-sans: "IBM Plex Sans Arabic", system-ui, -apple-system, sans-serif;
  --font-display: "Amiri", Georgia, serif;

  --color-cream-canvas: #faf7f2;
  --color-cream-surface: #f3ece0;
  --color-cream-border: #e3d6c2;
  --color-espresso: #241710;
  --color-espresso-soft: #3a261b;
  --color-cacao-muted: #665143;
  --color-halabi-gold: #b88324;
  --color-halabi-gold-hover: #9c6d19;
  --color-halabi-gold-tint: #f5ead4;
  --color-pistachio: #48663a;
}

@layer base {
  html {
    background-color: var(--color-cream-canvas);
    color: var(--color-espresso);
    font-family: var(--font-sans);
    scroll-behavior: smooth;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  body {
    overflow-x: hidden;
  }

  ::selection {
    background-color: #f0dfbc;
    color: #241710;
  }

  h1,
  h2,
  .font-display {
    font-family: var(--font-display);
    text-wrap: balance;
  }

  @media (prefers-reduced-motion: reduce) {
    html {
      scroll-behavior: auto;
    }
    *,
    *::before,
    *::after {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
    }
  }
}

.tabular-nums {
  font-variant-numeric: tabular-nums;
}

.halabi-card {
  box-shadow: 0 1px 2px rgba(36, 23, 16, 0.04);
  transition: transform 180ms cubic-bezier(0.16, 1, 0.3, 1),
    box-shadow 180ms cubic-bezier(0.16, 1, 0.3, 1),
    border-color 180ms cubic-bezier(0.16, 1, 0.3, 1);
}

.halabi-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 26px -14px rgba(36, 23, 16, 0.22);
  border-color: #d6c09d;
}

.halabi-media-shadow {
  box-shadow: 0 16px 36px -22px rgba(36, 23, 16, 0.28);
}

/* Refined scrollbar for drawers and tables */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: #f3ece0;
}

::-webkit-scrollbar-thumb {
  background: #d2c0a3;
  border-radius: 999px;
}

::-webkit-scrollbar-thumb:hover {
  background: #b88324;
}

==================== src/main.tsx ====================
import {createRoot} from 'react-dom/client';
import App from './App.tsx';
import './index.css';

createRoot(document.getElementById('root')!).render(<App />);

==================== src/data/catalog.ts ====================
import { CustomerReview, GalleryPhoto, OfferItem, Product } from '../types';

export const STORE_INFO = {
  phones: [
    { display: '07801642228', international: '9647801642228', primaryWhatsapp: true },
    { display: '07601105184', international: '9647601105184', primaryWhatsapp: false },
    { display: '07873396294', international: '9647873396294', primaryWhatsapp: false },
  ],
  addressAr: 'بابل، قضاء الهاشمية، شارع المستشفى، مجاور مدرسة رام الله',
  addressEn: 'Babylon, Al-Hashimiya District, Hospital Street, next to Ramallah School',
  hoursAr: 'يومياً من 8:00 صباحاً حتى 12:30 بعد منتصف الليل',
  hoursEn: 'Daily from 8:00 AM to 12:30 AM',
  mapsUrl: 'https://www.google.com/maps/search/?api=1&query=Al+Hashimiya+Babylon+Iraq',
  heroImage: '/src/assets/images/hero_halabi_feast_1797440553899.jpg',
};

const ORIENTAL_SWEETS_VARIETIES = [
  { id: 'znoud', labelAr: 'زنود الست', labelEn: 'Znoud El Sit' },
  { id: 'baklava', labelAr: 'بقلاوة', labelEn: 'Baklava' },
  { id: 'burma', labelAr: 'برمة', labelEn: 'Burma' },
  { id: 'kashkoul', labelAr: 'كالشكول', labelEn: 'Kashkoul' },
  { id: 'bousaliya', labelAr: 'بوصلية', labelEn: 'Bousaliya' },
  { id: 'baqcha', labelAr: 'بقچة', labelEn: 'Baqcha' },
  { id: 'siwar', labelAr: 'سوار', labelEn: 'Siwar' },
  { id: 'mixed', labelAr: 'مشكل', labelEn: 'Assorted' },
];

export const PRODUCTS: Product[] = [
  // 1. بي تي فور (Petit Four)
  {
    id: 'petit-four',
    category: 'petit-four',
    featured: true,
    nameAr: 'بي تي فور (10 أنواع فاخرة)',
    nameEn: 'Artisanal Petit Four (10 Varieties)',
    subtitleAr: 'ماكنتوش، جوز الهند مغطس، كرات لوتس وأوريو وفراولة، ليالينا، وبوب كيك',
    subtitleEn: 'Mackintosh, dipped coconut, Lotus, Oreo, strawberry balls, Layalina, and cake pops',
    descriptionAr:
      'تشكيلة بي تي فور فاخرة محضّرة يومياً بعشر نكهات مميزة: ماكنتوش، جوز الهند مغطس، كرات لوتس، كرات أوريو، كرات فراولة، ليالينا كاكاو، ليالينا أخضر، ليالينا مبروش، بوب كيك، أو مشكل.',
    descriptionEn:
      'Handcrafted daily across 10 signature varieties: Mackintosh, Dipped Coconut, Lotus Balls, Oreo Balls, Strawberry Balls, Layalina Cocoa, Layalina Green, Layalina Shredded, Cake Pops, or Assorted.',
    ingredientsAr: 'زبدة فاخرة · شوكولاتة · لوتس · أوريو · جوز الهند · فستق',
    ingredientsEn: 'Fine butter · Chocolate · Lotus Biscoff · Oreo · Coconut · Pistachio',
    image: '/src/assets/images/product_petit_four_sables_1797446797858.jpg',
    availabilityTagAr: '10 أنواع',
    availabilityTagEn: '10 Varieties',
    flavors: [
      { id: 'mixed', labelAr: 'مشكل', labelEn: 'Assorted' },
      { id: 'mackintosh', labelAr: 'ماكنتوش', labelEn: 'Mackintosh' },
      { id: 'coconut-dipped', labelAr: 'جوز الهند مغطس', labelEn: 'Dipped Coconut' },
      { id: 'lotus-balls', labelAr: 'كرات لوتس', labelEn: 'Lotus Balls' },
      { id: 'oreo-balls', labelAr: 'كرات أوريو', labelEn: 'Oreo Balls' },
      { id: 'strawberry-balls', labelAr: 'كرات فراولة', labelEn: 'Strawberry Balls' },
      { id: 'layalina-cocoa', labelAr: 'ليالينا كاكاو', labelEn: 'Layalina Cocoa' },
      { id: 'layalina-green', labelAr: 'ليالينا أخضر', labelEn: 'Layalina Green' },
      { id: 'layalina-shredded', labelAr: 'ليالينا مبروش', labelEn: 'Layalina Shredded' },
      { id: 'pop-cake', labelAr: 'بوب كيك', labelEn: 'Cake Pops' },
    ],
    variants: [
      { id: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 },
      { id: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 },
      { id: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 },
      { id: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 },
    ],
  },

  // 2. سابليات (Sablés)
  {
    id: 'sables',
    category: 'sables',
    featured: true,
    nameAr: 'سابليات (رافيلو كاكاو وأبيض)',
    nameEn: 'Sablés (Raffaello Cocoa & White)',
    subtitleAr: 'بسكويت سابليه هش متوفر بنوعَي رافيلو كاكاو ورافيلو أبيض',
    subtitleEn: 'Delicate melt-in-the-mouth sablés available in Raffaello Cocoa and Raffaello White',
    descriptionAr:
      'سابليه ناعم وغني يذوب في الفم، مغلّف بطبقة الرافيلو الفاخرة بنكهتي الكاكاو أو الشوكولاتة البيضاء وجوز الهند.',
    descriptionEn:
      'Tender butter sablé cookies coated in signature Raffaello cocoa or white chocolate coconut.',
    ingredientsAr: 'سابليه هش · شوكولاتة بيضاء وكاكاو · جوز الهند · كريمة',
    ingredientsEn: 'Shortbread sablé · White & dark cocoa · Coconut · Cream',
    image: '/src/assets/images/product_petit_four_sables_1797446797858.jpg',
    availabilityTagAr: 'نوعان',
    availabilityTagEn: '2 Flavors',
    flavors: [
      { id: 'raffaello-cocoa', labelAr: 'رافيلو كاكاو', labelEn: 'Raffaello Cocoa' },
      { id: 'raffaello-white', labelAr: 'رافيلو أبيض', labelEn: 'Raffaello White' },
    ],
    variants: [
      { id: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 12000 },
      { id: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 6000 },
      { id: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3000 },
      { id: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 24000 },
    ],
  },

  // 3A. حلويات بالدهن الحر
  {
    id: 'sweets-ghee',
    category: 'sweets',
    featured: true,
    nameAr: 'حلويات بالدهن الحر',
    nameEn: 'Pure Ghee Oriental Sweets',
    subtitleAr: 'زنود الست، بقلاوة، برمة، كالشكول، بوصلية، بقچة، وسوار بالدهن الحر الأصيل',
    subtitleEn: 'Znoud El Sit, Baklava, Burma, Kashkoul, Bousaliya, Baqcha, and Siwar in pure ghee',
    descriptionAr:
      'المجموعة الفاخرة من الحلويات الشرقية المحضّرة بالدهن الحر الطبيعي: زنود الست، بقلاوة، برمة، كالشكول، بوصلية، بقچة، وسوار.',
    descriptionEn:
      'Traditional oriental sweets crafted with pure clarified butter (ghee): Znoud El Sit, Baklava, Burma, Kashkoul, Bousaliya, Baqcha, and Siwar.',
    ingredientsAr: 'رقائق بقلاوة · دهن حر طبيعي · مكسرات مختارة · قطر معتدل',
    ingredientsEn: 'Crisp filo pastry · Pure ghee · Select nuts · Balanced syrup',
    image: '/src/assets/images/product_pistachio_baklava_1797440551009.jpg',
    availabilityTagAr: 'دهن حر أصيل',
    availabilityTagEn: 'Pure Ghee',
    flavors: ORIENTAL_SWEETS_VARIETIES,
    variants: [
      { id: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 12000 },
      { id: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 6000 },
      { id: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3000 },
      { id: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 24000 },
    ],
  },

  // 3B. حلويات بالزيت النباتي
  {
    id: 'sweets-veg-oil',
    category: 'sweets',
    featured: true,
    nameAr: 'حلويات بالزيت النباتي',
    nameEn: 'Vegetable Oil Oriental Sweets',
    subtitleAr: 'زنود الست، بقلاوة، برمة، كالشكول، بوصلية، بقچة، وسوار خفيفة ومقرمشة',
    subtitleEn: 'Light & crispy Znoud El Sit, Baklava, Burma, Kashkoul, Bousaliya, Baqcha, and Siwar',
    descriptionAr:
      'حلويات شرقية خفيفة ومقرمشة محضّرة بالزيت النباتي الصافي، متوفرة بجميع الأصناف السبعة أو مشكلة حسب الطلب.',
    descriptionEn:
      'Light and crisp oriental sweets prepared with refined vegetable oil across all 7 classic varieties.',
    ingredientsAr: 'رقائق مقرمشة · زيت نباتي نقي · حشوات شرقية · قطر',
    ingredientsEn: 'Crisp filo layers · Pure vegetable oil · Traditional fillings · Syrup',
    image: '/src/assets/images/product_hospitality_box_1797440553744.jpg',
    availabilityTagAr: 'خفيفة يومية',
    availabilityTagEn: 'Light Daily Bake',
    flavors: ORIENTAL_SWEETS_VARIETIES,
    variants: [
      { id: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 8000 },
      { id: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 4000 },
      { id: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 2000 },
      { id: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 16000 },
    ],
  },

  // 4. قوالب كيك
  {
    id: 'celebration-cakes',
    category: 'cakes',
    featured: true,
    nameAr: 'قوالب كيك للمناسبات',
    nameEn: 'Celebration Whole Cakes',
    subtitleAr: 'قوالب كيك طازجة محشوة ومزينة حسب الطلب للمناسبات وأعياد الميلاد',
    subtitleEn: 'Freshly baked layered cakes decorated for birthdays, family gatherings, and events',
    descriptionAr:
      'قوالب كيك إسفنجية هشة بحشوات الكريمة والشوكولاتة والمكسرات، متوفرة بحجمين (وسط وكبير) مع إمكانية كتابة الإهداء.',
    descriptionEn:
      'Moist sponge celebration cakes layered with fresh cream, chocolate ganache, and nuts, available in Medium and Large sizes.',
    ingredientsAr: 'كيك إسفنجي طازج · كريمة خفق · غاناش شوكولاتة · مكسرات',
    ingredientsEn: 'Fresh sponge · Whipped cream · Chocolate ganache · Nuts',
    image: '/src/assets/images/product_celebration_cake_1797446796624.jpg',
    availabilityTagAr: 'طازج للمناسبات',
    availabilityTagEn: 'Celebration Ready',
    variants: [
      { id: 'medium', labelAr: 'قالب وسط', labelEn: 'Medium Cake', priceIqd: 15000 },
      { id: 'large', labelAr: 'قالب كبير', labelEn: 'Large Cake', priceIqd: 18000 },
    ],
  },

  // 5. القطع (Individual Pieces - all 9 items with distinct dedicated images)
  {
    id: 'piece-trilece',
    category: 'pieces',
    featured: true,
    nameAr: 'ترليجة',
    nameEn: 'Trilece Milk Cake',
    subtitleAr: 'قطعة كيك مسقية بالحليب مع طبقة كراميل ذهبية ناعمة',
    subtitleEn: 'Three-milk sponge slice topped with rich golden caramel glaze',
    descriptionAr:
      'كيكة الترليجة الطرية المشبعة بمزيج الحليب والكريمة مع طبقة كراميل معتدلة الحلاوة.',
    descriptionEn:
      'Light sponge cake soaked in three-milk blend and finished with smooth caramel sauce.',
    ingredientsAr: 'كيك إسفنجي · ثلاثي الحليب · كريمة · صوص كراميل',
    ingredientsEn: 'Sponge cake · Three-milk blend · Cream · Caramel glaze',
    image: '/src/assets/images/piece_trilece_caramel_1797526108422.jpg',
    variants: [{ id: 'piece', labelAr: 'قطعة', labelEn: '1 Piece', priceIqd: 2000 }],
  },
  {
    id: 'piece-glass-cake',
    category: 'pieces',
    nameAr: 'كلاص كيك',
    nameEn: 'Glass Cake',
    subtitleAr: 'كأس كيك بطبقات الكريمة والشوكولاتة جاهز للتقديم الفردي',
    subtitleEn: 'Individual layered sponge and cream dessert served in a cup',
    descriptionAr:
      'طبقات متناغمة من الكيك والكريمة والصوص داخل كأس أنيق، خيار سريع ومناسب للشباب والمكاتب.',
    descriptionEn:
      'Layered cake, velvety cream, and dessert sauces in a convenient single-serve cup.',
    ingredientsAr: 'كيك مفتت · كريمة · صوص شوكولاتة أو فواكه',
    ingredientsEn: 'Sponge layers · Cream · Chocolate or berry sauce',
    image: '/src/assets/images/piece_glass_cake_1797526109143.jpg',
    variants: [{ id: 'cup', labelAr: 'كلاص', labelEn: '1 Cup', priceIqd: 1500 }],
  },
  {
    id: 'piece-volcano',
    category: 'pieces',
    nameAr: 'بركانية',
    nameEn: 'Volcano Cake',
    subtitleAr: 'كيكة غنية مغمورة بصوص الشوكولاتة السائلة الدافئة',
    subtitleEn: 'Rich molten chocolate cake overflowing with velvety sauce',
    descriptionAr:
      'كيكة بركانية ساخنة وطرية محشوة ومغطاة بصوص الشوكولاتة الكلاسيكي الغني.',
    descriptionEn:
      'Warm soft cake overflowing with classic molten chocolate sauce.',
    ingredientsAr: 'كيك شوكولاتة · صوص شوكولاتة بركاني سائل',
    ingredientsEn: 'Chocolate sponge · Molten chocolate lava sauce',
    image: '/src/assets/images/piece_volcano_chocolate_1797526112190.jpg',
    variants: [{ id: 'piece', labelAr: 'قطعة', labelEn: '1 Piece', priceIqd: 5000 }],
  },
  {
    id: 'piece-volcano-colorful',
    category: 'pieces',
    nameAr: 'بركانية ملون',
    nameEn: 'Colorful Volcano Cake',
    subtitleAr: 'كيكة بركانية مغطاة بصوص الفستق والفراولة والشوكولاتة البيضاء',
    subtitleEn: 'Molten volcano cake finished with pistachio, berry, and white chocolate glazes',
    descriptionAr:
      'نسخة البركانية الملونة بصوصات الفستق والفراولة والشوكولاتة البيضاء والمكسرات المحمصة.',
    descriptionEn:
      'Signature colorful volcano cake topped with vibrant pistachio, strawberry, and white chocolate sauces.',
    ingredientsAr: 'كيك إسفنجي · صوص ملون غني · مكسرات محمصة',
    ingredientsEn: 'Sponge cake · Vibrant creamy glazes · Roasted nuts',
    image: '/src/assets/images/piece_volcano_colorful_1797526111260.jpg',
    variants: [{ id: 'piece', labelAr: 'قطعة', labelEn: '1 Piece', priceIqd: 5000 }],
  },
  {
    id: 'piece-pancake',
    category: 'pieces',
    nameAr: 'بان كيك',
    nameEn: 'Pancakes',
    subtitleAr: 'بان كيك طري محضّر طازجاً مع صوص الشوكولاتة والفستق',
    subtitleEn: 'Fluffy freshly griddled pancakes drizzled with chocolate sauce and pistachios',
    descriptionAr:
      'طبق بان كيك دافئ وطري يُحضّر عند الطلب مع صوص الشوكولاتة والفستق الحلبي.',
    descriptionEn:
      'Freshly made warm fluffy pancakes served with rich chocolate drizzle and crushed pistachios.',
    ingredientsAr: 'خليط بان كيك طازج · صوص شوكولاتة · فستق حلبي',
    ingredientsEn: 'Fresh pancake batter · Chocolate drizzle · Pistachios',
    image: '/src/assets/images/piece_pancake_stack_1797526110313.jpg',
    variants: [{ id: 'portion', labelAr: 'طبق', labelEn: '1 Serving', priceIqd: 5000 }],
  },
  {
    id: 'piece-mini-cake',
    category: 'pieces',
    nameAr: 'ميني كيك',
    nameEn: 'Mini Cake',
    subtitleAr: 'كيكة ميني مزينة بحجم شخصي مثالية للهدايا والمفاجآت السريعة',
    subtitleEn: 'Personal-sized frosted mini cake ideal for small celebrations and gifting',
    descriptionAr:
      'ميني كيك أنيق بطبقات كريمة متوازنة وتزيين يدوي بالشوكولاتة والفستق.',
    descriptionEn:
      'Charming individual mini cake frosted and decorated with chocolate drip and pistachios.',
    ingredientsAr: 'كيك إسفنجي · كريمة ناعمة · غاناش شوكولاتة · فستق',
    ingredientsEn: 'Sponge cake · Smooth frosting · Chocolate drip · Pistachios',
    image: '/src/assets/images/piece_mini_cake_1797526109280.jpg',
    variants: [{ id: 'piece', labelAr: 'ميني كيك', labelEn: '1 Mini Cake', priceIqd: 5000 }],
  },
  {
    id: 'piece-small',
    category: 'pieces',
    nameAr: 'قطع صغيرة',
    nameEn: 'Small Cake Slice',
    subtitleAr: 'قطعة كيك مقصوصة واحدة بحجم صغير خفيف',
    subtitleEn: 'One single cut slice of fresh layered cake in a small portion',
    descriptionAr:
      'قطعة كيك مقصوصة واحدة طرية ومحشوة بالكريمة بحجم صغير يناسب الضيافة السريعة.',
    descriptionEn:
      'One single cut slice of fresh layered sponge cake in a convenient small portion.',
    ingredientsAr: 'كيك يومي طازج · كريمة · قطعة مقصوصة واحدة',
    ingredientsEn: 'Daily baked sponge · Cream · Single cut slice',
    image: '/src/assets/images/piece_cake_slice_small_1797526690140.jpg',
    variants: [{ id: 'small', labelAr: 'قطعة صغيرة', labelEn: 'Small Slice', priceIqd: 1000 }],
  },
  {
    id: 'piece-medium',
    category: 'pieces',
    nameAr: 'قطع وسط',
    nameEn: 'Medium Cake Slice',
    subtitleAr: 'قطعة كيك مقصوصة واحدة بحجم وسط متوازن',
    subtitleEn: 'One single cut slice of chocolate & cream cake in a medium portion',
    descriptionAr:
      'قطعة كيك مقصوصة واحدة طرية بطبقات الشوكولاتة والكريمة بحجم وسط مثالي مع القهوة أو الشاي.',
    descriptionEn:
      'One single cut slice of rich chocolate and cream layer cake in a balanced medium portion.',
    ingredientsAr: 'كيك شوكولاتة طازج · كريمة · غاناش · قطعة مقصوصة واحدة',
    ingredientsEn: 'Chocolate sponge · Cream · Ganache · Single cut slice',
    image: '/src/assets/images/piece_cake_slice_medium_1797526689607.jpg',
    variants: [{ id: 'medium', labelAr: 'قطعة وسط', labelEn: 'Medium Slice', priceIqd: 2000 }],
  },
  {
    id: 'piece-large',
    category: 'pieces',
    nameAr: 'قطع كبيرة',
    nameEn: 'Large Cake Slice',
    subtitleAr: 'قطعة كيك مقصوصة واحدة بحجم كبير غني بالطبقات والمكسرات',
    subtitleEn: 'One generous large cut slice of multi-layered celebration cake',
    descriptionAr:
      'قطعة كيك مقصوصة واحدة بحجم كبير غني بطبقات الكيك والكريمة والمكسرات المحمصة.',
    descriptionEn:
      'One generous large cut slice layered with chocolate cream, roasted nuts, and curls.',
    ingredientsAr: 'كيك طبقات فاخر · كريمة · مكسرات · قطعة مقصوصة واحدة',
    ingredientsEn: 'Multi-layer sponge · Cream · Roasted nuts · Single cut slice',
    image: '/src/assets/images/piece_cake_slice_large_1797526690017.jpg',
    variants: [{ id: 'large', labelAr: 'قطعة كبيرة', labelEn: 'Large Slice', priceIqd: 3000 }],
  },
];

// Structured Official Price Sheet Sections for tabular view
export interface PriceSheetGroup {
  id: string;
  productId: string;
  titleAr: string;
  titleEn: string;
  subtitleAr: string;
  subtitleEn: string;
  mode: 'matrix' | 'list';
  headersAr?: string[];
  headersEn?: string[];
  rows: {
    id: string;
    nameAr: string;
    nameEn: string;
    flavorId?: string;
    prices: { variantId: string; labelAr: string; labelEn: string; priceIqd: number }[];
  }[];
}

export const OFFICIAL_PRICE_SHEET: PriceSheetGroup[] = [
  {
    id: 'sheet-petit-four',
    productId: 'petit-four',
    titleAr: 'بي تي فور',
    titleEn: 'Petit Four',
    subtitleAr: 'متوفر بـ 10 أنواع فاخرة بالأوزان التالية',
    subtitleEn: 'Available in 10 varieties across 4 weights',
    mode: 'matrix',
    headersAr: ['النوع', 'كيلو', 'نصف كيلو', 'ربع كيلو', 'اثنان كيلو'],
    headersEn: ['Variety', '1kg', '500g', '250g', '2kg'],
    rows: [
      { id: 'mackintosh', flavorId: 'mackintosh', nameAr: '1. ماكنتوش', nameEn: '1. Mackintosh', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'coconut-dipped', flavorId: 'coconut-dipped', nameAr: '2. جوز الهند مغطس', nameEn: '2. Dipped Coconut', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'lotus-balls', flavorId: 'lotus-balls', nameAr: '3. كرات لوتس', nameEn: '3. Lotus Balls', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'oreo-balls', flavorId: 'oreo-balls', nameAr: '4. كرات أوريو', nameEn: '4. Oreo Balls', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'strawberry-balls', flavorId: 'strawberry-balls', nameAr: '5. كرات فراولة', nameEn: '5. Strawberry Balls', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'layalina-cocoa', flavorId: 'layalina-cocoa', nameAr: '6. ليالينا كاكاو', nameEn: '6. Layalina Cocoa', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'layalina-green', flavorId: 'layalina-green', nameAr: '7. ليالينا أخضر', nameEn: '7. Layalina Green', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'layalina-shredded', flavorId: 'layalina-shredded', nameAr: '8. ليالينا مبروش', nameEn: '8. Layalina Shredded', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'pop-cake', flavorId: 'pop-cake', nameAr: '9. بوب كيك', nameEn: '9. Cake Pops', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
      { id: 'mixed', flavorId: 'mixed', nameAr: '10. مشكل', nameEn: '10. Assorted', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 14000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 7000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3500 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 28000 }] },
    ],
  },
  {
    id: 'sheet-sables',
    productId: 'sables',
    titleAr: 'سابليات',
    titleEn: 'Sablés',
    subtitleAr: 'متوفر بنوعي رافيلو كاكاو ورافيلو أبيض',
    subtitleEn: 'Available in Raffaello Cocoa and Raffaello White',
    mode: 'matrix',
    headersAr: ['النوع', 'كيلو', 'نصف كيلو', 'ربع كيلو', 'اثنان كيلو'],
    headersEn: ['Variety', '1kg', '500g', '250g', '2kg'],
    rows: [
      { id: 'raffaello-cocoa', flavorId: 'raffaello-cocoa', nameAr: '1. رافيلو كاكاو', nameEn: '1. Raffaello Cocoa', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 12000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 6000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3000 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 24000 }] },
      { id: 'raffaello-white', flavorId: 'raffaello-white', nameAr: '2. رافيلو أبيض', nameEn: '2. Raffaello White', prices: [{ variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 12000 }, { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 6000 }, { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3000 }, { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 24000 }] },
    ],
  },
  {
    id: 'sheet-sweets-veg',
    productId: 'sweets-veg-oil',
    titleAr: 'حلويات بالزيت النباتي',
    titleEn: 'Vegetable Oil Sweets',
    subtitleAr: 'الكيلو 8,000 · نصف كيلو 4,000 · ربع كيلو 2,000 · اثنان كيلو 16,000 دينار',
    subtitleEn: '1kg: 8,000 · 500g: 4,000 · 250g: 2,000 · 2kg: 16,000 IQD',
    mode: 'matrix',
    headersAr: ['النوع', 'كيلو', 'نصف كيلو', 'ربع كيلو', 'اثنان كيلو'],
    headersEn: ['Variety', '1kg', '500g', '250g', '2kg'],
    rows: ORIENTAL_SWEETS_VARIETIES.slice(0, 7).map((v, idx) => ({
      id: `veg-${v.id}`,
      flavorId: v.id,
      nameAr: `${idx + 1}. ${v.labelAr}`,
      nameEn: `${idx + 1}. ${v.labelEn}`,
      prices: [
        { variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 8000 },
        { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 4000 },
        { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 2000 },
        { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 16000 },
      ],
    })),
  },
  {
    id: 'sheet-sweets-ghee',
    productId: 'sweets-ghee',
    titleAr: 'حلويات بالدهن الحر',
    titleEn: 'Pure Ghee Sweets',
    subtitleAr: 'الكيلو 12,000 · نصف كيلو 6,000 · ربع كيلو 3,000 · اثنان كيلو 24,000 دينار',
    subtitleEn: '1kg: 12,000 · 500g: 6,000 · 250g: 3,000 · 2kg: 24,000 IQD',
    mode: 'matrix',
    headersAr: ['النوع', 'كيلو', 'نصف كيلو', 'ربع كيلو', 'اثنان كيلو'],
    headersEn: ['Variety', '1kg', '500g', '250g', '2kg'],
    rows: ORIENTAL_SWEETS_VARIETIES.slice(0, 7).map((v, idx) => ({
      id: `ghee-${v.id}`,
      flavorId: v.id,
      nameAr: `${idx + 1}. ${v.labelAr}`,
      nameEn: `${idx + 1}. ${v.labelEn}`,
      prices: [
        { variantId: '1kg', labelAr: 'كيلو', labelEn: '1kg', priceIqd: 12000 },
        { variantId: '500g', labelAr: 'نصف كيلو', labelEn: '500g', priceIqd: 6000 },
        { variantId: '250g', labelAr: 'ربع كيلو', labelEn: '250g', priceIqd: 3000 },
        { variantId: '2kg', labelAr: 'اثنان كيلو', labelEn: '2kg', priceIqd: 24000 },
      ],
    })),
  },
  {
    id: 'sheet-cakes',
    productId: 'celebration-cakes',
    titleAr: 'قوالب كيك',
    titleEn: 'Celebration Cakes',
    subtitleAr: 'قوالب كيك للمناسبات بحجمين',
    subtitleEn: 'Available in Medium and Large',
    mode: 'list',
    rows: [
      { id: 'cake-medium', nameAr: 'قالب وسط', nameEn: 'Medium Cake', prices: [{ variantId: 'medium', labelAr: 'قالب وسط', labelEn: 'Medium', priceIqd: 15000 }] },
      { id: 'cake-large', nameAr: 'قالب كبير', nameEn: 'Large Cake', prices: [{ variantId: 'large', labelAr: 'قالب كبير', labelEn: 'Large', priceIqd: 18000 }] },
    ],
  },
  {
    id: 'sheet-pieces',
    productId: 'piece-trilece',
    titleAr: 'القطع',
    titleEn: 'Individual Pieces',
    subtitleAr: 'حلويات فردية وكيك بالقطعة جاهز للتقديم',
    subtitleEn: 'Single-serve cakes and individual dessert pieces',
    mode: 'list',
    rows: [
      { id: 'piece-trilece', nameAr: '1. ترليجة', nameEn: '1. Trilece', prices: [{ variantId: 'piece', labelAr: 'قطعة', labelEn: 'Piece', priceIqd: 2000 }] },
      { id: 'piece-glass-cake', nameAr: '2. كلاص كيك', nameEn: '2. Glass Cake', prices: [{ variantId: 'cup', labelAr: 'كلاص', labelEn: 'Cup', priceIqd: 1500 }] },
      { id: 'piece-volcano', nameAr: '3. بركانية', nameEn: '3. Volcano Cake', prices: [{ variantId: 'piece', labelAr: 'قطعة', labelEn: 'Piece', priceIqd: 5000 }] },
      { id: 'piece-volcano-colorful', nameAr: '4. بركانية ملون', nameEn: '4. Colorful Volcano Cake', prices: [{ variantId: 'piece', labelAr: 'قطعة', labelEn: 'Piece', priceIqd: 5000 }] },
      { id: 'piece-pancake', nameAr: '5. بان كيك', nameEn: '5. Pancakes', prices: [{ variantId: 'portion', labelAr: 'طبق', labelEn: 'Serving', priceIqd: 5000 }] },
      { id: 'piece-mini-cake', nameAr: '6. ميني كيك', nameEn: '6. Mini Cake', prices: [{ variantId: 'piece', labelAr: 'ميني كيك', labelEn: 'Mini Cake', priceIqd: 5000 }] },
      { id: 'piece-small', nameAr: '7. قطع صغيرة', nameEn: '7. Small Cake Piece', prices: [{ variantId: 'small', labelAr: 'قطعة صغيرة', labelEn: 'Small', priceIqd: 1000 }] },
      { id: 'piece-medium', nameAr: '8. قطع وسط', nameEn: '8. Medium Cake Piece', prices: [{ variantId: 'medium', labelAr: 'قطعة وسط', labelEn: 'Medium', priceIqd: 2000 }] },
      { id: 'piece-large', nameAr: '9. قطع كبيرة', nameEn: '9. Large Cake Piece', prices: [{ variantId: 'large', labelAr: 'قطعة كبيرة', labelEn: 'Large', priceIqd: 3000 }] },
    ],
  },
];

export const OFFERS: OfferItem[] = [
  {
    id: 'offer-family-gathering',
    titleAr: 'باقة لمة العائلة',
    titleEn: 'Family Gathering Bundle',
    subtitleAr: 'تجمع بين الحلويات بالدهن الحر، البي تي فور، وقالب الكيك الوسط لعطلة نهاية الأسبوع',
    subtitleEn: 'Combines pure ghee oriental sweets, artisanal petit four, and a medium cake',
    includesAr: [
      '1 كغم حلويات بالدهن الحر (مشكل أو حسب الاختيار)',
      '1 كغم بي تي فور مشكل',
      '1 قالب كيك وسط للمناسبات',
    ],
    includesEn: [
      '1kg Pure Ghee Oriental Sweets',
      '1kg Assorted Petit Four',
      '1 Medium Celebration Cake',
    ],
    originalPriceIqd: 41000,
    offerPriceIqd: 37000,
    image: '/src/assets/images/hero_halabi_feast_1797440553899.jpg',
    audienceAr: 'للعائلات والضيافة المنزلية',
    audienceEn: 'Ideal for Families & Weekend Visits',
  },
  {
    id: 'offer-office-morning',
    titleAr: 'عرض ضيافة المكاتب والشركات',
    titleEn: 'Office & Corporate Hospitality Pack',
    subtitleAr: 'تجهيز متكامل للاجتماعات والمؤسسات يجمع بين البي تي فور والسابليات والحلويات الشرقية',
    subtitleEn: 'Complete meeting hospitality pack with petit four, sablés, and pure ghee sweets',
    includesAr: [
      '1 كغم حلويات بالدهن الحر (مشكل)',
      '1 كغم بي تي فور فاخر',
      '1 كغم سابليات (رافيلو كاكاو وأبيض)',
    ],
    includesEn: [
      '1kg Assorted Pure Ghee Sweets',
      '1kg Luxury Petit Four',
      '1kg Sablés (Cocoa & White)',
    ],
    originalPriceIqd: 38000,
    offerPriceIqd: 34000,
    image: '/src/assets/images/product_petit_four_sables_1797446797858.jpg',
    audienceAr: 'للشركات والمكاتب والدوائر',
    audienceEn: 'For Offices & Corporate Meetings',
  },
  {
    id: 'offer-royal-events',
    titleAr: 'باقة المناسبات والأفراح',
    titleEn: 'Celebration & Event Package',
    subtitleAr: 'قالب كيك كبير مع كيلوين حلويات بالدهن الحر وكيلو بي تي فور لإكرام ضيوفكم',
    subtitleEn: 'Large celebration cake with 2kg pure ghee sweets and 1kg petit four for guests',
    includesAr: [
      'قالب كيك كبير فاخر (18,000 د.ع)',
      '2 كغم حلويات بالدهن الحر (زنود الست وبقلاوة وبرمة)',
      '1 كغم بي تي فور مشكل + توصيل مجاني في الهاشمية',
    ],
    includesEn: [
      '1 Large Celebration Cake',
      '2kg Pure Ghee Oriental Sweets',
      '1kg Assorted Petit Four + Free Hashimiya delivery',
    ],
    originalPriceIqd: 56000,
    offerPriceIqd: 50000,
    image: '/src/assets/images/product_celebration_cake_1797446796624.jpg',
    audienceAr: 'للمناسبات والخطوبة والأعياد',
    audienceEn: 'For Weddings & Formal Occasions',
  },
];

export const REVIEWS: CustomerReview[] = [
  {
    id: 'rev-1',
    nameAr: 'حسين عبد الأمير الجبوري',
    nameEn: 'Hussein Al-Jubouri',
    roleAr: 'مدير مكتب هندسي · بابل',
    roleEn: 'Engineering Office Director · Babylon',
    quoteAr:
      'نعتمد على حلويات ومعجنات الحلبي في اجتماعات المكتب. البي تي فور والحلويات بالدهن الحر تصل مرتبة وطازجة، وسهولة الطلب عبر واتساب والدفع بكي كارد وفّرت علينا وقتاً كبيراً.',
    quoteEn:
      'We rely on Al-Halabi for our weekly office meetings. Petit four and pure ghee sweets arrive neat and fresh, and WhatsApp ordering with Qi Card saves us real time.',
    rating: 5,
    orderContextAr: 'بي تي فور وحلويات بالدهن الحر',
    orderContextEn: 'Petit Four & Pure Ghee Sweets',
  },
  {
    id: 'rev-2',
    nameAr: 'أم مصطفى الخفاجي',
    nameEn: 'Umm Mustafa Al-Khafaji',
    roleAr: 'ربة منزل · قضاء الهاشمية',
    roleEn: 'Homeowner · Al-Hashimiya',
    quoteAr:
      'زنود الست والبقلاوة بالدهن الحر وقوالب الكيك عندهم ممتازة وأسعارهم واضحة ومناسبة جداً مقارنة بالجودة. طلبنا قالب كبير لخطوبة ابنتنا وكان التزيين والطعم رائعين.',
    quoteEn:
      'Their pure ghee Znoud El Sit, baklava, and celebration cakes are remarkable with very fair, transparent pricing. We ordered a large cake for our family engagement and everyone loved it.',
    rating: 5,
    orderContextAr: 'قالب كيك كبير · حلويات دهن حر',
    orderContextEn: 'Large Cake & Ghee Sweets',
  },
  {
    id: 'rev-3',
    nameAr: 'علي كريم المعموري',
    nameEn: 'Ali Kareem Al-Mamouri',
    roleAr: 'موظف · شارع المستشفى، الهاشمية',
    roleEn: 'Resident · Hospital St, Al-Hashimiya',
    quoteAr:
      'أقرب محل موثوق في شارع المستشفى. الترليچة والبركانية وكرات اللوتس دائماً طازجة ولذيذة، والتوصيل يصل في أقل من نصف ساعة.',
    quoteEn:
      'Our trusted neighborhood shop on Hospital Street. The Trilece, Volcano cake, and Lotus petit four are always fresh, and delivery arrives within half an hour.',
    rating: 5,
    orderContextAr: 'ترليچة · بركانية · بي تي فور لوتس',
    orderContextEn: 'Trilece, Volcano & Lotus Petit Four',
  },
];

export const GALLERY_PHOTOS: GalleryPhoto[] = [
  {
    id: 'gal-1',
    image: '/src/assets/images/hero_halabi_feast_1797440553899.jpg',
    titleAr: 'مائدة الحلبي الشرقية',
    titleEn: 'The Al-Halabi Morning Spread',
    captionAr: 'تجهيز الصباح بين الحلويات الشرقية والفطائر الطازجة.',
    captionEn: 'Morning preparation pairing oriental sweets and fresh baked pastries.',
    categoryAr: 'مطبخ الحلبي',
    categoryEn: 'Bakery Craft',
  },
  {
    id: 'gal-2',
    image: '/src/assets/images/product_petit_four_sables_1797446797858.jpg',
    titleAr: 'بي تي فور وسابليات الحلبي',
    titleEn: 'Petit Four & Sablés Selection',
    captionAr: 'تشكيلة الرافيلو وكرات اللوتس والأوريو وجوز الهند المغطس.',
    captionEn: 'Raffaello cocoa and white sablés alongside Lotus, Oreo, and coconut petit four.',
    categoryAr: 'بي تي فور وسابليات',
    categoryEn: 'Petit Four & Sablés',
  },
  {
    id: 'gal-3',
    image: '/src/assets/images/product_pistachio_baklava_1797440551009.jpg',
    titleAr: 'بقلاوة وبرمة وزنود الست',
    titleEn: 'Baklava, Burma & Oriental Sweets',
    captionAr: 'متوفرة بالدهن الحر الأصيل أو الزيت النباتي الخفيف.',
    captionEn: 'Available crafted in pure clarified butter (ghee) or light vegetable oil.',
    categoryAr: 'حلويات شرقية',
    categoryEn: 'Oriental Sweets',
  },
  {
    id: 'gal-4',
    image: '/src/assets/images/product_celebration_cake_1797446796624.jpg',
    titleAr: 'قوالب الكيك والميني كيك',
    titleEn: 'Celebration & Mini Cakes',
    captionAr: 'قوالب وسط وكبيرة وميني كيك للمناسبات وأعياد الميلاد.',
    captionEn: 'Medium and large celebration cakes plus personal mini cakes.',
    categoryAr: 'قوالب كيك',
    categoryEn: 'Cakes',
  },
  {
    id: 'gal-5',
    image: '/src/assets/images/piece_trilece_caramel_1797526108422.jpg',
    titleAr: 'ترليجة وبركانية وكلاص كيك',
    titleEn: 'Trilece, Volcano & Glass Cake',
    captionAr: 'تشكيلة القطع الفردية والبان كيك المحضّرة يومياً.',
    captionEn: 'Single-serve Trilece slices, molten Volcano cakes, and glass dessert cups.',
    categoryAr: 'القطع',
    categoryEn: 'Individual Pieces',
  },
  {
    id: 'gal-6',
    image: '/src/assets/images/piece_cake_slice_large_1797526690017.jpg',
    titleAr: 'قطع الكيك الطازجة',
    titleEn: 'Fresh Cut Cake Slices',
    captionAr: 'قطع كيك مقصوصة يومياً بأحجام صغيرة ووسط وكبيرة.',
    captionEn: 'Freshly cut daily cake slices in small, medium, and large portions.',
    categoryAr: 'القطع',
    categoryEn: 'Individual Pieces',
  },
];

==================== src/data/translations.ts ====================
import { Lang } from '../types';

export const formatIqd = (amount: number, lang: Lang): string => {
  const formatted = new Intl.NumberFormat('en-US').format(amount);
  return lang === 'ar' ? `${formatted} د.ع` : `${formatted} IQD`;
};

export const UI_COPY = {
  ar: {
    brandShort: 'حلويات الحلبي',
    brandFull: 'حلويات ومعجنات الحلبي',
    topBarLocation: 'بابل، قضاء الهاشمية · توصيل لجميع المناطق',
    switchLang: 'English',
    nav: {
      home: 'الرئيسية',
      menu: 'المنتجات',
      offers: 'العروض',
      about: 'قصتنا والمعرض',
      contact: 'تواصل معنا',
    },
    cartBtn: 'السلة',
    hero: {
      eyebrow: 'بابل · قضاء الهاشمية · شارع المستشفى',
      title: 'أصالة الحلويات الشرقية وتشكيلة الحلبي الفاخرة في كل صباح',
      subtitle:
        'بي تي فور بـ 10 نكهات، سابليات الرافيلو، حلويات شرقية بالدهن الحر والزيت النباتي، قوالب كيك، والقطع الفردية — محضّرة طازجاً مع توصيل سريع لجميع المناطق.',
      ctaPrimary: 'تصفح القائمة والأسعار',
      ctaSecondary: 'اطلب عبر واتساب',
      trustStrip: [
        { label: 'تحضير طازج يومياً', detail: 'حلويات بالدهن الحر أو الزيت النباتي' },
        { label: 'توصيل لجميع المناطق', detail: 'الهاشمية ومركز بابل والمناطق المجاورة' },
        { label: 'طرق دفع مرنة', detail: 'نقداً عند الاستلام أو عبر كي كارد' },
        { label: 'طلبات المناسبات والمكاتب', detail: 'قوالب كيك، بي تي فور، وصوانٍ خاصة' },
      ],
    },
    homeSections: {
      featuredHeading: 'التشكيلة الرئيسية',
      featuredSub:
        'اختر النوع والأوزان التي تناسبك (ربع، نصف، كيلو، أو اثنان كيلو) وأضفها مباشرة إلى السلة.',
      viewAllMenu: 'جدول الأسعار الكامل',
      storyEyebrow: 'قصة الحلبي',
      storyHeading: 'حرفة شرقية متوارثة في قلب قضاء الهاشمية',
      storyBody:
        'في حلويات الحلبي، نجمع بين أصالة الحلويات الشرقية (زنود الست، البقلاوة، البرمة، الكالشكول، البوصلية، البقچة، والسوار) وبين البي تي فور والسابليات وقوالب الكيك والقطع الفردية لتلبية أذواق العائلات والشباب والمناسبات.',
      storyCta: 'اكتشف قصتنا والمعرض',
      reviewsHeading: 'ثقة زبائننا في بابل والهاشمية',
      reviewsSub: 'آراء حقيقية من عائلات وأصحاب مكاتب ومناسبات جربوا ضيافتنا.',
    },
    menu: {
      heading: 'قائمة أسعار الحلويات والمعجنات',
      subheading: 'اختر الصنف والنوع والوزن المناسب وأضفه إلى السلة لإتمام طلبك عبر واتساب خلال ثوانٍ.',
      searchPlaceholder: 'ابحث عن بي تي فور، سابليات، بقلاوة، ترليچة، كيك...',
      viewCards: 'عرض البطاقات',
      viewTable: 'جدول الأسعار الكامل',
      categories: {
        all: 'الكل',
        'petit-four': 'بي تي فور',
        sables: 'سابليات',
        sweets: 'الحلويات',
        cakes: 'قوالب كيك',
        pieces: 'القطع',
      },
      sortLabel: 'الترتيب:',
      sortDefault: 'حسب القائمة',
      sortLow: 'السعر: من الأقل',
      sortHigh: 'السعر: من الأعلى',
      addToCart: 'أضف للسلة',
      addedFeedback: 'تمت الإضافة',
      detailsBtn: 'التفاصيل',
      emptyTitle: 'لم نجد أصنافاً مطابقة لبحثك',
      emptyDesc: 'جرّب تغيير كلمة البحث أو اختيار قسم آخر من القائمة.',
      resetFilters: 'إعادة ضبط البحث',
      ingredientsLabel: 'المكونات والتفاصيل',
      selectFlavor: 'اختر النوع',
      selectWeight: 'اختر الوزن أو الحجم (يمكن اختيار أكثر من خيار)',
      selectWeightWarning: 'يرجى اختيار الوزن أو الحجم أولاً',
      startingFrom: 'يبدأ من',
      perKg: 'سعر الكيلو',
      catalogNote:
        'جميع الأسعار المعتمدة أعلاه بالدينار العراقي (د.ع) وتشمل خيارات الربع كيلو والنصف كيلو والكيلو والاثنين كيلو والقطع الفردية.',
    },
    offers: {
      heading: 'العروض والباقات الخاصة',
      subheading: 'باقات مدروسة للعائلات والاجتماعات والمناسبات الخاصة بأسعار مخفضة وتوصيل منظم.',
      includesLabel: 'محتويات الباقة',
      saveLabel: 'توفير',
      orderOffer: 'أضف الباقة للسلة',
      customTitle: 'هل تخطط لمناسبة كبيرة أو طلبية مؤسسية؟',
      customDesc:
        'نجهّز طلبيات الأعراس، المؤتمرات، والدوائر الرسمية بأسعار خاصة وتنسيق مخصص.',
      customCta: 'تواصل معنا لتنسيق طلب خاص',
    },
    about: {
      heading: 'من نحن · هوية الحلبي',
      subheading:
        'من قلب قضاء الهاشمية في محافظة بابل، نقدم حلويات شرقية ومعجنات وكيك مخبوزة يومياً بأعلى معايير النظافة والجودة.',
      pillars: [
        {
          title: 'مكونات منتقاة بعناية',
          desc: 'نحضّر الحلويات الشرقية بالدهن الحر الأصيل أو الزيت النباتي الخفيف حسب رغبة الزبون وبأجود الحشوات.',
        },
        {
          title: 'تنوع يرضي جميع الأذواق',
          desc: 'من البقلاوة وزنود الست والبي تي فور والسابليات، إلى قوالب الكيك والترليجة والبركانية والقطع الفردية.',
        },
        {
          title: 'طلب مريح وتوصيل شامل',
          desc: 'اطلب عبر الموقع أو واتساب مباشرة مع توصيل لجميع المناطق ودفع نقدي أو عبر كي كارد.',
        },
      ],
      brandSectionTitle: 'الشعار الرسمي المنسّق مع هوية الموقع',
      brandSectionDesc:
        'تم تنسيق شعار AL HALABI بألوان الموقع الدافئة (الكريمي العاجي، البني الداكن، والذهبي المعتّق) ليعكس شخصية المحل وهويته البصرية بتناغم تام.',
      downloadSvg: 'تحميل الشعار المنسّق',
      galleryTitle: 'معرض الصور من مطبخ الحلبي',
      gallerySub: 'لقطات لأشهى الأصناف وتفاصيل التقديم والضيافة.',
    },
    contact: {
      heading: 'تواصل معنا وموقعنا',
      subheading: 'يسعدنا استقبال طلباتكم واستفساراتكم يومياً عبر الهاتف أو الواتساب أو بزيارتنا في الفرع.',
      branchTitle: 'عنوان المحل (فرعنا الوحيد)',
      landmarkNote: 'شارع المستشفى · مجاور مدرسة رام الله · قضاء الهاشمية · محافظة بابل',
      hoursLabel: 'ساعات العمل',
      deliveryLabel: 'نطاق التوصيل',
      deliveryValue: 'توصيل متاح لجميع المناطق',
      paymentLabel: 'طرق الدفع المعتمدة',
      paymentValue: 'الدفع نقداً عند الاستلام · الدفع عبر كي كارد (Qi Card)',
      openMaps: 'فتح الموقع على خرائط جوجل',
      phonesTitle: 'أرقام التواصل المباشر والواتساب',
      callNow: 'اتصال',
      whatsappNow: 'واتساب',
      formTitle: 'أرسل استفساراً أو طلب مناسبة خاصة',
      formName: 'الاسم الكامل',
      formPhone: 'رقم الهاتف',
      formMessage: 'تفاصيل الطلب أو الاستفسار',
      formSubmit: 'إرسال عبر واتساب',
    },
    cart: {
      title: 'سلة الطلبات',
      emptyTitle: 'سلة الطلبات فارغة حالياً',
      emptyDesc: 'أضف ما تشتهيه من الحلويات أو البي تي فور أو الكيك لتجهيز طلبك.',
      browseMenu: 'تصفح المنتجات',
      subtotal: 'المجموع الكلي',
      deliveryNote: 'أجرة التوصيل تُحدّد حسب المنطقة عند تأكيد الطلب',
      customerInfoTitle: 'بيانات التوصيل والدفع',
      nameLabel: 'الاسم (اختياري)',
      namePlaceholder: 'مثال: أحمد محمد',
      phoneLabel: 'رقم الهاتف',
      phonePlaceholder: '078XXXXXXXX',
      areaLabel: 'العنوان',
      areaPlaceholder: 'بابل - الهاشمية - المنطقة وأقرب نقطة دالة',
      paymentMethodLabel: 'طريقة الدفع',
      cash: 'الدفع نقداً عند الاستلام',
      qicard: 'الدفع عبر كي كارد (Qi Card)',
      notesLabel: 'الملاحظة (اختياري)',
      notesPlaceholder: 'اكتب أي ملاحظة إضافية حول الطلب أو وقت التوصيل',
      whatsappNumberLabel: 'إرسال الطلب إلى رقم:',
      sendWhatsapp: 'إرسال الطلب',
      confirmLocal: 'تسجيل وإظهار إيصال الطلب',
      copyOrder: 'نسخ تفاصيل الطلب',
      copied: 'تم النسخ',
      clearCart: 'إفراغ السلة',
      validationWarning: 'يرجى كتابة رقم الهاتف والعنوان لإرسال الطلب.',
      receiptTitle: 'تم الطلب بنجاح',
      receiptSub: 'تم جمع تفاصيل طلبك بالكامل وتجهيز الإرسال عبر واتساب إلى الرقم 07801642228.',
      reopenWhatsapp: 'فتح واتساب لإرسال الطلب',
      orderRef: 'رقم الطلب',
      newOrder: 'بدء طلب جديد',
    },
    footer: {
      desc: 'حلويات شرقية أصيلة، بي تي فور، سابليات، قوالب كيك، وقطع يومية تُحضّر طازجاً في قضاء الهاشمية، بابل.',
      quickLinks: 'روابط سريعة',
      contactHeading: 'التواصل والموقع',
      paymentHeading: 'التوصيل والدفع',
      rights: '© 2026 حلويات ومعجنات الحلبي. جميع الحقوق محفوظة.',
    },
    phoneModal: {
      title: 'اختر طريقة التواصل',
      subtitle: 'اختر الاتصال الهاتفي المباشر أو فتح محادثة واتساب على هذا الرقم:',
      callOption: 'الاتصال بالرقم عبر الهاتف',
      whatsappOption: 'فتح واتساب هذا الرقم',
      close: 'إغلاق',
      tapHint: 'اضغط للاتصال أو واتساب',
    },
  },
  en: {
    brandShort: 'Al-Halabi Sweets',
    brandFull: 'Al-Halabi Sweets & Pastries',
    topBarLocation: 'Babylon, Al-Hashimiya · Delivery to all areas',
    switchLang: 'العربية',
    nav: {
      home: 'Home',
      menu: 'Menu',
      offers: 'Offers',
      about: 'Story & Gallery',
      contact: 'Contact',
    },
    cartBtn: 'Cart',
    hero: {
      eyebrow: 'Babylon · Al-Hashimiya · Hospital Street',
      title: 'Authentic Oriental Sweets, Petit Four & Fresh Cakes Every Morning',
      subtitle:
        '10 varieties of Petit Four, Raffaello Sablés, Pure Ghee & Vegetable Oil Oriental Sweets, Celebration Cakes, and Individual Pieces — delivered across all areas.',
      ctaPrimary: 'Explore Menu & Prices',
      ctaSecondary: 'Order via WhatsApp',
      trustStrip: [
        { label: 'Baked Fresh Daily', detail: 'Pure ghee or light vegetable oil options' },
        { label: 'All-Area Delivery', detail: 'Al-Hashimiya, Babylon & surroundings' },
        { label: 'Flexible Payment', detail: 'Cash on Delivery or Qi Card' },
        { label: 'Events & Gatherings', detail: 'Celebration cakes, petit four & trays' },
      ],
    },
    homeSections: {
      featuredHeading: 'Signature Collections',
      featuredSub:
        'Pick your preferred variety and weights (250g, 500g, 1kg, or 2kg) and add straight to your cart.',
      viewAllMenu: 'Full Price Table',
      storyEyebrow: 'Our Heritage',
      storyHeading: 'Time-Honored Craftsmanship in Al-Hashimiya',
      storyBody:
        'At Al-Halabi Sweets, we combine classic Aleppine and Iraqi sweets (Znoud El Sit, Baklava, Burma, Kashkoul, Bousaliya, Baqcha, Siwar) with handmade Petit Four, Sablés, celebration cakes, and single-serve desserts.',
      storyCta: 'Read Our Story & Gallery',
      reviewsHeading: 'Trusted Across Babylon & Al-Hashimiya',
      reviewsSub: 'Verified feedback from families, event hosts, and local workplaces.',
    },
    menu: {
      heading: 'Sweets & Pastries Price List',
      subheading: 'Choose your preferred category, variety, and weight to add directly to cart and order via WhatsApp.',
      searchPlaceholder: 'Search petit four, baklava, trilece, cakes...',
      viewCards: 'Card View',
      viewTable: 'Full Price Table',
      categories: {
        all: 'All',
        'petit-four': 'Petit Four',
        sables: 'Sablés',
        sweets: 'Oriental Sweets',
        cakes: 'Cakes',
        pieces: 'Pieces',
      },
      sortLabel: 'Sort:',
      sortDefault: 'Menu Order',
      sortLow: 'Price: Low to High',
      sortHigh: 'Price: High to Low',
      addToCart: 'Add to Cart',
      addedFeedback: 'Added',
      detailsBtn: 'Details',
      emptyTitle: 'No matching items found',
      emptyDesc: 'Try adjusting your search phrase or selecting another category.',
      resetFilters: 'Reset Filters',
      ingredientsLabel: 'Ingredients & Details',
      selectFlavor: 'Select Variety',
      selectWeight: 'Select Weight / Size (multi-select supported)',
      selectWeightWarning: 'Please select at least one weight or size first',
      startingFrom: 'From',
      perKg: '1kg price',
      catalogNote:
        'All prices are listed in Iraqi Dinars (IQD) with 250g, 500g, 1kg, 2kg, and individual piece options.',
    },
    offers: {
      heading: 'Special Offers & Bundles',
      subheading: 'Curated bundles for family weekends, office meetings, and special celebrations.',
      includesLabel: 'Bundle Includes',
      saveLabel: 'Save',
      orderOffer: 'Add Bundle to Cart',
      customTitle: 'Planning a Large Celebration or Corporate Order?',
      customDesc:
        'We prepare bespoke trays for weddings, conferences, and institutions with dedicated coordination.',
      customCta: 'Contact Us for Custom Catering',
    },
    about: {
      heading: 'About Us · Al-Halabi Brand',
      subheading:
        'From Al-Hashimiya in Babylon, serving daily handcrafted oriental sweets, petit four, cakes, and single-serve desserts.',
      pillars: [
        {
          title: 'Carefully Sourced Ingredients',
          desc: 'We craft our oriental sweets in either pure clarified butter (ghee) or light vegetable oil with select fillings.',
        },
        {
          title: 'Crafted for Every Gathering',
          desc: 'From classic Baklava and Znoud El Sit to 10-flavor Petit Four, Celebration Cakes, and individual desserts.',
        },
        {
          title: 'Effortless Ordering & Delivery',
          desc: 'Order directly via our store or WhatsApp with delivery across all areas and Cash or Qi Card payment.',
        },
      ],
      brandSectionTitle: 'Official AL HALABI Logo in Brand Colors',
      brandSectionDesc:
        'The official AL HALABI emblem has been harmonized with our warm alabaster cream, roasted espresso brown, and burnished gold palette.',
      downloadSvg: 'Download Harmonized Logo',
      galleryTitle: 'Gallery From Our Kitchen',
      gallerySub: 'A closer look at our fresh pastries, sweets, cakes, and hospitality presentation.',
    },
    contact: {
      heading: 'Contact & Location',
      subheading: 'Reach us daily by phone or WhatsApp, or visit our branch in Al-Hashimiya.',
      branchTitle: 'Our Branch Location',
      landmarkNote: 'Hospital Street · Next to Ramallah School · Al-Hashimiya · Babylon',
      hoursLabel: 'Opening Hours',
      deliveryLabel: 'Delivery Coverage',
      deliveryValue: 'Delivery available to all areas',
      paymentLabel: 'Accepted Payment Methods',
      paymentValue: 'Cash on Delivery · Qi Card',
      openMaps: 'Open in Google Maps',
      phonesTitle: 'Direct Phone & WhatsApp Lines',
      callNow: 'Call',
      whatsappNow: 'WhatsApp',
      formTitle: 'Send an Inquiry or Custom Event Request',
      formName: 'Full Name',
      formPhone: 'Phone Number',
      formMessage: 'Order details or inquiry',
      formSubmit: 'Send via WhatsApp',
    },
    cart: {
      title: 'Order Cart',
      emptyTitle: 'Your cart is currently empty',
      emptyDesc: 'Add your favorite sweets, petit four, cakes, or pieces to start an order.',
      browseMenu: 'Browse Menu',
      subtotal: 'Subtotal',
      deliveryNote: 'Delivery fee is confirmed by area upon WhatsApp confirmation',
      customerInfoTitle: 'Delivery & Payment Details',
      nameLabel: 'Full Name (Optional)',
      namePlaceholder: 'e.g., Ahmed Mohammed',
      phoneLabel: 'Phone Number',
      phonePlaceholder: '078XXXXXXXX',
      areaLabel: 'Address',
      areaPlaceholder: 'Babylon - Al-Hashimiya - area & nearest landmark',
      paymentMethodLabel: 'Payment Method',
      cash: 'Cash on Delivery',
      qicard: 'Qi Card',
      notesLabel: 'Note (Optional)',
      notesPlaceholder: 'Add any extra note or preferred delivery time',
      whatsappNumberLabel: 'Send order to line:',
      sendWhatsapp: 'Send Order',
      confirmLocal: 'Generate Order Receipt',
      copyOrder: 'Copy Order Details',
      copied: 'Copied',
      clearCart: 'Clear Cart',
      validationWarning: 'Please enter your phone number and address to send the order.',
      receiptTitle: 'Order Sent Successfully',
      receiptSub: 'Your complete order details have been prepared for WhatsApp (07801642228).',
      reopenWhatsapp: 'Open WhatsApp Order',
      orderRef: 'Order Ref',
      newOrder: 'Start New Order',
    },
    footer: {
      desc: 'Authentic oriental sweets, petit four, sablés, celebration cakes, and daily slices crafted fresh in Al-Hashimiya, Babylon.',
      quickLinks: 'Quick Links',
      contactHeading: 'Contact & Branch',
      paymentHeading: 'Delivery & Payment',
      rights: '© 2026 Al-Halabi Sweets & Pastries. All rights reserved.',
    },
    phoneModal: {
      title: 'Choose Contact Method',
      subtitle: 'Select whether to call this number from your phone or open it in WhatsApp:',
      callOption: 'Call this number via phone',
      whatsappOption: 'Open WhatsApp for this number',
      close: 'Close',
      tapHint: 'Tap to call or WhatsApp',
    },
  },
} as const;

==================== src/components/CartDrawer.tsx ====================
import React, { useEffect, useMemo, useState } from 'react';
import {
  Banknote,
  Check,
  Copy,
  CreditCard,
  MessageCircle,
  Minus,
  Plus,
  ShoppingBag,
  Trash2,
  X,
} from 'lucide-react';
import { CartItem, Lang, PaymentMethod } from '../types';
import { formatIqd, UI_COPY } from '../data/translations';
import { ResilientImage } from './ResilientImage';
import { STORE_INFO } from '../data/catalog';

// Use the store's primary WhatsApp number so orders always reach the right phone
const ORDER_WHATSAPP_INTERNATIONAL = STORE_INFO.phones[0].international;

const generateOrderRef = () => `HAL-${Math.floor(1000 + Math.random() * 9000)}`;

interface CartDrawerProps {
  isOpen: boolean;
  onClose: () => void;
  lang: Lang;
  items: CartItem[];
  onUpdateQty: (key: string, delta: number) => void;
  onRemoveItem: (key: string) => void;
  onClearCart: () => void;
  onBrowseMenu: () => void;
}

export const CartDrawer: React.FC<CartDrawerProps> = ({
  isOpen,
  onClose,
  lang,
  items,
  onUpdateQty,
  onRemoveItem,
  onClearCart,
  onBrowseMenu,
}) => {
  const t = UI_COPY[lang];
  const [customerPhone, setCustomerPhone] = useState('');
  const [customerArea, setCustomerArea] = useState('');
  const [notes, setNotes] = useState('');
  const [paymentMethod, setPaymentMethod] = useState<PaymentMethod>('cash');
  const [showValidation, setShowValidation] = useState(false);
  const [orderRef, setOrderRef] = useState<string | null>(null);
  const [pendingRef, setPendingRef] = useState<string>(generateOrderRef);
  const [copied, setCopied] = useState(false);

  useEffect(() => {
    if (!isOpen) return;
    const onKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    window.addEventListener('keydown', onKey);
    return () => window.removeEventListener('keydown', onKey);
  }, [isOpen, onClose]);

  const subtotal = useMemo(
    () => items.reduce((sum, item) => sum + item.priceIqd * item.quantity, 0),
    [items]
  );

  const isFormValid =
    customerPhone.trim().length > 0 && customerArea.trim().length > 0;

  const buildOrderMessage = (refCode?: string) => {
    const header =
      lang === 'ar'
        ? `طلب جديد من موقع حلويات ومعجنات الحلبي`
        : `New Order — Al-Halabi Sweets & Pastries`;
    const refLine = refCode
      ? lang === 'ar'
        ? `رقم الطلب: ${refCode}`
        : `Order Ref: ${refCode}`
      : '';
    const lines = items.map((item, idx) => {
      const itemName = lang === 'ar' ? item.nameAr : item.nameEn;
      const vLabel = lang === 'ar' ? item.variantLabelAr : item.variantLabelEn;
      const lineTotal = formatIqd(item.priceIqd * item.quantity, lang);
      return `${idx + 1}. ${itemName} (${vLabel}) × ${item.quantity} = ${lineTotal}`;
    });
    const totalLine =
      lang === 'ar'
        ? `المجموع الكلي: ${formatIqd(subtotal, lang)}`
        : `Total: ${formatIqd(subtotal, lang)}`;
    const payLabel =
      paymentMethod === 'cash' ? t.cart.cash : t.cart.qicard;

    const details =
      lang === 'ar'
        ? [
            `رقم الهاتف: ${customerPhone.trim() || 'غير محدد'}`,
            `العنوان: ${customerArea.trim() || 'غير محدد'}`,
            `طريقة الدفع: ${payLabel}`,
            notes.trim() ? `الملاحظة: ${notes.trim()}` : '',
          ].filter(Boolean)
        : [
            `Phone: ${customerPhone.trim() || 'Not provided'}`,
            `Address: ${customerArea.trim() || 'Not provided'}`,
            `Payment: ${payLabel}`,
            notes.trim() ? `Note: ${notes.trim()}` : '',
          ].filter(Boolean);

    return [header, refLine, '---', ...lines, '---', totalLine, ...details]
      .filter(Boolean)
      .join('\n');
  };

  const currentRef = orderRef || pendingRef;
  const whatsappUrl = `https://wa.me/${ORDER_WHATSAPP_INTERNATIONAL}?text=${encodeURIComponent(
    buildOrderMessage(currentRef)
  )}`;

  const handleSendOrder = () => {
    // Confirm the same reference that was inside the WhatsApp message
    setOrderRef(pendingRef);
  };

  const handleCopySummary = async () => {
    try {
      await navigator.clipboard.writeText(buildOrderMessage(currentRef));
      setCopied(true);
      window.setTimeout(() => setCopied(false), 1800);
    } catch {
      // Clipboard API unavailable
    }
  };

  const handleStartNew = () => {
    setOrderRef(null);
    setPendingRef(generateOrderRef());
    setCustomerPhone('');
    setCustomerArea('');
    setNotes('');
    onClearCart();
    onClose();
  };

  if (!isOpen) return null;

  return (
    <div
      className="fixed inset-0 z-50 flex justify-end bg-[#241710]/60 backdrop-blur-xs"
      onClick={onClose}
      role="dialog"
      aria-modal="true"
      aria-label={t.cart.title}
    >
      <div
        className="w-full max-w-md bg-[#FAF7F2] h-full flex flex-col border-s border-[#E3D6C2]"
        onClick={(e) => e.stopPropagation()}
      >
        {/* Drawer Header */}
        <div className="px-6 py-4 border-b border-[#E3D6C2] flex items-center justify-between gap-4">
          <div className="flex items-center gap-2.5">
            <ShoppingBag className="w-5 h-5 text-[#B88324]" aria-hidden="true" />
            <h2 className="font-display text-xl font-bold text-[#241710]">
              {t.cart.title}
            </h2>
          </div>

          <button
            type="button"
            onClick={onClose}
            aria-label={lang === 'ar' ? 'إغلاق السلة' : 'Close cart'}
            className="w-10 h-10 rounded-lg border border-[#E3D6C2] flex items-center justify-center text-[#241710] hover:bg-[#F3ECE0] cursor-pointer"
          >
            <X className="w-5 h-5" />
          </button>
        </div>

        {/* Drawer Content */}
        <div className="flex-1 overflow-y-auto px-6 py-5 space-y-6">
          {items.length === 0 ? (
            <div className="py-16 text-center space-y-4">
              <div className="w-14 h-14 mx-auto rounded-full bg-[#F3ECE0] border border-[#E3D6C2] flex items-center justify-center text-[#9C6D19]">
                <ShoppingBag className="w-6 h-6" />
              </div>
              <div className="space-y-1.5">
                <h3 className="text-base font-semibold text-[#241710]">
                  {t.cart.emptyTitle}
                </h3>
                <p className="text-sm text-[#665143] max-w-xs mx-auto leading-relaxed">
                  {t.cart.emptyDesc}
                </p>
              </div>
              <button
                type="button"
                onClick={() => {
                  onClose();
                  onBrowseMenu();
                }}
                className="inline-flex items-center justify-center bg-[#B88324] hover:bg-[#9C6D19] text-white px-5 py-2.5 rounded-lg text-sm font-semibold transition-colors cursor-pointer"
              >
                {t.cart.browseMenu}
              </button>
            </div>
          ) : orderRef ? (
            <div className="space-y-5 py-4">
              <div className="p-5 rounded-xl bg-[#F3ECE0] border border-[#E3D6C2] space-y-3">
                <div className="flex items-center gap-2 text-[#48663A] font-bold text-base">
                  <span className="w-6 h-6 rounded-full bg-[#48663A] text-white flex items-center justify-center shrink-0">
                    <Check className="w-3.5 h-3.5" />
                  </span>
                  <span>{t.cart.receiptTitle}</span>
                </div>
                <p className="text-xs text-[#665143] leading-relaxed">
                  {t.cart.receiptSub}
                </p>
                <div className="pt-2 border-t border-[#E3D6C2] space-y-1.5 text-xs">
                  <div className="flex items-center justify-between">
                    <span className="text-[#665143]">{t.cart.orderRef}</span>
                    <span className="font-mono font-bold text-[#241710] tabular-nums">
                      #{orderRef}
                    </span>
                  </div>
                  <div className="flex items-center justify-between">
                    <span className="text-[#665143]">{t.cart.phoneLabel}</span>
                    <span className="font-medium text-[#241710] tabular-nums" dir="ltr">
                      {customerPhone}
                    </span>
                  </div>
                  <div className="flex items-start justify-between gap-4">
                    <span className="text-[#665143] shrink-0">{t.cart.areaLabel}</span>
                    <span className="font-medium text-[#241710] text-end">
                      {customerArea}
                    </span>
                  </div>
                  {notes.trim() && (
                    <div className="flex items-start justify-between gap-4">
                      <span className="text-[#665143] shrink-0">{t.cart.notesLabel}</span>
                      <span className="font-medium text-[#241710] text-end">
                        {notes.trim()}
                      </span>
                    </div>
                  )}
                </div>
                <div className="pt-2 border-t border-[#E3D6C2] flex items-center justify-between text-sm font-bold text-[#241710]">
                  <span>{t.cart.subtotal}</span>
                  <span className="tabular-nums">{formatIqd(subtotal, lang)}</span>
                </div>
              </div>

              <div className="space-y-2.5">
                <a
                  href={`https://wa.me/${ORDER_WHATSAPP_INTERNATIONAL}?text=${encodeURIComponent(
                    buildOrderMessage(orderRef)
                  )}`}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="w-full inline-flex items-center justify-center gap-2 bg-[#48663A] hover:bg-[#3A532F] text-white py-3 px-4 rounded-lg text-sm font-semibold transition-colors min-h-[44px]"
                >
                  <MessageCircle className="w-4 h-4" />
                  <span>{t.cart.reopenWhatsapp}</span>
                </a>

                <button
                  type="button"
                  onClick={handleCopySummary}
                  className="w-full inline-flex items-center justify-center gap-2 border border-[#E3D6C2] bg-[#FAF7F2] hover:bg-[#F3ECE0] text-[#241710] py-2.5 px-4 rounded-lg text-sm font-medium transition-colors cursor-pointer min-h-[42px]"
                >
                  {copied ? <Check className="w-4 h-4 text-[#48663A]" /> : <Copy className="w-4 h-4" />}
                  <span>{copied ? t.cart.copied : t.cart.copyOrder}</span>
                </button>

                <button
                  type="button"
                  onClick={handleStartNew}
                  className="w-full text-center text-xs text-[#665143] hover:text-[#241710] py-2 cursor-pointer"
                >
                  {t.cart.newOrder}
                </button>
              </div>
            </div>
          ) : (
            <>
              {/* Itemized List */}
              <div className="space-y-3">
                <div className="flex items-center justify-between">
                  <span className="text-xs font-medium text-[#665143] tabular-nums">
                    {items.reduce((s, i) => s + i.quantity, 0)}{' '}
                    {lang === 'ar' ? 'أصناف' : 'items'}
                  </span>
                  <button
                    type="button"
                    onClick={onClearCart}
                    className="text-xs text-[#665143] hover:text-[#241710] underline underline-offset-4 cursor-pointer"
                  >
                    {t.cart.clearCart}
                  </button>
                </div>

                <ul className="divide-y divide-[#E3D6C2] border-y border-[#E3D6C2]">
                  {items.map((item) => {
                    const itemName = lang === 'ar' ? item.nameAr : item.nameEn;
                    const variantLabel =
                      lang === 'ar' ? item.variantLabelAr : item.variantLabelEn;
                    return (
                      <li key={item.key} className="py-3.5 flex gap-3.5">
                        <div className="w-16 h-16 rounded-lg overflow-hidden bg-[#EDE3D2] shrink-0">
                          <ResilientImage
                            src={item.image}
                            alt={itemName}
                            fallbackTitle={itemName}
                          />
                        </div>

                        <div className="flex-1 min-w-0 space-y-1.5">
                          <div className="flex items-start justify-between gap-2">
                            <div className="min-w-0">
                              <p className="text-sm font-semibold text-[#241710] truncate">
                                {itemName}
                              </p>
                              <p className="text-xs text-[#665143]">{variantLabel}</p>
                            </div>
                            <button
                              type="button"
                              onClick={() => onRemoveItem(item.key)}
                              aria-label={lang === 'ar' ? 'حذف الصنف' : 'Remove item'}
                              className="text-[#665143] hover:text-[#241710] p-1 cursor-pointer"
                            >
                              <Trash2 className="w-4 h-4" />
                            </button>
                          </div>

                          <div className="flex items-center justify-between gap-2">
                            <div className="inline-flex items-center border border-[#E3D6C2] rounded-md bg-[#FAF7F2]">
                              <button
                                type="button"
                                onClick={() => onUpdateQty(item.key, -1)}
                                aria-label={lang === 'ar' ? 'إنقاص الكمية' : 'Decrease quantity'}
                                className="w-8 h-8 flex items-center justify-center text-[#241710] hover:bg-[#F3ECE0] cursor-pointer"
                              >
                                <Minus className="w-3.5 h-3.5" />
                              </button>
                              <span className="px-2.5 text-xs font-semibold tabular-nums text-[#241710]">
                                {item.quantity}
                              </span>
                              <button
                                type="button"
                                onClick={() => onUpdateQty(item.key, 1)}
                                aria-label={lang === 'ar' ? 'زيادة الكمية' : 'Increase quantity'}
                                className="w-8 h-8 flex items-center justify-center text-[#241710] hover:bg-[#F3ECE0] cursor-pointer"
                              >
                                <Plus className="w-3.5 h-3.5" />
                              </button>
                            </div>

                            <span className="text-sm font-bold text-[#241710] tabular-nums">
                              {formatIqd(item.priceIqd * item.quantity, lang)}
                            </span>
                          </div>
                        </div>
                      </li>
                    );
                  })}
                </ul>
              </div>

              {/* Delivery Form: Phone -> Address -> Payment -> Note */}
              <div className="space-y-4">
                <h3 className="text-sm font-semibold text-[#241710]">
                  {t.cart.customerInfoTitle}
                </h3>

                <div className="space-y-3">
                  {/* 1. Customer Phone */}
                  <div>
                    <label className="block text-xs font-medium text-[#3A261B] mb-1">
                      {t.cart.phoneLabel} *
                    </label>
                    <input
                      type="tel"
                      dir="ltr"
                      value={customerPhone}
                      onChange={(e) => {
                        setCustomerPhone(e.target.value);
                        if (showValidation) setShowValidation(false);
                      }}
                      placeholder={t.cart.phonePlaceholder}
                      className="w-full px-3 py-2.5 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] placeholder:text-[#665143]/60 focus:outline-none focus:border-[#B88324] text-start"
                    />
                  </div>

                  {/* 2. Customer Address */}
                  <div>
                    <label className="block text-xs font-medium text-[#3A261B] mb-1">
                      {t.cart.areaLabel} *
                    </label>
                    <input
                      type="text"
                      value={customerArea}
                      onChange={(e) => {
                        setCustomerArea(e.target.value);
                        if (showValidation) setShowValidation(false);
                      }}
                      placeholder={t.cart.areaPlaceholder}
                      className="w-full px-3 py-2.5 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] placeholder:text-[#665143]/60 focus:outline-none focus:border-[#B88324]"
                    />
                  </div>

                  {/* Payment Methods */}
                  <div className="space-y-1.5">
                    <span className="block text-xs font-medium text-[#3A261B]">
                      {t.cart.paymentMethodLabel}
                    </span>
                    <div className="grid grid-cols-2 gap-2">
                      <button
                        type="button"
                        onClick={() => setPaymentMethod('cash')}
                        className={`flex items-center gap-2 p-2.5 rounded-lg border text-xs font-medium text-start transition-colors cursor-pointer ${
                          paymentMethod === 'cash'
                            ? 'bg-[#241710] text-[#FAF7F2] border-[#241710]'
                            : 'bg-white text-[#241710] border-[#E3D6C2] hover:border-[#B88324]'
                        }`}
                      >
                        <Banknote className="w-4 h-4 shrink-0 text-[#E2B964]" />
                        <span className="leading-tight">{t.cart.cash}</span>
                      </button>

                      <button
                        type="button"
                        onClick={() => setPaymentMethod('qicard')}
                        className={`flex items-center gap-2 p-2.5 rounded-lg border text-xs font-medium text-start transition-colors cursor-pointer ${
                          paymentMethod === 'qicard'
                            ? 'bg-[#241710] text-[#FAF7F2] border-[#241710]'
                            : 'bg-white text-[#241710] border-[#E3D6C2] hover:border-[#B88324]'
                        }`}
                      >
                        <CreditCard className="w-4 h-4 shrink-0 text-[#E2B964]" />
                        <span className="leading-tight">{t.cart.qicard}</span>
                      </button>
                    </div>
                  </div>

                  {/* 3. Note (at the bottom) */}
                  <div>
                    <label className="block text-xs font-medium text-[#3A261B] mb-1">
                      {t.cart.notesLabel}
                    </label>
                    <textarea
                      rows={2}
                      value={notes}
                      onChange={(e) => setNotes(e.target.value)}
                      placeholder={t.cart.notesPlaceholder}
                      className="w-full px-3 py-2 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] placeholder:text-[#665143]/60 focus:outline-none focus:border-[#B88324]"
                    />
                  </div>
                </div>

                {showValidation && (
                  <p className="text-xs font-medium text-[#8C3B2B] bg-[#F8EAE6] border border-[#E3C1B8] rounded-lg px-3 py-2">
                    {t.cart.validationWarning}
                  </p>
                )}
              </div>
            </>
          )}
        </div>

        {/* Drawer Footer */}
        {items.length > 0 && !orderRef && (
          <div className="px-6 py-4 border-t border-[#E3D6C2] bg-[#F3ECE0]/70 space-y-3">
            <div className="flex items-baseline justify-between">
              <span className="text-sm font-medium text-[#3A261B]">
                {t.cart.subtotal}
              </span>
              <span className="text-lg font-bold text-[#241710] tabular-nums">
                {formatIqd(subtotal, lang)}
              </span>
            </div>
            <p className="text-xs text-[#665143]">{t.cart.deliveryNote}</p>

            {isFormValid ? (
              <a
                href={whatsappUrl}
                target="_blank"
                rel="noopener noreferrer"
                onClick={handleSendOrder}
                className="w-full inline-flex items-center justify-center gap-2 bg-[#48663A] hover:bg-[#3A532F] text-white py-3 px-4 rounded-lg text-sm font-semibold transition-colors min-h-[46px]"
              >
                <MessageCircle className="w-4 h-4" />
                <span>{t.cart.sendWhatsapp}</span>
              </a>
            ) : (
              <button
                type="button"
                onClick={() => setShowValidation(true)}
                className="w-full inline-flex items-center justify-center gap-2 bg-[#48663A] hover:bg-[#3A532F] text-white py-3 px-4 rounded-lg text-sm font-semibold transition-colors cursor-pointer min-h-[46px]"
              >
                <MessageCircle className="w-4 h-4" />
                <span>{t.cart.sendWhatsapp}</span>
              </button>
            )}
          </div>
        )}
      </div>
    </div>
  );
};

==================== src/components/Footer.tsx ====================
import React from 'react';
import { Globe, MapPin, Phone } from 'lucide-react';
import { Lang, PageRoute } from '../types';
import { STORE_INFO } from '../data/catalog';
import { UI_COPY } from '../data/translations';
import { HalabiLogo } from './HalabiLogo';
import { SelectedPhone } from './PhoneActionModal';

interface FooterProps {
  lang: Lang;
  onNavigate: (page: PageRoute) => void;
  onToggleLang: () => void;
  onSelectPhone: (phone: SelectedPhone) => void;
}

export const Footer: React.FC<FooterProps> = ({
  lang,
  onNavigate,
  onToggleLang,
  onSelectPhone,
}) => {
  const t = UI_COPY[lang];

  return (
    <footer className="bg-[#241710] text-[#E9DFCE] border-t border-[#3A261B] mt-20">
      <div className="max-w-6xl mx-auto px-4 sm:px-6 py-14 grid grid-cols-1 md:grid-cols-4 gap-10">
        {/* Brand column */}
        <div className="space-y-4">
          <div className="flex items-center gap-3">
            <HalabiLogo className="w-12 h-12 shrink-0" variant="gold-on-dark" />
            <span className="font-display text-xl font-bold text-[#FAF7F2]">
              {t.brandFull}
            </span>
          </div>
          <p className="text-sm text-[#CBBBA6] leading-relaxed">{t.footer.desc}</p>
        </div>

        {/* Quick links */}
        <div className="space-y-3">
          <h3 className="text-sm font-semibold text-[#E2B964]">{t.footer.quickLinks}</h3>
          <ul className="space-y-2 text-sm">
            {(['home', 'menu', 'offers', 'about', 'contact'] as PageRoute[]).map((route) => (
              <li key={route}>
                <button
                  type="button"
                  onClick={() => onNavigate(route)}
                  className="text-[#E9DFCE]/85 hover:text-white transition-colors cursor-pointer"
                >
                  {t.nav[route]}
                </button>
              </li>
            ))}
          </ul>
        </div>

        {/* Contact & Address */}
        <div className="space-y-3">
          <h3 className="text-sm font-semibold text-[#E2B964]">{t.footer.contactHeading}</h3>
          <p className="text-sm text-[#CBBBA6] flex items-start gap-2 leading-relaxed">
            <MapPin className="w-4 h-4 text-[#E2B964] shrink-0 mt-1" aria-hidden="true" />
            <span>{lang === 'ar' ? STORE_INFO.addressAr : STORE_INFO.addressEn}</span>
          </p>
          <ul className="space-y-1.5 text-sm" dir="ltr">
            {STORE_INFO.phones.map((ph) => (
              <li key={ph.display} className="flex items-center gap-2 justify-end md:justify-start">
                <Phone className="w-3.5 h-3.5 text-[#E2B964] shrink-0" aria-hidden="true" />
                <button
                  type="button"
                  onClick={() => onSelectPhone(ph)}
                  className="text-[#E9DFCE] hover:text-[#E2B964] underline-offset-4 hover:underline tabular-nums transition-colors cursor-pointer"
                >
                  {ph.display}
                </button>
              </li>
            ))}
          </ul>
        </div>

        {/* Delivery & Payment */}
        <div className="space-y-3">
          <h3 className="text-sm font-semibold text-[#E2B964]">{t.footer.paymentHeading}</h3>
          <p className="text-sm text-[#CBBBA6]">{t.contact.deliveryValue}</p>
          <p className="text-sm text-[#CBBBA6] leading-relaxed">{t.contact.paymentValue}</p>
          <p className="text-xs text-[#CBBBA6]/85">
            {lang === 'ar' ? STORE_INFO.hoursAr : STORE_INFO.hoursEn}
          </p>
        </div>
      </div>

      <div className="border-t border-[#3A261B]">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 py-4 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-[#CBBBA6]">
          <p>{t.footer.rights}</p>
          <button
            type="button"
            onClick={onToggleLang}
            className="inline-flex items-center gap-1.5 text-[#E2B964] hover:text-white cursor-pointer"
          >
            <Globe className="w-3.5 h-3.5" aria-hidden="true" />
            <span>{t.switchLang}</span>
          </button>
        </div>
      </div>
    </footer>
  );
};

==================== src/components/HalabiLogo.tsx ====================
import React, { useState } from 'react';

interface HalabiLogoProps {
  className?: string;
  variant?: 'gold-on-light' | 'gold-on-dark';
}

export const HALABI_LOGO_IMAGE =
  '/src/assets/images/halabi_brand_logo_harmonized_1797530094175.jpg';

export const HalabiLogo: React.FC<HalabiLogoProps> = ({
  className = 'w-10 h-10',
  variant = 'gold-on-light',
}) => {
  const [imgError, setImgError] = useState(false);
  const borderClass =
    variant === 'gold-on-dark'
      ? 'border-[#C6922C]/70 bg-[#FAF7F2]'
      : 'border-[#E3D6C2] bg-[#FAF7F2]';

  if (imgError) {
    return (
      <div
        className={`${className} rounded-full border ${borderClass} flex items-center justify-center bg-[#241710] text-[#E2B964] font-display font-bold text-sm shrink-0`}
        aria-hidden="true"
      >
        ح
      </div>
    );
  }

  return (
    <div
      className={`${className} rounded-full overflow-hidden border ${borderClass} shrink-0 flex items-center justify-center`}
    >
      <img
        src={HALABI_LOGO_IMAGE}
        alt="AL HALABI Logo"
        referrerPolicy="no-referrer"
        onError={() => setImgError(true)}
        className="w-full h-full object-contain scale-[1.06]"
      />
    </div>
  );
};

==================== src/components/Header.tsx ====================
import React, { useState } from 'react';
import { Globe, Menu, ShoppingBag, X } from 'lucide-react';
import { Lang, PageRoute } from '../types';
import { UI_COPY } from '../data/translations';
import { HalabiLogo } from './HalabiLogo';

interface HeaderProps {
  lang: Lang;
  onToggleLang: () => void;
  activePage: PageRoute;
  onNavigate: (page: PageRoute) => void;
  cartCount: number;
  onOpenCart: () => void;
}

export const Header: React.FC<HeaderProps> = ({
  lang,
  onToggleLang,
  activePage,
  onNavigate,
  cartCount,
  onOpenCart,
}) => {
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const t = UI_COPY[lang];

  const navItems: { id: PageRoute; label: string }[] = [
    { id: 'home', label: t.nav.home },
    { id: 'menu', label: t.nav.menu },
    { id: 'offers', label: t.nav.offers },
    { id: 'about', label: t.nav.about },
    { id: 'contact', label: t.nav.contact },
  ];

  const handleNav = (page: PageRoute) => {
    onNavigate(page);
    setMobileMenuOpen(false);
  };

  return (
    <>
      {/* Non-sticky slim location & language strip */}
      <div className="bg-[#241710] text-[#E9DFCE] text-xs border-b border-[#3A261B]">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 h-8 flex items-center justify-between gap-4">
          <p className="truncate">{t.topBarLocation}</p>
          <button
            type="button"
            onClick={onToggleLang}
            className="inline-flex items-center gap-1.5 text-[#E2B964] hover:text-white transition-colors duration-150 whitespace-nowrap shrink-0 cursor-pointer focus-visible:outline-2 focus-visible:outline-[#E2B964]"
          >
            <Globe className="w-3.5 h-3.5" aria-hidden="true" />
            <span>{t.switchLang}</span>
          </button>
        </div>
      </div>

      {/* Strict 3-zone sticky top bar */}
      <header className="sticky top-0 z-40 bg-[#FAF7F2]/95 backdrop-blur-md border-b border-[#E3D6C2] shadow-[0_1px_8px_rgba(36,23,16,0.04)]">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-8">
          {/* Zone 1: Single-line Brand Mark */}
          <button
            type="button"
            onClick={() => handleNav('home')}
            className="flex items-center gap-2.5 text-start whitespace-nowrap shrink-0 cursor-pointer focus-visible:outline-2 focus-visible:outline-[#B88324] rounded-md"
          >
            <HalabiLogo className="w-11 h-11 shrink-0" />
            <span className="font-display text-xl font-bold tracking-tight text-[#241710] whitespace-nowrap">
              {t.brandShort}
            </span>
          </button>

          {/* Zone 2: 5 clean single-line navigation links */}
          <nav
            aria-label={lang === 'ar' ? 'التنقل الرئيسي' : 'Primary Navigation'}
            className="hidden md:flex items-center gap-7"
          >
            {navItems.map((item) => {
              const isActive = activePage === item.id;
              return (
                <button
                  key={item.id}
                  type="button"
                  onClick={() => handleNav(item.id)}
                  className={`relative py-2 text-sm font-medium whitespace-nowrap shrink-0 transition-colors duration-150 cursor-pointer focus-visible:outline-2 focus-visible:outline-[#B88324] ${
                    isActive
                      ? 'text-[#241710] font-semibold'
                      : 'text-[#665143] hover:text-[#241710]'
                  }`}
                >
                  {item.label}
                  {isActive && (
                    <span className="absolute inset-x-0 bottom-0 h-0.5 bg-[#B88324]" />
                  )}
                </button>
              );
            })}
          </nav>

          {/* Zone 3: Single Primary Action + Mobile Drawer Toggle */}
          <div className="flex items-center gap-2.5 shrink-0">
            <button
              type="button"
              onClick={onOpenCart}
              className="inline-flex items-center gap-2 bg-[#241710] hover:bg-[#3A261B] text-[#FAF7F2] px-4 py-2 rounded-xl text-sm font-medium transition-colors duration-150 whitespace-nowrap shrink-0 cursor-pointer focus-visible:outline-2 focus-visible:outline-[#B88324] min-h-[42px]"
            >
              <ShoppingBag className="w-4 h-4 text-[#E2B964]" aria-hidden="true" />
              <span>{t.cartBtn}</span>
              <span className="tabular-nums text-[#E2B964] font-semibold">
                ({cartCount})
              </span>
            </button>

            <button
              type="button"
              onClick={() => setMobileMenuOpen((prev) => !prev)}
              aria-label={lang === 'ar' ? 'فتح القائمة' : 'Toggle menu'}
              aria-expanded={mobileMenuOpen}
              className="md:hidden inline-flex items-center justify-center w-11 h-11 rounded-lg border border-[#E3D6C2] text-[#241710] hover:bg-[#F3ECE0] transition-colors cursor-pointer"
            >
              {mobileMenuOpen ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
            </button>
          </div>
        </div>

        {/* Mobile navigation drawer */}
        {mobileMenuOpen && (
          <nav
            aria-label={lang === 'ar' ? 'قائمة الهاتف' : 'Mobile Navigation'}
            className="md:hidden border-t border-[#E3D6C2] bg-[#FAF7F2] px-4 py-3 space-y-1"
          >
            {navItems.map((item) => {
              const isActive = activePage === item.id;
              return (
                <button
                  key={item.id}
                  type="button"
                  onClick={() => handleNav(item.id)}
                  className={`w-full text-start px-3 py-2.5 rounded-lg text-sm font-medium transition-colors cursor-pointer ${
                    isActive
                      ? 'bg-[#F3ECE0] text-[#241710] font-semibold'
                      : 'text-[#665143] hover:bg-[#F3ECE0]/60'
                  }`}
                >
                  {item.label}
                </button>
              );
            })}
          </nav>
        )}
      </header>
    </>
  );
};

==================== src/components/PhoneActionModal.tsx ====================
import React, { useEffect } from 'react';
import { MessageCircle, Phone, X } from 'lucide-react';
import { Lang } from '../types';
import { UI_COPY } from '../data/translations';

export interface SelectedPhone {
  display: string;
  international: string;
}

interface PhoneActionModalProps {
  phone: SelectedPhone | null;
  lang: Lang;
  onClose: () => void;
}

export const PhoneActionModal: React.FC<PhoneActionModalProps> = ({
  phone,
  lang,
  onClose,
}) => {
  const t = UI_COPY[lang];

  useEffect(() => {
    if (!phone) return;
    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    window.addEventListener('keydown', handleKeyDown);
    return () => window.removeEventListener('keydown', handleKeyDown);
  }, [phone, onClose]);

  if (!phone) return null;

  const telHref = `tel:+${phone.international}`;
  const whatsappHref = `https://wa.me/${phone.international}`;

  return (
    <div
      className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-[#241710]/60 backdrop-blur-xs"
      role="dialog"
      aria-modal="true"
      aria-labelledby="phone-action-modal-title"
      onClick={onClose}
    >
      <div
        className="w-full max-w-sm rounded-2xl border border-[#E3D6C2] bg-[#FAF7F2] shadow-xl overflow-hidden"
        onClick={(e) => e.stopPropagation()}
      >
        <div className="px-5 py-4 border-b border-[#E3D6C2] bg-[#F3ECE0]/70 flex items-center justify-between gap-3">
          <div className="space-y-0.5">
            <h3
              id="phone-action-modal-title"
              className="text-sm font-semibold text-[#241710]"
            >
              {t.phoneModal.title}
            </h3>
            <p className="text-lg font-bold text-[#9C6D19] tabular-nums" dir="ltr">
              {phone.display}
            </p>
          </div>
          <button
            type="button"
            onClick={onClose}
            aria-label={t.phoneModal.close}
            className="w-9 h-9 rounded-lg border border-[#E3D6C2] bg-white hover:bg-[#F3ECE0] text-[#241710] inline-flex items-center justify-center transition-colors cursor-pointer shrink-0"
          >
            <X className="w-4 h-4" />
          </button>
        </div>

        <div className="p-5 space-y-3">
          <p className="text-xs text-[#665143] leading-relaxed">
            {t.phoneModal.subtitle}
          </p>

          <div className="grid grid-cols-1 gap-2.5 pt-1">
            <a
              href={telHref}
              onClick={onClose}
              className="w-full flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl border border-[#E3D6C2] bg-white hover:bg-[#F3ECE0] hover:border-[#B88324] text-[#241710] transition-colors min-h-[52px]"
            >
              <div className="flex items-center gap-3">
                <span className="w-9 h-9 rounded-lg bg-[#F3ECE0] border border-[#E3D6C2] flex items-center justify-center shrink-0">
                  <Phone className="w-4 h-4 text-[#B88324]" aria-hidden="true" />
                </span>
                <div className="text-start">
                  <p className="text-sm font-semibold text-[#241710]">
                    {t.phoneModal.callOption}
                  </p>
                  <p className="text-[11px] text-[#665143] tabular-nums" dir="ltr">
                    {phone.display}
                  </p>
                </div>
              </div>
            </a>

            <a
              href={whatsappHref}
              target="_blank"
              rel="noopener noreferrer"
              onClick={onClose}
              className="w-full flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl bg-[#48663A] hover:bg-[#3A532F] text-white transition-colors min-h-[52px]"
            >
              <div className="flex items-center gap-3">
                <span className="w-9 h-9 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
                  <MessageCircle className="w-4 h-4 text-white" aria-hidden="true" />
                </span>
                <div className="text-start">
                  <p className="text-sm font-semibold text-white">
                    {t.phoneModal.whatsappOption}
                  </p>
                  <p className="text-[11px] text-white/85 tabular-nums" dir="ltr">
                    +{phone.international}
                  </p>
                </div>
              </div>
            </a>
          </div>
        </div>
      </div>
    </div>
  );
};

==================== src/components/ProductCard.tsx ====================
import React, { useState } from 'react';
import { Check, Plus } from 'lucide-react';
import { Lang, Product, ProductFlavor, ProductVariant } from '../types';
import { formatIqd, UI_COPY } from '../data/translations';
import { ResilientImage } from './ResilientImage';

interface ProductCardProps {
  product: Product;
  lang: Lang;
  onAddToCart: (product: Product, variant: ProductVariant, flavor?: ProductFlavor) => void;
  onSelectProduct: (product: Product) => void;
  wide?: boolean;
}

export const ProductCard: React.FC<ProductCardProps> = ({
  product,
  lang,
  onAddToCart,
  onSelectProduct,
  wide = false,
}) => {
  const hasMultipleWeights = product.variants.length > 1;
  const [selectedVariantIds, setSelectedVariantIds] = useState<string[]>(() =>
    hasMultipleWeights ? [] : [product.variants[0].id]
  );
  const [selectedFlavorIdx, setSelectedFlavorIdx] = useState(0);
  const [justAdded, setJustAdded] = useState(false);
  const [weightWarning, setWeightWarning] = useState(false);

  const t = UI_COPY[lang];
  const selectedVariants = product.variants.filter((v) =>
    selectedVariantIds.includes(v.id)
  );
  const kiloVariant = product.variants.find((v) => v.id === '1kg');
  const minPriceIqd = Math.min(...product.variants.map((v) => v.priceIqd));
  const defaultPriceIqd = kiloVariant ? kiloVariant.priceIqd : minPriceIqd;
  const defaultPriceLabel = kiloVariant ? t.menu.perKg : t.menu.startingFrom;
  const totalPriceIqd = selectedVariants.reduce((sum, v) => sum + v.priceIqd, 0);

  const flavors = product.flavors;
  const selectedFlavor =
    flavors && flavors.length > 0 ? flavors[selectedFlavorIdx] || flavors[0] : undefined;

  const categoryLabel = t.menu.categories[product.category];
  const availability = lang === 'ar' ? product.availabilityTagAr : product.availabilityTagEn;
  const name = lang === 'ar' ? product.nameAr : product.nameEn;
  const subtitle = lang === 'ar' ? product.subtitleAr : product.subtitleEn;

  const toggleVariant = (variantId: string) => {
    setWeightWarning(false);
    setSelectedVariantIds((prev) =>
      prev.includes(variantId)
        ? prev.filter((id) => id !== variantId)
        : [...prev, variantId]
    );
  };

  const handleQuickAdd = (e: React.MouseEvent) => {
    e.stopPropagation();
    if (selectedVariants.length === 0) {
      setWeightWarning(true);
      return;
    }
    selectedVariants.forEach((v) => {
      onAddToCart(product, v, selectedFlavor);
    });
    setJustAdded(true);
    window.setTimeout(() => setJustAdded(false), 1200);
  };

  return (
    <article className="group halabi-card h-full bg-[#FAF7F2] border border-[#E3D6C2] rounded-2xl overflow-hidden flex flex-col">
      {/* Imagery Lead */}
      <button
        type="button"
        onClick={() => onSelectProduct(product)}
        className={`relative w-full overflow-hidden bg-[#EDE3D2] text-start cursor-pointer focus-visible:outline-2 focus-visible:outline-[#B88324] ${
          wide ? 'aspect-[16/9]' : 'aspect-[4/3]'
        }`}
      >
        <ResilientImage
          src={product.image}
          alt={name}
          fallbackTitle={name}
          className="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-[1.03]"
        />
      </button>

      {/* Card Body with uniform bottom baseline */}
      <div className="p-5 sm:p-6 flex-1 flex flex-col gap-5">
        <div className="space-y-2">
          {/* Unboxed inline metadata (Zero-Pill discipline) */}
          <div className="flex items-center gap-2 text-xs text-[#665143]">
            <span>{categoryLabel}</span>
            {availability && (
              <>
                <span aria-hidden="true">·</span>
                <span className="text-[#9C6D19] font-medium">{availability}</span>
              </>
            )}
          </div>

          <button
            type="button"
            onClick={() => onSelectProduct(product)}
            className="text-start block w-full cursor-pointer focus-visible:outline-2 focus-visible:outline-[#B88324] rounded"
          >
            <h3 className="font-display text-xl font-bold text-[#241710] leading-snug group-hover:text-[#9C6D19] transition-colors">
              {name}
            </h3>
          </button>

          <p className="text-sm text-[#665143] leading-relaxed line-clamp-2">{subtitle}</p>
        </div>

        {/* Controls anchored cleanly to the bottom */}
        <div className="mt-auto pt-4 border-t border-[#E3D6C2] space-y-3.5">
          {flavors && flavors.length > 0 && (
            <div className="space-y-1.5">
              <label className="block text-[11px] font-medium text-[#665143]">
                {t.menu.selectFlavor}
              </label>
              {flavors.length <= 2 ? (
                <div className="flex flex-wrap gap-1.5">
                  {flavors.map((fl, idx) => {
                    const active = idx === selectedFlavorIdx;
                    return (
                      <button
                        key={fl.id}
                        type="button"
                        onClick={() => setSelectedFlavorIdx(idx)}
                        className={`px-3 py-1.5 text-xs rounded-lg border transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
                          active
                            ? 'bg-[#B88324] text-white border-[#B88324] font-medium'
                            : 'bg-[#F3ECE0]/60 text-[#3A261B] border-[#E3D6C2] hover:border-[#B88324]'
                        }`}
                      >
                        {lang === 'ar' ? fl.labelAr : fl.labelEn}
                      </button>
                    );
                  })}
                </div>
              ) : (
                <select
                  value={selectedFlavorIdx}
                  onChange={(e) => setSelectedFlavorIdx(Number(e.target.value))}
                  className="w-full px-3 py-2 text-xs bg-white border border-[#E3D6C2] rounded-lg text-[#241710] focus:outline-none focus:border-[#B88324] cursor-pointer"
                >
                  {flavors.map((fl, idx) => (
                    <option key={fl.id} value={idx}>
                      {lang === 'ar' ? fl.labelAr : fl.labelEn}
                    </option>
                  ))}
                </select>
              )}
            </div>
          )}

          {hasMultipleWeights && (
            <div className="space-y-1.5">
              <span className="block text-[11px] font-medium text-[#665143]">
                {t.menu.selectWeight}
              </span>
              <div className="flex flex-wrap gap-1.5">
                {product.variants.map((v) => {
                  const active = selectedVariantIds.includes(v.id);
                  return (
                    <button
                      key={v.id}
                      type="button"
                      aria-pressed={active}
                      onClick={() => toggleVariant(v.id)}
                      className={`inline-flex items-center gap-1 px-2.5 py-1.5 text-xs rounded-lg border transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
                        active
                          ? 'bg-[#241710] text-[#FAF7F2] border-[#241710] font-medium'
                          : 'bg-[#F3ECE0]/50 text-[#665143] border-[#E3D6C2] hover:border-[#B88324] hover:text-[#241710]'
                      }`}
                    >
                      {active && <Check className="w-3 h-3 text-[#E2B964]" aria-hidden="true" />}
                      <span>{lang === 'ar' ? v.labelAr : v.labelEn}</span>
                    </button>
                  );
                })}
              </div>
              {weightWarning && (
                <p className="text-[11px] font-medium text-[#8C3B2B]">
                  {t.menu.selectWeightWarning}
                </p>
              )}
            </div>
          )}

          <div className="pt-1 flex items-center justify-between gap-3">
            <div className="min-w-0">
              {selectedVariants.length > 0 ? (
                <>
                  <p className="text-lg font-bold text-[#241710] tabular-nums leading-tight">
                    {formatIqd(totalPriceIqd, lang)}
                  </p>
                  {selectedVariants.length > 1 ? (
                    <p className="text-[11px] text-[#665143] truncate mt-0.5">
                      {selectedVariants
                        .map((v) => (lang === 'ar' ? v.labelAr : v.labelEn))
                        .join(' + ')}
                    </p>
                  ) : (
                    !hasMultipleWeights && (
                      <p className="text-xs text-[#665143] mt-0.5">
                        {lang === 'ar' ? selectedVariants[0].labelAr : selectedVariants[0].labelEn}
                      </p>
                    )
                  )}
                </>
              ) : (
                <p className="text-xs font-medium text-[#665143] tabular-nums">
                  {defaultPriceLabel}{' '}
                  <span className="text-sm font-bold text-[#241710]">
                    {formatIqd(defaultPriceIqd, lang)}
                  </span>
                </p>
              )}
            </div>

            <button
              type="button"
              onClick={handleQuickAdd}
              className={`inline-flex items-center gap-1.5 px-4 py-2.5 rounded-lg text-xs font-semibold transition-colors duration-150 whitespace-nowrap shrink-0 cursor-pointer min-h-[40px] ${
                justAdded
                  ? 'bg-[#48663A] text-white'
                  : 'bg-[#B88324] hover:bg-[#9C6D19] text-white'
              }`}
            >
              {justAdded ? (
                <>
                  <Check className="w-3.5 h-3.5" aria-hidden="true" />
                  <span>{t.menu.addedFeedback}</span>
                </>
              ) : (
                <>
                  <Plus className="w-3.5 h-3.5" aria-hidden="true" />
                  <span>{t.menu.addToCart}</span>
                </>
              )}
            </button>
          </div>
        </div>
      </div>
    </article>
  );
};

==================== src/components/ProductDetailModal.tsx ====================
import React, { useEffect, useState } from 'react';
import { Check, Plus, X } from 'lucide-react';
import { Lang, Product, ProductFlavor, ProductVariant } from '../types';
import { formatIqd, UI_COPY } from '../data/translations';
import { ResilientImage } from './ResilientImage';

interface ProductDetailModalProps {
  product: Product | null;
  lang: Lang;
  onClose: () => void;
  onAddToCart: (product: Product, variant: ProductVariant, flavor?: ProductFlavor) => void;
}

export const ProductDetailModal: React.FC<ProductDetailModalProps> = ({
  product,
  lang,
  onClose,
  onAddToCart,
}) => {
  const [selectedVariantIds, setSelectedVariantIds] = useState<string[]>([]);
  const [selectedFlavorIdx, setSelectedFlavorIdx] = useState(0);
  const [added, setAdded] = useState(false);
  const [weightWarning, setWeightWarning] = useState(false);

  useEffect(() => {
    if (product) {
      setSelectedVariantIds(
        product.variants.length > 1 ? [] : [product.variants[0].id]
      );
    } else {
      setSelectedVariantIds([]);
    }
    setSelectedFlavorIdx(0);
    setAdded(false);
    setWeightWarning(false);
  }, [product?.id]);

  useEffect(() => {
    if (!product) return;
    const handleKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    window.addEventListener('keydown', handleKey);
    return () => window.removeEventListener('keydown', handleKey);
  }, [product, onClose]);

  if (!product) return null;

  const t = UI_COPY[lang];
  const hasMultipleWeights = product.variants.length > 1;
  const selectedVariants = product.variants.filter((v) =>
    selectedVariantIds.includes(v.id)
  );
  const kiloVariant = product.variants.find((v) => v.id === '1kg');
  const minPriceIqd = Math.min(...product.variants.map((v) => v.priceIqd));
  const defaultPriceIqd = kiloVariant ? kiloVariant.priceIqd : minPriceIqd;
  const defaultPriceLabel = kiloVariant ? t.menu.perKg : t.menu.startingFrom;
  const totalPriceIqd = selectedVariants.reduce((sum, v) => sum + v.priceIqd, 0);

  const flavors = product.flavors;
  const selectedFlavor =
    flavors && flavors.length > 0 ? flavors[selectedFlavorIdx] || flavors[0] : undefined;

  const name = lang === 'ar' ? product.nameAr : product.nameEn;
  const desc = lang === 'ar' ? product.descriptionAr : product.descriptionEn;
  const ingredients = lang === 'ar' ? product.ingredientsAr : product.ingredientsEn;
  const categoryLabel = t.menu.categories[product.category];

  const toggleVariant = (variantId: string) => {
    if (!hasMultipleWeights) return;
    setWeightWarning(false);
    setSelectedVariantIds((prev) =>
      prev.includes(variantId)
        ? prev.filter((id) => id !== variantId)
        : [...prev, variantId]
    );
  };

  const handleAdd = () => {
    if (selectedVariants.length === 0) {
      setWeightWarning(true);
      return;
    }
    selectedVariants.forEach((v) => {
      onAddToCart(product, v, selectedFlavor);
    });
    setAdded(true);
    window.setTimeout(() => setAdded(false), 1200);
  };

  return (
    <div
      className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-[#241710]/65 backdrop-blur-xs"
      onClick={onClose}
      role="dialog"
      aria-modal="true"
      aria-label={name}
    >
      <div
        className="relative w-full max-w-3xl max-h-[90vh] overflow-y-auto bg-[#FAF7F2] border border-[#E3D6C2] rounded-2xl grid md:grid-cols-2"
        onClick={(e) => e.stopPropagation()}
      >
        <button
          type="button"
          onClick={onClose}
          aria-label={lang === 'ar' ? 'إغلاق' : 'Close'}
          className="absolute top-3 end-3 z-10 w-10 h-10 rounded-lg bg-[#FAF7F2]/90 border border-[#E3D6C2] flex items-center justify-center text-[#241710] hover:bg-[#F3ECE0] cursor-pointer"
        >
          <X className="w-5 h-5" />
        </button>

        {/* Image side */}
        <div className="aspect-[4/3] md:aspect-auto md:h-full bg-[#EDE3D2]">
          <ResilientImage
            src={product.image}
            alt={name}
            fallbackTitle={name}
            className="w-full h-full object-cover"
          />
        </div>

        {/* Contiguous Purchase Module */}
        <div className="p-6 sm:p-8 flex flex-col justify-between gap-6">
          <div className="space-y-4">
            <div className="text-xs text-[#665143] flex items-center gap-2">
              <span>{categoryLabel}</span>
              {(product.availabilityTagAr || product.availabilityTagEn) && (
                <>
                  <span aria-hidden="true">·</span>
                  <span className="text-[#9C6D19] font-medium">
                    {lang === 'ar' ? product.availabilityTagAr : product.availabilityTagEn}
                  </span>
                </>
              )}
            </div>

            <h2 className="font-display text-2xl sm:text-3xl font-bold text-[#241710] leading-tight">
              {name}
            </h2>

            <div className="space-y-0.5">
              {selectedVariants.length > 0 ? (
                <>
                  <p className="text-xl font-bold text-[#9C6D19] tabular-nums">
                    {formatIqd(totalPriceIqd, lang)}
                  </p>
                  {selectedVariants.length > 1 && (
                    <p className="text-xs text-[#665143]">
                      {selectedVariants
                        .map((v) => (lang === 'ar' ? v.labelAr : v.labelEn))
                        .join(' + ')}
                    </p>
                  )}
                </>
              ) : (
                <p className="text-sm font-semibold text-[#665143] tabular-nums">
                  {defaultPriceLabel}{' '}
                  <span className="font-bold text-[#9C6D19]">
                    {formatIqd(defaultPriceIqd, lang)}
                  </span>
                </p>
              )}
            </div>

            <p className="text-sm text-[#3A261B] leading-relaxed">{desc}</p>

            <div className="pt-3 border-t border-[#E3D6C2]">
              <p className="text-xs font-semibold text-[#241710] mb-1">
                {t.menu.ingredientsLabel}
              </p>
              <p className="text-xs text-[#665143] leading-relaxed">{ingredients}</p>
            </div>

            {flavors && flavors.length > 0 && (
              <div className="space-y-2">
                <p className="text-xs font-semibold text-[#241710]">{t.menu.selectFlavor}</p>
                <div className="flex flex-wrap gap-1.5">
                  {flavors.map((fl, idx) => {
                    const active = idx === selectedFlavorIdx;
                    return (
                      <button
                        key={fl.id}
                        type="button"
                        onClick={() => setSelectedFlavorIdx(idx)}
                        className={`px-2.5 py-1.5 rounded-lg text-xs font-medium border transition-colors cursor-pointer ${
                          active
                            ? 'bg-[#B88324] text-white border-[#B88324]'
                            : 'bg-[#F3ECE0] text-[#241710] border-[#E3D6C2] hover:border-[#B88324]'
                        }`}
                      >
                        {lang === 'ar' ? fl.labelAr : fl.labelEn}
                      </button>
                    );
                  })}
                </div>
              </div>
            )}

            <div className="space-y-2">
              <p className="text-xs font-semibold text-[#241710]">{t.menu.selectWeight}</p>
              <div className="flex flex-wrap gap-2">
                {product.variants.map((v) => {
                  const active = selectedVariantIds.includes(v.id);
                  return (
                    <button
                      key={v.id}
                      type="button"
                      aria-pressed={active}
                      onClick={() => toggleVariant(v.id)}
                      className={`inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs font-medium border transition-colors cursor-pointer ${
                        active
                          ? 'bg-[#241710] text-[#FAF7F2] border-[#241710]'
                          : 'bg-[#F3ECE0] text-[#241710] border-[#E3D6C2] hover:border-[#B88324]'
                      }`}
                    >
                      {active && <Check className="w-3.5 h-3.5 text-[#E2B964]" aria-hidden="true" />}
                      <span>
                        {lang === 'ar' ? v.labelAr : v.labelEn} · {formatIqd(v.priceIqd, lang)}
                      </span>
                    </button>
                  );
                })}
              </div>
              {weightWarning && (
                <p className="text-xs font-medium text-[#8C3B2B]">
                  {t.menu.selectWeightWarning}
                </p>
              )}
            </div>
          </div>

          <button
            type="button"
            onClick={handleAdd}
            className={`w-full inline-flex items-center justify-center gap-2 py-3 px-5 rounded-lg text-sm font-semibold transition-colors cursor-pointer min-h-[44px] ${
              added
                ? 'bg-[#48663A] text-white'
                : 'bg-[#B88324] hover:bg-[#9C6D19] text-white'
            }`}
          >
            {added ? (
              <>
                <Check className="w-4 h-4" />
                <span>{t.menu.addedFeedback}</span>
              </>
            ) : (
              <>
                <Plus className="w-4 h-4" />
                <span>
                  {selectedVariants.length > 0
                    ? `${t.menu.addToCart} · ${formatIqd(totalPriceIqd, lang)}`
                    : t.menu.addToCart}
                </span>
              </>
            )}
          </button>
        </div>
      </div>
    </div>
  );
};

==================== src/components/ResilientImage.tsx ====================
import React, { useState } from 'react';
import { HalabiLogo } from './HalabiLogo';

interface ResilientImageProps {
  src: string;
  alt: string;
  className?: string;
  fallbackTitle?: string;
}

export const ResilientImage: React.FC<ResilientImageProps> = ({
  src,
  alt,
  className = 'w-full h-full object-cover',
  fallbackTitle,
}) => {
  const [hasError, setHasError] = useState(false);

  if (hasError || !src) {
    return (
      <div
        role="img"
        aria-label={alt}
        className="w-full h-full flex flex-col items-center justify-center gap-2 bg-gradient-to-br from-[#EFE6D7] via-[#FAF7F2] to-[#E5D6BE] p-4 text-center"
      >
        <HalabiLogo className="w-10 h-10 opacity-85" />
        <span className="text-xs font-medium text-[#665143] line-clamp-2">
          {fallbackTitle || alt}
        </span>
      </div>
    );
  }

  return (
    <img
      src={src}
      alt={alt}
      referrerPolicy="no-referrer"
      loading="lazy"
      onError={() => setHasError(true)}
      className={className}
    />
  );
};

==================== src/pages/AboutGalleryPage.tsx ====================
import React, { useState } from 'react';
import { Download, X } from 'lucide-react';
import { GalleryPhoto, Lang } from '../types';
import { GALLERY_PHOTOS } from '../data/catalog';
import { UI_COPY } from '../data/translations';
import { HALABI_LOGO_IMAGE, HalabiLogo } from '../components/HalabiLogo';
import { ResilientImage } from '../components/ResilientImage';

interface AboutGalleryPageProps {
  lang: Lang;
}

export const AboutGalleryPage: React.FC<AboutGalleryPageProps> = ({ lang }) => {
  const [lightboxPhoto, setLightboxPhoto] = useState<GalleryPhoto | null>(null);
  const t = UI_COPY[lang];

  const handleDownloadLogo = () => {
    const link = document.createElement('a');
    link.href = HALABI_LOGO_IMAGE;
    link.download = 'al-halabi-official-logo.jpg';
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
  };

  return (
    <div className="max-w-6xl mx-auto px-4 sm:px-6 pt-8 sm:pt-12 space-y-16">
      {/* About & Heritage Header */}
      <section className="space-y-8">
        <div className="space-y-3 border-b border-[#E3D6C2] pb-6 max-w-3xl">
          <h1 className="font-display text-3xl sm:text-5xl font-bold text-[#241710]">
            {t.about.heading}
          </h1>
          <p className="text-base text-[#665143] leading-relaxed">{t.about.subheading}</p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {t.about.pillars.map((pillar, idx) => (
            <div
              key={pillar.title}
              className="halabi-card p-6 sm:p-7 rounded-2xl border border-[#E3D6C2] bg-[#F3ECE0]/55 space-y-2.5"
            >
              <span className="text-xs font-semibold text-[#9C6D19] tabular-nums">
                0{idx + 1}.
              </span>
              <h2 className="font-display text-2xl font-bold text-[#241710]">{pillar.title}</h2>
              <p className="text-sm text-[#665143] leading-relaxed">{pillar.desc}</p>
            </div>
          ))}
        </div>
      </section>

      {/* New Official Brand Identity & Logo Showcase */}
      <section className="rounded-2xl border border-[#E3D6C2] bg-[#FAF7F2] p-6 sm:p-10 grid lg:grid-cols-12 gap-8 items-center">
        <div className="lg:col-span-6 space-y-4">
          <h2 className="font-display text-2xl sm:text-3xl font-bold text-[#241710]">
            {t.about.brandSectionTitle}
          </h2>
          <p className="text-sm text-[#3A261B] leading-relaxed">
            {t.about.brandSectionDesc}
          </p>
          <div className="pt-2">
            <button
              type="button"
              onClick={handleDownloadLogo}
              className="inline-flex items-center gap-2 bg-[#241710] hover:bg-[#3A261B] text-[#FAF7F2] px-5 py-2.5 rounded-lg text-sm font-semibold transition-colors cursor-pointer min-h-[42px]"
            >
              <Download className="w-4 h-4 text-[#E2B964]" aria-hidden="true" />
              <span>{t.about.downloadSvg}</span>
            </button>
          </div>
        </div>

        <div className="lg:col-span-6 grid grid-cols-2 gap-4">
          {/* Light Logo Lockup */}
          <div className="p-6 rounded-xl border border-[#E3D6C2] bg-[#F3ECE0] flex flex-col items-center justify-center gap-3 text-center">
            <HalabiLogo className="w-28 h-28" variant="gold-on-light" />
            <span className="font-display text-lg font-bold text-[#241710]">
              {t.brandFull}
            </span>
          </div>

          {/* Dark Logo Lockup */}
          <div className="p-6 rounded-xl border border-[#3A261B] bg-[#241710] flex flex-col items-center justify-center gap-3 text-center">
            <HalabiLogo className="w-28 h-28" variant="gold-on-dark" />
            <span className="font-display text-lg font-bold text-[#E2B964]">
              {t.brandFull}
            </span>
          </div>
        </div>
      </section>

      {/* Photo Gallery */}
      <section className="space-y-6">
        <div className="space-y-1 border-b border-[#E3D6C2] pb-4">
          <h2 className="font-display text-2xl sm:text-3xl font-bold text-[#241710]">
            {t.about.galleryTitle}
          </h2>
          <p className="text-sm text-[#665143]">{t.about.gallerySub}</p>
        </div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {GALLERY_PHOTOS.map((photo) => {
            const title = lang === 'ar' ? photo.titleAr : photo.titleEn;
            const caption = lang === 'ar' ? photo.captionAr : photo.captionEn;
            const cat = lang === 'ar' ? photo.categoryAr : photo.categoryEn;
            return (
              <figure
                key={photo.id}
                className="group halabi-card border border-[#E3D6C2] rounded-2xl overflow-hidden bg-[#FAF7F2]"
              >
                <button
                  type="button"
                  onClick={() => setLightboxPhoto(photo)}
                  className="aspect-[4/3] w-full overflow-hidden bg-[#EDE3D2] block cursor-pointer"
                >
                  <ResilientImage
                    src={photo.image}
                    alt={title}
                    fallbackTitle={title}
                    className="w-full h-full object-cover transition-transform duration-300 group-hover:scale-[1.03]"
                  />
                </button>
                <figcaption className="p-4 space-y-1">
                  <p className="text-xs text-[#9C6D19] font-medium">{cat}</p>
                  <p className="text-sm font-semibold text-[#241710]">{title}</p>
                  <p className="text-xs text-[#665143] leading-relaxed">{caption}</p>
                </figcaption>
              </figure>
            );
          })}
        </div>
      </section>

      {/* Lightbox Modal */}
      {lightboxPhoto && (
        <div
          className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-[#241710]/80 backdrop-blur-xs"
          onClick={() => setLightboxPhoto(null)}
          role="dialog"
          aria-modal="true"
        >
          <div
            className="relative max-w-3xl w-full bg-[#FAF7F2] rounded-2xl overflow-hidden border border-[#E3D6C2]"
            onClick={(e) => e.stopPropagation()}
          >
            <button
              type="button"
              onClick={() => setLightboxPhoto(null)}
              aria-label={lang === 'ar' ? 'إغلاق' : 'Close'}
              className="absolute top-3 end-3 z-10 w-10 h-10 rounded-lg bg-[#FAF7F2]/90 border border-[#E3D6C2] flex items-center justify-center text-[#241710] cursor-pointer"
            >
              <X className="w-5 h-5" />
            </button>
            <div className="aspect-[4/3] bg-[#EDE3D2]">
              <ResilientImage
                src={lightboxPhoto.image}
                alt={lang === 'ar' ? lightboxPhoto.titleAr : lightboxPhoto.titleEn}
                className="w-full h-full object-cover"
              />
            </div>
            <div className="p-5">
              <p className="text-base font-semibold text-[#241710]">
                {lang === 'ar' ? lightboxPhoto.titleAr : lightboxPhoto.titleEn}
              </p>
              <p className="text-sm text-[#665143]">
                {lang === 'ar' ? lightboxPhoto.captionAr : lightboxPhoto.captionEn}
              </p>
            </div>
          </div>
        </div>
      )}
    </div>
  );
};

==================== src/pages/ContactPage.tsx ====================
import React, { useState } from 'react';
import { Clock, CreditCard, ExternalLink, MapPin, MessageCircle, Phone, Truck } from 'lucide-react';
import { Lang } from '../types';
import { STORE_INFO } from '../data/catalog';
import { UI_COPY } from '../data/translations';
import { SelectedPhone } from '../components/PhoneActionModal';

interface ContactPageProps {
  lang: Lang;
  onSelectPhone: (phone: SelectedPhone) => void;
}

export const ContactPage: React.FC<ContactPageProps> = ({ lang, onSelectPhone }) => {
  const t = UI_COPY[lang];
  const [name, setName] = useState('');
  const [phone, setPhone] = useState('');
  const [message, setMessage] = useState('');

  const whatsappInquiryUrl = `https://wa.me/${STORE_INFO.phones[0].international}?text=${encodeURIComponent(
    lang === 'ar'
      ? `مرحباً حلويات ومعجنات الحلبي،\nالاسم: ${name || '-'}\nالهاتف: ${phone || '-'}\nالاستفسار: ${message || 'استفسار عام'}`
      : `Hello Al-Halabi Sweets & Pastries,\nName: ${name || '-'}\nPhone: ${phone || '-'}\nInquiry: ${message || 'General inquiry'}`
  )}`;

  return (
    <section className="max-w-6xl mx-auto px-4 sm:px-6 pt-8 sm:pt-12 space-y-12">
      <div className="space-y-2 border-b border-[#E3D6C2] pb-6">
        <h1 className="font-display text-3xl sm:text-5xl font-bold text-[#241710]">
          {t.contact.heading}
        </h1>
        <p className="text-sm sm:text-base text-[#665143] max-w-2xl leading-relaxed">
          {t.contact.subheading}
        </p>
      </div>

      <div className="grid lg:grid-cols-12 gap-8 items-start">
        {/* Location & Store Info */}
        <div className="lg:col-span-7 space-y-6">
          {/* Interactive Architectural Location Card */}
          <div className="rounded-2xl border border-[#E3D6C2] bg-[#FAF7F2] overflow-hidden shadow-[0_2px_10px_rgba(36,23,16,0.04)]">
            <div className="p-6 space-y-4">
              <div className="flex items-start justify-between gap-4">
                <div className="space-y-1">
                  <h2 className="font-display text-2xl font-bold text-[#241710]">
                    {t.contact.branchTitle}
                  </h2>
                  <p className="text-sm text-[#3A261B] font-medium flex items-start gap-2">
                    <MapPin className="w-4 h-4 text-[#B88324] shrink-0 mt-0.5" aria-hidden="true" />
                    <span>{t.contact.landmarkNote}</span>
                  </p>
                </div>
              </div>

              {/* Clean schematic street map illustration of Al-Hashimiya Hospital Street */}
              <div className="rounded-xl border border-[#E3D6C2] bg-[#F3ECE0] p-4">
                <svg
                  viewBox="0 0 600 220"
                  className="w-full h-44 rounded-lg"
                  role="img"
                  aria-label={t.contact.landmarkNote}
                >
                  <rect width="600" height="220" fill="#F6EFE2" />
                  {/* City blocks */}
                  <rect x="30" y="25" width="160" height="65" rx="8" fill="#E9DEC9" />
                  <rect x="220" y="25" width="170" height="65" rx="8" fill="#E4D6BE" stroke="#C6922C" strokeWidth="1.5" />
                  <rect x="420" y="25" width="150" height="65" rx="8" fill="#E9DEC9" stroke="#C6922C" strokeWidth="0.75" strokeDasharray="4 3" />
                  <rect x="30" y="135" width="230" height="60" rx="8" fill="#E9DEC9" />
                  <rect x="290" y="135" width="280" height="60" rx="8" fill="#E9DEC9" />
                  {/* Main Hospital Street */}
                  <rect x="0" y="100" width="600" height="26" fill="#D8C8AE" />
                  <line x1="0" y1="113" x2="600" y2="113" stroke="#FAF7F2" strokeWidth="1.5" strokeDasharray="8 8" />
                  {/* Labels */}
                  <text x="300" y="117" textAnchor="middle" fill="#3A261B" fontSize="11" fontWeight="600">
                    {lang === 'ar' ? 'شارع المستشفى — قضاء الهاشمية' : 'Hospital Street — Al-Hashimiya'}
                  </text>
                  <text x="110" y="61" textAnchor="middle" fill="#665143" fontSize="11">
                    {lang === 'ar' ? 'محلات مجاورة' : 'Nearby Shops'}
                  </text>
                  <text x="495" y="61" textAnchor="middle" fill="#3A261B" fontSize="11" fontWeight="600">
                    {lang === 'ar' ? 'مدرسة رام الله' : 'Ramallah School'}
                  </text>
                  <text x="145" y="169" textAnchor="middle" fill="#665143" fontSize="10.5">
                    {lang === 'ar' ? 'محلات تجارية' : 'Local Shops'}
                  </text>
                  <text x="430" y="169" textAnchor="middle" fill="#665143" fontSize="10.5">
                    {lang === 'ar' ? 'محلات تجارية' : 'Local Shops'}
                  </text>
                  {/* Pin */}
                  <circle cx="305" cy="57" r="16" fill="#241710" />
                  <circle cx="305" cy="57" r="6" fill="#E2B964" />
                  <text x="305" y="83" textAnchor="middle" fill="#241710" fontSize="11" fontWeight="700">
                    {lang === 'ar' ? 'حلويات ومعجنات الحلبي' : 'Al-Halabi Sweets & Pastries'}
                  </text>
                </svg>
              </div>

              <div className="grid sm:grid-cols-3 gap-4 pt-2">
                <div className="space-y-1">
                  <p className="text-xs font-semibold text-[#665143] flex items-center gap-1.5">
                    <Clock className="w-3.5 h-3.5 text-[#B88324]" aria-hidden="true" />
                    <span>{t.contact.hoursLabel}</span>
                  </p>
                  <p className="text-xs text-[#241710]">
                    {lang === 'ar' ? STORE_INFO.hoursAr : STORE_INFO.hoursEn}
                  </p>
                </div>

                <div className="space-y-1">
                  <p className="text-xs font-semibold text-[#665143] flex items-center gap-1.5">
                    <Truck className="w-3.5 h-3.5 text-[#B88324]" aria-hidden="true" />
                    <span>{t.contact.deliveryLabel}</span>
                  </p>
                  <p className="text-xs text-[#241710]">{t.contact.deliveryValue}</p>
                </div>

                <div className="space-y-1">
                  <p className="text-xs font-semibold text-[#665143] flex items-center gap-1.5">
                    <CreditCard className="w-3.5 h-3.5 text-[#B88324]" aria-hidden="true" />
                    <span>{t.contact.paymentLabel}</span>
                  </p>
                  <p className="text-xs text-[#241710]">{t.contact.paymentValue}</p>
                </div>
              </div>

              <div className="pt-2">
                <a
                  href={STORE_INFO.mapsUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="inline-flex items-center gap-2 bg-[#241710] hover:bg-[#3A261B] text-[#FAF7F2] px-5 py-2.5 rounded-lg text-sm font-medium transition-colors"
                >
                  <ExternalLink className="w-4 h-4 text-[#E2B964]" aria-hidden="true" />
                  <span>{t.contact.openMaps}</span>
                </a>
              </div>
            </div>
          </div>

          {/* Direct Phones */}
          <div className="rounded-2xl border border-[#E3D6C2] bg-[#F3ECE0]/60 p-6 space-y-4">
            <h2 className="text-base font-semibold text-[#241710]">
              {t.contact.phonesTitle}
            </h2>
            <div className="grid sm:grid-cols-3 gap-3">
              {STORE_INFO.phones.map((ph) => (
                <button
                  key={ph.display}
                  type="button"
                  onClick={() => onSelectPhone(ph)}
                  className="group p-4 rounded-xl border border-[#E3D6C2] bg-[#FAF7F2] hover:bg-white hover:border-[#B88324] text-start space-y-2.5 transition-colors cursor-pointer"
                >
                  <div className="flex items-center justify-between gap-2">
                    <span className="text-base font-bold text-[#241710] group-hover:text-[#9C6D19] tabular-nums transition-colors" dir="ltr">
                      {ph.display}
                    </span>
                    <div className="flex items-center gap-1.5 shrink-0">
                      <Phone className="w-3.5 h-3.5 text-[#B88324]" aria-hidden="true" />
                      <MessageCircle className="w-3.5 h-3.5 text-[#48663A]" aria-hidden="true" />
                    </div>
                  </div>
                  <p className="text-xs text-[#665143] group-hover:text-[#241710] transition-colors">
                    {t.phoneModal.tapHint}
                  </p>
                </button>
              ))}
            </div>
          </div>
        </div>

        {/* Direct Inquiry Form -> WhatsApp */}
        <div className="lg:col-span-5 rounded-2xl border border-[#E3D6C2] bg-[#FAF7F2] p-6 sm:p-8 space-y-5 shadow-[0_2px_10px_rgba(36,23,16,0.04)]">
          <h2 className="font-display text-2xl font-bold text-[#241710]">
            {t.contact.formTitle}
          </h2>

          <div className="space-y-4">
            <div>
              <label className="block text-xs font-medium text-[#3A261B] mb-1">
                {t.contact.formName}
              </label>
              <input
                type="text"
                value={name}
                onChange={(e) => setName(e.target.value)}
                className="w-full px-3.5 py-2.5 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] focus:outline-none focus:border-[#B88324]"
              />
            </div>

            <div>
              <label className="block text-xs font-medium text-[#3A261B] mb-1">
                {t.contact.formPhone}
              </label>
              <input
                type="tel"
                dir="ltr"
                value={phone}
                onChange={(e) => setPhone(e.target.value)}
                className="w-full px-3.5 py-2.5 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] focus:outline-none focus:border-[#B88324] text-start"
              />
            </div>

            <div>
              <label className="block text-xs font-medium text-[#3A261B] mb-1">
                {t.contact.formMessage}
              </label>
              <textarea
                rows={4}
                value={message}
                onChange={(e) => setMessage(e.target.value)}
                className="w-full px-3.5 py-2.5 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] focus:outline-none focus:border-[#B88324]"
              />
            </div>

            <a
              href={whatsappInquiryUrl}
              target="_blank"
              rel="noopener noreferrer"
              className="w-full inline-flex items-center justify-center gap-2 bg-[#B88324] hover:bg-[#9C6D19] text-white py-3 px-5 rounded-lg text-sm font-semibold transition-colors min-h-[44px]"
            >
              <MessageCircle className="w-4 h-4" aria-hidden="true" />
              <span>{t.contact.formSubmit}</span>
            </a>
          </div>
        </div>
      </div>
    </section>
  );
};

==================== src/pages/HomePage.tsx ====================
import React, { useMemo, useState } from 'react';
import { ArrowLeft, ArrowRight, Check, FolderOpen, MessageCircle, Plus, Star } from 'lucide-react';
import { Lang, PageRoute, Product, ProductCategory, ProductFlavor, ProductVariant } from '../types';
import { PRODUCTS, REVIEWS, STORE_INFO } from '../data/catalog';
import { formatIqd, UI_COPY } from '../data/translations';
import { ProductCard } from '../components/ProductCard';
import { ResilientImage } from '../components/ResilientImage';

interface HomePageProps {
  lang: Lang;
  onNavigate: (page: PageRoute) => void;
  onAddToCart: (product: Product, variant: ProductVariant, flavor?: ProductFlavor) => void;
  onSelectProduct: (product: Product) => void;
}

export const HomePage: React.FC<HomePageProps> = ({
  lang,
  onNavigate,
  onAddToCart,
  onSelectProduct,
}) => {
  const [activeCategory, setActiveCategory] = useState<Exclude<ProductCategory, 'pieces'>>('all');
  const [addedPieceId, setAddedPieceId] = useState<string | null>(null);
  const t = UI_COPY[lang];
  const DirectionArrow = lang === 'ar' ? ArrowLeft : ArrowRight;

  const pieceProducts = useMemo(
    () => PRODUCTS.filter((p) => p.category === 'pieces'),
    []
  );

  const mainCollectionProducts = useMemo(() => {
    const nonPieces = PRODUCTS.filter((p) => p.category !== 'pieces');
    if (activeCategory === 'all') return nonPieces;
    return nonPieces.filter((p) => p.category === activeCategory);
  }, [activeCategory]);

  const categories: { id: Exclude<ProductCategory, 'pieces'>; label: string }[] = [
    { id: 'all', label: t.menu.categories.all },
    { id: 'petit-four', label: t.menu.categories['petit-four'] },
    { id: 'sables', label: t.menu.categories.sables },
    { id: 'sweets', label: t.menu.categories.sweets },
    { id: 'cakes', label: t.menu.categories.cakes },
  ];

  const handleAddPiece = (e: React.MouseEvent, piece: Product) => {
    e.stopPropagation();
    onAddToCart(piece, piece.variants[0]);
    setAddedPieceId(piece.id);
    window.setTimeout(() => setAddedPieceId(null), 1100);
  };

  return (
    <div className="space-y-20 sm:space-y-24">
      {/* Section 1: Storefront Split Hero + 4-Column Trust Strip */}
      <section className="max-w-6xl mx-auto px-4 sm:px-6 pt-8 sm:pt-12 space-y-8">
        <div className="grid lg:grid-cols-12 gap-8 lg:gap-10 items-stretch">
          {/* Copy Column */}
          <div className="lg:col-span-6 flex flex-col justify-center space-y-6 py-2">
            <p className="text-xs sm:text-sm font-medium text-[#9C6D19]">
              {t.hero.eyebrow}
            </p>

            <h1 className="font-display text-3xl sm:text-5xl font-bold text-[#241710] leading-[1.22]">
              {t.hero.title}
            </h1>

            <p className="text-base text-[#3A261B] leading-relaxed max-w-xl">
              {t.hero.subtitle}
            </p>

            <div className="flex flex-wrap items-center gap-3 pt-2">
              <button
                type="button"
                onClick={() => onNavigate('menu')}
                className="inline-flex items-center gap-2 bg-[#B88324] hover:bg-[#9C6D19] text-white px-6 py-3 rounded-xl text-sm font-semibold transition-colors duration-150 whitespace-nowrap cursor-pointer min-h-[46px]"
              >
                <span>{t.hero.ctaPrimary}</span>
                <DirectionArrow className="w-4 h-4" aria-hidden="true" />
              </button>

              <a
                href={`https://wa.me/${STORE_INFO.phones[0].international}`}
                target="_blank"
                rel="noopener noreferrer"
                className="inline-flex items-center gap-2 border border-[#D9C7AB] bg-[#F3ECE0] hover:bg-[#EDE3D2] text-[#241710] px-5 py-3 rounded-xl text-sm font-medium transition-colors duration-150 whitespace-nowrap min-h-[46px]"
              >
                <MessageCircle className="w-4 h-4 text-[#48663A]" aria-hidden="true" />
                <span>{t.hero.ctaSecondary}</span>
              </a>
            </div>
          </div>

          {/* Editorial Imagery Column */}
          <div className="lg:col-span-6">
            <div className="aspect-[16/10] lg:aspect-auto lg:h-full min-h-[300px] rounded-2xl overflow-hidden border border-[#E3D6C2] bg-[#EDE3D2] halabi-media-shadow">
              <ResilientImage
                src={STORE_INFO.heroImage}
                alt={t.brandFull}
                fallbackTitle={t.brandFull}
                className="w-full h-full object-cover"
              />
            </div>
          </div>
        </div>

        {/* Full-width 4-column Trust & Operations Strip */}
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 border border-[#E3D6C2] rounded-2xl bg-[#F3ECE0]/55 divide-y sm:divide-y-0 sm:divide-x rtl:sm:divide-x-reverse divide-[#E3D6C2]">
          {t.hero.trustStrip.map((item) => (
            <div key={item.label} className="p-5 sm:p-6 space-y-1.5">
              <p className="text-sm font-semibold text-[#241710]">{item.label}</p>
              <p className="text-xs text-[#665143] leading-relaxed">{item.detail}</p>
            </div>
          ))}
        </div>
      </section>

      {/* Section 2: Balanced Main Collection Grid (3 top + 2 wide bottom when viewing All) */}
      <section className="max-w-6xl mx-auto px-4 sm:px-6 space-y-7">
        <div className="flex flex-col sm:flex-row sm:items-end justify-between gap-4 border-b border-[#E3D6C2] pb-5">
          <div className="space-y-1.5 max-w-2xl">
            <h2 className="font-display text-3xl sm:text-4xl font-bold text-[#241710]">
              {t.homeSections.featuredHeading}
            </h2>
            <p className="text-sm sm:text-base text-[#665143] leading-relaxed">
              {t.homeSections.featuredSub}
            </p>
          </div>

          <button
            type="button"
            onClick={() => onNavigate('menu')}
            className="inline-flex items-center gap-1.5 text-sm font-semibold text-[#9C6D19] hover:text-[#241710] transition-colors whitespace-nowrap shrink-0 cursor-pointer"
          >
            <span>{t.homeSections.viewAllMenu}</span>
            <DirectionArrow className="w-4 h-4" aria-hidden="true" />
          </button>
        </div>

        {/* Clean Category Filter Tabs */}
        <div className="flex flex-wrap items-center gap-1.5 p-1 bg-[#F3ECE0] border border-[#E3D6C2] rounded-xl w-fit">
          {categories.map((cat) => {
            const active = activeCategory === cat.id;
            return (
              <button
                key={cat.id}
                type="button"
                onClick={() => setActiveCategory(cat.id)}
                className={`px-3.5 py-2 text-xs sm:text-sm font-medium rounded-lg transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
                  active
                    ? 'bg-[#241710] text-[#FAF7F2]'
                    : 'text-[#665143] hover:text-[#241710]'
                }`}
              >
                {cat.label}
              </button>
            );
          })}
        </div>

        {activeCategory === 'all' && mainCollectionProducts.length === 5 ? (
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-6">
            {mainCollectionProducts.map((product, idx) => {
              const isWideRow = idx >= 3;
              return (
                <div
                  key={product.id}
                  className={isWideRow ? 'lg:col-span-3' : 'lg:col-span-2'}
                >
                  <ProductCard
                    product={product}
                    lang={lang}
                    wide={isWideRow}
                    onAddToCart={onAddToCart}
                    onSelectProduct={onSelectProduct}
                  />
                </div>
              );
            })}
          </div>
        ) : (
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            {mainCollectionProducts.map((product) => (
              <ProductCard
                key={product.id}
                product={product}
                lang={lang}
                onAddToCart={onAddToCart}
                onSelectProduct={onSelectProduct}
              />
            ))}
          </div>
        )}
      </section>

      {/* Section 3: Dedicated 3x3 Folder Showcase for Individual Pieces */}
      <section className="bg-[#F3ECE0]/50 border-y border-[#E3D6C2] py-16 sm:py-20">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 space-y-8">
          <div className="flex flex-col sm:flex-row sm:items-end justify-between gap-4 border-b border-[#E3D6C2] pb-5">
            <div className="space-y-1.5 max-w-2xl">
              <p className="text-xs font-semibold text-[#9C6D19]">
                {lang === 'ar' ? 'تشكيلة يومية بالقطعة' : 'Daily Single-Serve Selections'}
              </p>
              <h2 className="font-display text-3xl sm:text-4xl font-bold text-[#241710]">
                {lang === 'ar' ? 'القطع' : 'Individual Pieces'}
              </h2>
              <p className="text-sm sm:text-base text-[#665143] leading-relaxed">
                {lang === 'ar'
                  ? 'كل صنف في مجلد مستقل بصورته الخاصة وسعره المباشر للإضافة السريعة إلى السلة.'
                  : 'All 9 individual selections arranged in dedicated folders with distinct photography and direct pricing.'}
              </p>
            </div>

            <a
              href={`https://wa.me/${STORE_INFO.phones[0].international}`}
              target="_blank"
              rel="noopener noreferrer"
              className="inline-flex items-center gap-1.5 text-sm font-semibold text-[#48663A] hover:text-[#241710] transition-colors whitespace-nowrap shrink-0"
            >
              <MessageCircle className="w-4 h-4" aria-hidden="true" />
              <span>{lang === 'ar' ? 'اطلب القطع عبر واتساب' : 'Order Pieces via WhatsApp'}</span>
            </a>
          </div>

          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            {pieceProducts.map((piece, idx) => {
              const name = lang === 'ar' ? piece.nameAr : piece.nameEn;
              const subtitle = lang === 'ar' ? piece.subtitleAr : piece.subtitleEn;
              const variant = piece.variants[0];
              const isAdded = addedPieceId === piece.id;

              return (
                <article
                  key={piece.id}
                  className="group halabi-card h-full rounded-2xl border border-[#E3D6C2] bg-[#FAF7F2] overflow-hidden flex flex-col"
                >
                  {/* Folder Header Tab */}
                  <div className="px-4 py-2.5 bg-[#EDE3D2]/75 border-b border-[#E3D6C2] flex items-center justify-between gap-2">
                    <div className="flex items-center gap-2 text-xs font-semibold text-[#241710] min-w-0">
                      <FolderOpen className="w-4 h-4 text-[#B88324] shrink-0" aria-hidden="true" />
                      <span className="tabular-nums text-[#9C6D19] shrink-0">0{idx + 1}.</span>
                      <span className="truncate">{name}</span>
                    </div>
                    <button
                      type="button"
                      onClick={() => onSelectProduct(piece)}
                      className="text-xs font-medium text-[#9C6D19] hover:text-[#241710] whitespace-nowrap shrink-0 cursor-pointer"
                    >
                      {lang === 'ar' ? 'عرض' : 'View'}
                    </button>
                  </div>

                  {/* Dedicated Photo */}
                  <button
                    type="button"
                    onClick={() => onSelectProduct(piece)}
                    className="aspect-[4/3] w-full overflow-hidden bg-[#EDE3D2] block cursor-pointer"
                  >
                    <ResilientImage
                      src={piece.image}
                      alt={name}
                      fallbackTitle={name}
                      className="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-[1.03]"
                    />
                  </button>

                  {/* Folder Body & Direct Order CTA */}
                  <div className="p-5 flex-1 flex flex-col justify-between gap-4">
                    <div className="space-y-1.5">
                      <button
                        type="button"
                        onClick={() => onSelectProduct(piece)}
                        className="text-start block w-full cursor-pointer"
                      >
                        <h3 className="font-display text-xl font-bold text-[#241710] group-hover:text-[#9C6D19] transition-colors">
                          {name}
                        </h3>
                      </button>
                      <p className="text-xs text-[#665143] line-clamp-2 leading-relaxed">
                        {subtitle}
                      </p>
                    </div>

                    <div className="mt-auto pt-3.5 border-t border-[#E3D6C2] flex items-center justify-between gap-3">
                      <div>
                        <p className="text-base font-bold text-[#241710] tabular-nums leading-tight">
                          {formatIqd(variant.priceIqd, lang)}
                        </p>
                        <p className="text-[11px] text-[#665143] mt-0.5">
                          {lang === 'ar' ? variant.labelAr : variant.labelEn}
                        </p>
                      </div>

                      <button
                        type="button"
                        onClick={(e) => handleAddPiece(e, piece)}
                        className={`inline-flex items-center gap-1.5 px-4 py-2.5 rounded-lg text-xs font-semibold transition-colors whitespace-nowrap shrink-0 cursor-pointer min-h-[40px] ${
                          isAdded
                            ? 'bg-[#48663A] text-white'
                            : 'bg-[#B88324] hover:bg-[#9C6D19] text-white'
                        }`}
                      >
                        {isAdded ? (
                          <>
                            <Check className="w-3.5 h-3.5" aria-hidden="true" />
                            <span>{t.menu.addedFeedback}</span>
                          </>
                        ) : (
                          <>
                            <Plus className="w-3.5 h-3.5" aria-hidden="true" />
                            <span>{t.menu.addToCart}</span>
                          </>
                        )}
                      </button>
                    </div>
                  </div>
                </article>
              );
            })}
          </div>
        </div>
      </section>

      {/* Section 4: Craftsmanship Story + Adjacent Customer Reviews */}
      <section className="max-w-6xl mx-auto px-4 sm:px-6 space-y-14">
        <div className="rounded-2xl border border-[#E3D6C2] bg-[#F3ECE0]/65 p-6 sm:p-10 grid lg:grid-cols-12 gap-8 lg:gap-10 items-center">
          <div className="lg:col-span-7 space-y-4">
            <p className="text-xs font-semibold text-[#9C6D19]">
              {t.homeSections.storyEyebrow}
            </p>
            <h2 className="font-display text-3xl sm:text-4xl font-bold text-[#241710] leading-tight">
              {t.homeSections.storyHeading}
            </h2>
            <p className="text-sm sm:text-base text-[#3A261B] leading-relaxed">
              {t.homeSections.storyBody}
            </p>
            <div className="pt-2 flex flex-wrap gap-3">
              <button
                type="button"
                onClick={() => onNavigate('about')}
                className="inline-flex items-center gap-2 bg-[#241710] hover:bg-[#3A261B] text-[#FAF7F2] px-5 py-2.5 rounded-xl text-sm font-medium transition-colors cursor-pointer min-h-[44px]"
              >
                <span>{t.homeSections.storyCta}</span>
                <DirectionArrow className="w-4 h-4" aria-hidden="true" />
              </button>
              <button
                type="button"
                onClick={() => onNavigate('offers')}
                className="inline-flex items-center gap-2 border border-[#D9C7AB] bg-[#FAF7F2] hover:bg-white text-[#241710] px-5 py-2.5 rounded-xl text-sm font-medium transition-colors cursor-pointer min-h-[44px]"
              >
                <span>{t.nav.offers}</span>
              </button>
            </div>
          </div>

          <div className="lg:col-span-5 aspect-[4/3] rounded-xl overflow-hidden border border-[#E3D6C2] bg-[#EDE3D2] halabi-media-shadow">
            <ResilientImage
              src="/src/assets/images/product_petit_four_sables_1797446797858.jpg"
              alt={t.homeSections.storyHeading}
              fallbackTitle={t.brandFull}
              className="w-full h-full object-cover"
            />
          </div>
        </div>

        {/* Adjacent Customer Proof */}
        <div className="space-y-6">
          <div className="space-y-1 border-b border-[#E3D6C2] pb-4">
            <h2 className="font-display text-3xl sm:text-4xl font-bold text-[#241710]">
              {t.homeSections.reviewsHeading}
            </h2>
            <p className="text-sm sm:text-base text-[#665143]">{t.homeSections.reviewsSub}</p>
          </div>

          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            {REVIEWS.map((review) => (
              <blockquote
                key={review.id}
                className="halabi-card p-6 rounded-2xl border border-[#E3D6C2] bg-[#FAF7F2] flex flex-col justify-between gap-5"
              >
                <div className="space-y-3">
                  <div className="flex items-center gap-1 text-[#B88324]" aria-label={`${review.rating} / 5`}>
                    {Array.from({ length: review.rating }).map((_, idx) => (
                      <Star key={idx} className="w-4 h-4 fill-current" />
                    ))}
                  </div>
                  <p className="text-sm text-[#3A261B] leading-relaxed">
                    «{lang === 'ar' ? review.quoteAr : review.quoteEn}»
                  </p>
                </div>

                <footer className="pt-3.5 border-t border-[#E3D6C2] space-y-0.5">
                  <p className="text-sm font-semibold text-[#241710]">
                    {lang === 'ar' ? review.nameAr : review.nameEn}
                  </p>
                  <p className="text-xs text-[#665143]">
                    {lang === 'ar' ? review.roleAr : review.roleEn} ·{' '}
                    {lang === 'ar' ? review.orderContextAr : review.orderContextEn}
                  </p>
                </footer>
              </blockquote>
            ))}
          </div>
        </div>
      </section>
    </div>
  );
};

==================== src/pages/MenuPage.tsx ====================
import React, { useMemo, useState } from 'react';
import { Check, LayoutGrid, Plus, Search, TableProperties } from 'lucide-react';
import { Lang, Product, ProductCategory, ProductFlavor, ProductVariant } from '../types';
import { OFFICIAL_PRICE_SHEET, PRODUCTS } from '../data/catalog';
import { formatIqd, UI_COPY } from '../data/translations';
import { ProductCard } from '../components/ProductCard';

interface MenuPageProps {
  lang: Lang;
  onAddToCart: (product: Product, variant: ProductVariant, flavor?: ProductFlavor) => void;
  onSelectProduct: (product: Product) => void;
}

type SortOption = 'default' | 'low' | 'high';
type ViewMode = 'cards' | 'table';

export const MenuPage: React.FC<MenuPageProps> = ({
  lang,
  onAddToCart,
  onSelectProduct,
}) => {
  const [category, setCategory] = useState<ProductCategory>('all');
  const [searchQuery, setSearchQuery] = useState('');
  const [sortBy, setSortBy] = useState<SortOption>('default');
  const [viewMode, setViewMode] = useState<ViewMode>('cards');
  const [addedCellKey, setAddedCellKey] = useState<string | null>(null);
  const t = UI_COPY[lang];

  const categories: { id: ProductCategory; label: string }[] = [
    { id: 'all', label: t.menu.categories.all },
    { id: 'petit-four', label: t.menu.categories['petit-four'] },
    { id: 'sables', label: t.menu.categories.sables },
    { id: 'sweets', label: t.menu.categories.sweets },
    { id: 'cakes', label: t.menu.categories.cakes },
    { id: 'pieces', label: t.menu.categories.pieces },
  ];

  const filteredProducts = useMemo(() => {
    const q = searchQuery.trim().toLowerCase();
    const list = PRODUCTS.filter((p) => {
      if (category !== 'all' && p.category !== category) return false;
      if (!q) return true;
      const flavorMatch = p.flavors?.some(
        (fl) => fl.labelAr.toLowerCase().includes(q) || fl.labelEn.toLowerCase().includes(q)
      );
      return (
        flavorMatch ||
        p.nameAr.toLowerCase().includes(q) ||
        p.nameEn.toLowerCase().includes(q) ||
        p.subtitleAr.toLowerCase().includes(q) ||
        p.subtitleEn.toLowerCase().includes(q) ||
        p.ingredientsAr.toLowerCase().includes(q)
      );
    });

    if (sortBy === 'low') {
      return [...list].sort((a, b) => a.variants[0].priceIqd - b.variants[0].priceIqd);
    }
    if (sortBy === 'high') {
      return [...list].sort((a, b) => b.variants[0].priceIqd - a.variants[0].priceIqd);
    }
    return list;
  }, [category, searchQuery, sortBy]);

  const handleQuickTableAdd = (
    cellKey: string,
    groupProductId: string,
    rowId: string,
    flavorId: string | undefined,
    rowNameAr: string,
    rowNameEn: string,
    priceEntry: { variantId: string; labelAr: string; labelEn: string; priceIqd: number }
  ) => {
    const baseProduct =
      PRODUCTS.find((p) => p.id === rowId) ||
      PRODUCTS.find((p) => p.id === groupProductId) ||
      PRODUCTS[0];
    const cleanAr = rowNameAr.replace(/^\d+\.\s*/, '');
    const cleanEn = rowNameEn.replace(/^\d+\.\s*/, '');

    const flavor: ProductFlavor | undefined = flavorId
      ? { id: flavorId, labelAr: cleanAr, labelEn: cleanEn }
      : undefined;

    const variant: ProductVariant = {
      id: priceEntry.variantId,
      labelAr: priceEntry.labelAr,
      labelEn: priceEntry.labelEn,
      priceIqd: priceEntry.priceIqd,
    };

    onAddToCart(
      {
        ...baseProduct,
        nameAr: baseProduct.flavors ? baseProduct.nameAr : cleanAr,
        nameEn: baseProduct.flavors ? baseProduct.nameEn : cleanEn,
      },
      variant,
      flavor
    );
    setAddedCellKey(cellKey);
    window.setTimeout(() => setAddedCellKey(null), 1100);
  };

  return (
    <section className="max-w-6xl mx-auto px-4 sm:px-6 pt-8 sm:pt-12 space-y-8">
      <div className="flex flex-col md:flex-row md:items-end justify-between gap-4 border-b border-[#E3D6C2] pb-6">
        <div className="space-y-2">
          <h1 className="font-display text-3xl sm:text-5xl font-bold text-[#241710]">
            {t.menu.heading}
          </h1>
          <p className="text-sm sm:text-base text-[#665143] max-w-2xl leading-relaxed">
            {t.menu.subheading}
          </p>
        </div>

        {/* Cards vs Full Price Table Toggle */}
        <div className="inline-flex items-center gap-1 p-1 bg-[#F3ECE0] border border-[#E3D6C2] rounded-xl w-fit shrink-0">
          <button
            type="button"
            onClick={() => setViewMode('cards')}
            className={`inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-medium transition-colors whitespace-nowrap cursor-pointer ${
              viewMode === 'cards'
                ? 'bg-[#241710] text-[#FAF7F2]'
                : 'text-[#665143] hover:text-[#241710]'
            }`}
          >
            <LayoutGrid className="w-3.5 h-3.5" aria-hidden="true" />
            <span>{t.menu.viewCards}</span>
          </button>
          <button
            type="button"
            onClick={() => setViewMode('table')}
            className={`inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg text-xs font-medium transition-colors whitespace-nowrap cursor-pointer ${
              viewMode === 'table'
                ? 'bg-[#241710] text-[#FAF7F2]'
                : 'text-[#665143] hover:text-[#241710]'
            }`}
          >
            <TableProperties className="w-3.5 h-3.5" aria-hidden="true" />
            <span>{t.menu.viewTable}</span>
          </button>
        </div>
      </div>

      {viewMode === 'cards' ? (
        <>
          {/* Filter & Search Toolbar */}
          <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            {/* Segmented Category Tabs */}
            <div className="flex flex-wrap items-center gap-1.5 p-1 bg-[#F3ECE0] border border-[#E3D6C2] rounded-xl w-fit">
              {categories.map((cat) => {
                const active = category === cat.id;
                return (
                  <button
                    key={cat.id}
                    type="button"
                    onClick={() => setCategory(cat.id)}
                    className={`px-3 py-2 text-xs sm:text-sm font-medium rounded-lg transition-colors whitespace-nowrap shrink-0 cursor-pointer ${
                      active
                        ? 'bg-[#241710] text-[#FAF7F2]'
                        : 'text-[#665143] hover:text-[#241710]'
                    }`}
                  >
                    {cat.label}
                  </button>
                );
              })}
            </div>

            <div className="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
              {/* Search Input */}
              <div className="relative min-w-[240px]">
                <Search
                  className="w-4 h-4 text-[#665143] absolute top-1/2 -translate-y-1/2 start-3 pointer-events-none"
                  aria-hidden="true"
                />
                <input
                  type="search"
                  value={searchQuery}
                  onChange={(e) => setSearchQuery(e.target.value)}
                  placeholder={t.menu.searchPlaceholder}
                  className="w-full ps-9 pe-3 py-2 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] placeholder:text-[#665143]/70 focus:outline-none focus:border-[#B88324] min-h-[40px]"
                />
              </div>

              {/* Sort Select */}
              <div className="flex items-center gap-2">
                <label htmlFor="menu-sort" className="text-xs text-[#665143] whitespace-nowrap">
                  {t.menu.sortLabel}
                </label>
                <select
                  id="menu-sort"
                  value={sortBy}
                  onChange={(e) => setSortBy(e.target.value as SortOption)}
                  className="px-3 py-2 text-sm bg-white border border-[#E3D6C2] rounded-lg text-[#241710] focus:outline-none focus:border-[#B88324] min-h-[40px]"
                >
                  <option value="default">{t.menu.sortDefault}</option>
                  <option value="low">{t.menu.sortLow}</option>
                  <option value="high">{t.menu.sortHigh}</option>
                </select>
              </div>
            </div>
          </div>

          {/* Product Grid or Empty State */}
          {filteredProducts.length === 0 ? (
            <div className="py-16 px-4 text-center border border-[#E3D6C2] rounded-2xl bg-[#F3ECE0]/40 space-y-3">
              <h2 className="text-lg font-semibold text-[#241710]">{t.menu.emptyTitle}</h2>
              <p className="text-sm text-[#665143]">{t.menu.emptyDesc}</p>
              <button
                type="button"
                onClick={() => {
                  setCategory('all');
                  setSearchQuery('');
                  setSortBy('default');
                }}
                className="inline-flex items-center justify-center bg-[#241710] text-[#FAF7F2] px-5 py-2.5 rounded-lg text-xs font-semibold hover:bg-[#3A261B] cursor-pointer"
              >
                {t.menu.resetFilters}
              </button>
            </div>
          ) : (
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
              {filteredProducts.map((product) => (
                <ProductCard
                  key={product.id}
                  product={product}
                  lang={lang}
                  onAddToCart={onAddToCart}
                  onSelectProduct={onSelectProduct}
                />
              ))}
            </div>
          )}
        </>
      ) : (
        /* Full Official Price Table View */
        <div className="space-y-8">
          {OFFICIAL_PRICE_SHEET.map((group) => (
            <div
              key={group.id}
              className="halabi-card rounded-2xl border border-[#E3D6C2] bg-[#FAF7F2] overflow-hidden"
            >
              <div className="px-6 py-5 bg-[#F3ECE0]/85 border-b border-[#E3D6C2] space-y-1">
                <h2 className="font-display text-2xl sm:text-3xl font-bold text-[#241710]">
                  {lang === 'ar' ? group.titleAr : group.titleEn}
                </h2>
                <p className="text-xs sm:text-sm text-[#665143]">
                  {lang === 'ar' ? group.subtitleAr : group.subtitleEn}
                </p>
              </div>

              <div className="overflow-x-auto">
                <table className="w-full text-sm text-start border-collapse">
                  {group.mode === 'matrix' && group.headersAr && group.headersEn && (
                    <thead>
                      <tr className="border-b border-[#E3D6C2] bg-[#F8F3EA] text-xs font-semibold text-[#5C473A]">
                        {(lang === 'ar' ? group.headersAr : group.headersEn).map((h) => (
                          <th key={h} className="py-3.5 px-4 text-start whitespace-nowrap">
                            {h}
                          </th>
                        ))}
                      </tr>
                    </thead>
                  )}
                  <tbody className="divide-y divide-[#E3D6C2]">
                    {group.rows.map((row, rowIdx) => (
                      <tr
                        key={row.id}
                        className={`${rowIdx % 2 === 1 ? 'bg-[#F3ECE0]/25' : 'bg-transparent'} hover:bg-[#F3ECE0]/55 transition-colors`}
                      >
                        <td className="py-3 px-4 font-semibold text-[#241710] whitespace-nowrap">
                          {lang === 'ar' ? row.nameAr : row.nameEn}
                        </td>
                        {row.prices.map((priceEntry) => {
                          const cellKey = `${group.id}_${row.id}_${priceEntry.variantId}`;
                          const isAdded = addedCellKey === cellKey;
                          return (
                            <td key={priceEntry.variantId} className="py-2.5 px-4 whitespace-nowrap">
                              <button
                                type="button"
                                onClick={() =>
                                  handleQuickTableAdd(
                                    cellKey,
                                    group.productId,
                                    row.id,
                                    row.flavorId,
                                    row.nameAr,
                                    row.nameEn,
                                    priceEntry
                                  )
                                }
                                className={`inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg border text-xs font-semibold tabular-nums transition-colors cursor-pointer ${
                                  isAdded
                                    ? 'bg-[#48663A] text-white border-[#48663A]'
                                    : 'bg-white hover:bg-[#F3ECE0] text-[#241710] border-[#E3D6C2] hover:border-[#B88324]'
                                }`}
                              >
                                {isAdded ? (
                                  <Check className="w-3.5 h-3.5" aria-hidden="true" />
                                ) : (
                                  <Plus className="w-3.5 h-3.5 text-[#B88324]" aria-hidden="true" />
                                )}
                                <span>{formatIqd(priceEntry.priceIqd, lang)}</span>
                              </button>
                            </td>
                          );
                        })}
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>
          ))}
        </div>
      )}

      <p className="text-xs text-[#665143] border-t border-[#E3D6C2] pt-4">
        {t.menu.catalogNote}
      </p>
    </section>
  );
};

==================== src/pages/OffersPage.tsx ====================
import React, { useState } from 'react';
import { Check, Plus } from 'lucide-react';
import { Lang, OfferItem, PageRoute } from '../types';
import { OFFERS } from '../data/catalog';
import { formatIqd, UI_COPY } from '../data/translations';
import { ResilientImage } from '../components/ResilientImage';

interface OffersPageProps {
  lang: Lang;
  onAddOfferToCart: (offer: OfferItem) => void;
  onNavigate: (page: PageRoute) => void;
}

export const OffersPage: React.FC<OffersPageProps> = ({
  lang,
  onAddOfferToCart,
  onNavigate,
}) => {
  const [addedId, setAddedId] = useState<string | null>(null);
  const t = UI_COPY[lang];

  const handleOrderOffer = (offer: OfferItem) => {
    onAddOfferToCart(offer);
    setAddedId(offer.id);
    window.setTimeout(() => setAddedId(null), 1200);
  };

  return (
    <section className="max-w-6xl mx-auto px-4 sm:px-6 pt-8 sm:pt-12 space-y-12">
      <div className="space-y-2 border-b border-[#E3D6C2] pb-6">
        <h1 className="font-display text-3xl sm:text-5xl font-bold text-[#241710]">
          {t.offers.heading}
        </h1>
        <p className="text-sm sm:text-base text-[#665143] max-w-2xl leading-relaxed">
          {t.offers.subheading}
        </p>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        {OFFERS.map((offer) => {
          const title = lang === 'ar' ? offer.titleAr : offer.titleEn;
          const subtitle = lang === 'ar' ? offer.subtitleAr : offer.subtitleEn;
          const audience = lang === 'ar' ? offer.audienceAr : offer.audienceEn;
          const includes = lang === 'ar' ? offer.includesAr : offer.includesEn;
          const savings = offer.originalPriceIqd - offer.offerPriceIqd;
          const isAdded = addedId === offer.id;

          return (
            <article
              key={offer.id}
              className="group halabi-card border border-[#E3D6C2] bg-[#FAF7F2] rounded-2xl overflow-hidden flex flex-col justify-between"
            >
              <div>
                <div className="aspect-[4/3] bg-[#EDE3D2] overflow-hidden">
                  <ResilientImage
                    src={offer.image}
                    alt={title}
                    fallbackTitle={title}
                    className="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-[1.03]"
                  />
                </div>

                <div className="p-6 space-y-4">
                  <div className="text-xs text-[#9C6D19] font-medium flex items-center gap-2">
                    <span>{audience}</span>
                    <span aria-hidden="true">·</span>
                    <span className="tabular-nums">
                      {t.offers.saveLabel} {formatIqd(savings, lang)}
                    </span>
                  </div>

                  <div className="space-y-1.5">
                    <h2 className="font-display text-2xl font-bold text-[#241710]">
                      {title}
                    </h2>
                    <p className="text-sm text-[#665143] leading-relaxed">{subtitle}</p>
                  </div>

                  <div className="pt-3 border-t border-[#E3D6C2] space-y-2">
                    <p className="text-xs font-semibold text-[#241710]">
                      {t.offers.includesLabel}
                    </p>
                    <ul className="space-y-1.5 text-sm text-[#3A261B]">
                      {includes.map((line) => (
                        <li key={line} className="flex items-start gap-2">
                          <span className="text-[#B88324] font-bold" aria-hidden="true">
                            ·
                          </span>
                          <span>{line}</span>
                        </li>
                      ))}
                    </ul>
                  </div>
                </div>
              </div>

              <div className="p-6 pt-4 border-t border-[#E3D6C2] bg-[#F3ECE0]/50 flex items-center justify-between gap-4">
                <div>
                  <p className="text-xs text-[#665143] line-through tabular-nums">
                    {formatIqd(offer.originalPriceIqd, lang)}
                  </p>
                  <p className="text-lg font-bold text-[#241710] tabular-nums">
                    {formatIqd(offer.offerPriceIqd, lang)}
                  </p>
                </div>

                <button
                  type="button"
                  onClick={() => handleOrderOffer(offer)}
                  className={`inline-flex items-center gap-1.5 px-4 py-2.5 rounded-lg text-xs font-semibold transition-colors whitespace-nowrap shrink-0 cursor-pointer min-h-[42px] ${
                    isAdded
                      ? 'bg-[#48663A] text-white'
                      : 'bg-[#B88324] hover:bg-[#9C6D19] text-white'
                  }`}
                >
                  {isAdded ? (
                    <>
                      <Check className="w-4 h-4" />
                      <span>{t.menu.addedFeedback}</span>
                    </>
                  ) : (
                    <>
                      <Plus className="w-4 h-4" />
                      <span>{t.offers.orderOffer}</span>
                    </>
                  )}
                </button>
              </div>
            </article>
          );
        })}
      </div>

      {/* Custom Event & Corporate Callout */}
      <div className="rounded-2xl border border-[#E3D6C2] bg-[#241710] text-[#FAF7F2] p-6 sm:p-10 flex flex-col md:flex-row md:items-center justify-between gap-6">
        <div className="space-y-2 max-w-xl">
          <h2 className="font-display text-2xl sm:text-3xl font-bold text-[#FAF7F2]">
            {t.offers.customTitle}
          </h2>
          <p className="text-sm text-[#CBBBA6] leading-relaxed">{t.offers.customDesc}</p>
        </div>

        <button
          type="button"
          onClick={() => onNavigate('contact')}
          className="bg-[#B88324] hover:bg-[#9C6D19] text-white px-6 py-3 rounded-lg text-sm font-semibold transition-colors whitespace-nowrap shrink-0 cursor-pointer min-h-[44px]"
        >
          {t.offers.customCta}
        </button>
      </div>
    </section>
  );
};

==================== src/App.tsx ====================
/**
 * @license
 * SPDX-License-Identifier: Apache-2.0
 */

import { useEffect, useState } from 'react';
import { CartItem, Lang, OfferItem, PageRoute, Product, ProductFlavor, ProductVariant } from './types';
import { UI_COPY } from './data/translations';
import { Header } from './components/Header';
import { Footer } from './components/Footer';
import { CartDrawer } from './components/CartDrawer';
import { ProductDetailModal } from './components/ProductDetailModal';
import { PhoneActionModal, SelectedPhone } from './components/PhoneActionModal';
import { HomePage } from './pages/HomePage';
import { MenuPage } from './pages/MenuPage';
import { OffersPage } from './pages/OffersPage';
import { AboutGalleryPage } from './pages/AboutGalleryPage';
import { ContactPage } from './pages/ContactPage';

const STORAGE_CART_KEY = 'al_halabi_cart_v1';
const STORAGE_LANG_KEY = 'al_halabi_lang_v1';

export default function App() {
  const [lang, setLang] = useState<Lang>(() => {
    try {
      const saved = localStorage.getItem(STORAGE_LANG_KEY);
      return saved === 'en' ? 'en' : 'ar';
    } catch {
      return 'ar';
    }
  });

  const [activePage, setActivePage] = useState<PageRoute>('home');
  const [cartItems, setCartItems] = useState<CartItem[]>(() => {
    try {
      const raw = localStorage.getItem(STORAGE_CART_KEY);
      if (!raw) return [];
      const parsed = JSON.parse(raw);
      if (!Array.isArray(parsed)) return [];
      // Keep only well-formed items so stale/corrupted storage can't crash the cart
      return parsed.filter(
        (item) =>
          item &&
          typeof item.key === 'string' &&
          typeof item.priceIqd === 'number' &&
          typeof item.quantity === 'number' &&
          item.quantity > 0
      );
    } catch {
      return [];
    }
  });

  const [cartOpen, setCartOpen] = useState(false);
  const [selectedProduct, setSelectedProduct] = useState<Product | null>(null);
  const [selectedPhone, setSelectedPhone] = useState<SelectedPhone | null>(null);

  useEffect(() => {
    document.documentElement.lang = lang;
    document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
    document.title =
      lang === 'ar'
        ? 'حلويات ومعجنات الحلبي | بابل - الهاشمية'
        : 'Al-Halabi Sweets & Pastries | Babylon - Al-Hashimiya';
    try {
      localStorage.setItem(STORAGE_LANG_KEY, lang);
    } catch {
      // ignore storage errors
    }
  }, [lang]);

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_CART_KEY, JSON.stringify(cartItems));
    } catch {
      // ignore storage errors
    }
  }, [cartItems]);

  const handleToggleLang = () => {
    setLang((prev) => (prev === 'ar' ? 'en' : 'ar'));
  };

  const handleNavigate = (page: PageRoute) => {
    setActivePage(page);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  const handleAddToCart = (
    product: Product,
    variant: ProductVariant,
    flavor?: ProductFlavor
  ) => {
    const key = `${product.id}__${flavor ? flavor.id : 'std'}__${variant.id}`;
    const variantLabelAr = flavor
      ? `${flavor.labelAr} · ${variant.labelAr}`
      : variant.labelAr;
    const variantLabelEn = flavor
      ? `${flavor.labelEn} · ${variant.labelEn}`
      : variant.labelEn;

    setCartItems((prev) => {
      const existing = prev.find((item) => item.key === key);
      if (existing) {
        return prev.map((item) =>
          item.key === key ? { ...item, quantity: item.quantity + 1 } : item
        );
      }
      return [
        ...prev,
        {
          key,
          productId: product.id,
          flavorId: flavor?.id,
          variantId: variant.id,
          nameAr: product.nameAr,
          nameEn: product.nameEn,
          variantLabelAr,
          variantLabelEn,
          priceIqd: variant.priceIqd,
          image: product.image,
          quantity: 1,
        },
      ];
    });
  };

  const handleAddOfferToCart = (offer: OfferItem) => {
    const key = `offer__${offer.id}`;
    setCartItems((prev) => {
      const existing = prev.find((item) => item.key === key);
      if (existing) {
        return prev.map((item) =>
          item.key === key ? { ...item, quantity: item.quantity + 1 } : item
        );
      }
      return [
        ...prev,
        {
          key,
          productId: offer.id,
          variantId: 'bundle',
          nameAr: offer.titleAr,
          nameEn: offer.titleEn,
          variantLabelAr: UI_COPY.ar.nav.offers,
          variantLabelEn: UI_COPY.en.nav.offers,
          priceIqd: offer.offerPriceIqd,
          image: offer.image,
          quantity: 1,
        },
      ];
    });
  };

  const handleUpdateQty = (key: string, delta: number) => {
    setCartItems((prev) =>
      prev
        .map((item) =>
          item.key === key ? { ...item, quantity: item.quantity + delta } : item
        )
        .filter((item) => item.quantity > 0)
    );
  };

  const handleRemoveItem = (key: string) => {
    setCartItems((prev) => prev.filter((item) => item.key !== key));
  };

  const handleClearCart = () => {
    setCartItems([]);
  };

  const totalCartCount = cartItems.reduce((sum, item) => sum + item.quantity, 0);

  return (
    <div className="min-h-screen flex flex-col bg-[#FAF7F2] text-[#241710]">
      <Header
        lang={lang}
        onToggleLang={handleToggleLang}
        activePage={activePage}
        onNavigate={handleNavigate}
        cartCount={totalCartCount}
        onOpenCart={() => setCartOpen(true)}
      />

      <main className="flex-1">
        {activePage === 'home' && (
          <HomePage
            lang={lang}
            onNavigate={handleNavigate}
            onAddToCart={handleAddToCart}
            onSelectProduct={setSelectedProduct}
          />
        )}
        {activePage === 'menu' && (
          <MenuPage
            lang={lang}
            onAddToCart={handleAddToCart}
            onSelectProduct={setSelectedProduct}
          />
        )}
        {activePage === 'offers' && (
          <OffersPage
            lang={lang}
            onAddOfferToCart={handleAddOfferToCart}
            onNavigate={handleNavigate}
          />
        )}
        {activePage === 'about' && <AboutGalleryPage lang={lang} />}
        {activePage === 'contact' && (
          <ContactPage lang={lang} onSelectPhone={setSelectedPhone} />
        )}
      </main>

      <Footer
        lang={lang}
        onNavigate={handleNavigate}
        onToggleLang={handleToggleLang}
        onSelectPhone={setSelectedPhone}
      />

      <ProductDetailModal
        product={selectedProduct}
        lang={lang}
        onClose={() => setSelectedProduct(null)}
        onAddToCart={handleAddToCart}
      />

      <CartDrawer
        isOpen={cartOpen}
        onClose={() => setCartOpen(false)}
        lang={lang}
        items={cartItems}
        onUpdateQty={handleUpdateQty}
        onRemoveItem={handleRemoveItem}
        onClearCart={handleClearCart}
        onBrowseMenu={() => handleNavigate('menu')}
      />

      <PhoneActionModal
        phone={selectedPhone}
        lang={lang}
        onClose={() => setSelectedPhone(null)}
      />
    </div>
  );
}
