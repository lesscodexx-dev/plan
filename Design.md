# Design Document: Hilal Technologic Website

## Overview

Hilal Technologic Website adalah platform full-stack yang mengintegrasikan tiga model bisnis: Agency/Software House, Tech Blog, dan Digital Product Store. Platform ini dibangun menggunakan Next.js 15 dengan App Router untuk frontend, Payload CMS 3.0 untuk backend dan content management, PostgreSQL 16 untuk database, dan di-deploy ke VPS dengan infrastructure yang reliable.

**Arsitektur Utama:**
- **Frontend**: Next.js 15 (App Router, React 19) dengan TypeScript, TailwindCSS 4, shadcn/ui
- **Backend/CMS**: Payload CMS 3.0 dengan built-in authentication dan admin panel
- **Database**: PostgreSQL 16 dengan Drizzle ORM
- **Payment**: Midtrans/Xendit (automatic) dan Manual Transfer dengan approval system
- **Email**: Zoho Mail SMTP dengan React Email templates dan Nodemailer
- **Storage**: Local VPS untuk digital products, Cloudflare R2 untuk media assets
- **Deployment**: VPS dengan Nginx, PM2, SSL via Certbot, CI/CD via GitHub Actions

**User Flow:**
1. Visitor datang dari Google search (organic traffic via blog)
2. Membaca blog post yang relevan
3. Melihat internal links ke products atau services
4. Membeli digital product ATAU menghubungi agency untuk hire
5. Untuk pembelian: checkout → payment → download product
6. Untuk agency: contact form → WhatsApp/Email → project discussion

## Architecture

### High-Level Architecture

[![](https://mermaid.ink/img/pako:eNqNVG1vmzAQ_iuWP21aQkM6SIqmSjRto0khYqHappJ9cMKVeAMc2aYNi_rfdxi60qTTigQcz_m5597Enq5FAtSjqWTbDbm5WBYEL1WuGmBJJxmHQpMZq0AuaeOurwspHhTI-Busnuwfz95ArHgGcfM68EORNMax1uX8WGhyHU8yUSZ3GZNAFsNPK3lyHkDCGfGVAq3-G9bfbjO-ZpqLoglP-uRrGHVF5ikvdrF5mvgLuAepgIRS7CrygUTRrFPdHHY6rh_WT0Vsh6CAYUXRAs_64WeyEKUG1aGErMoES-L2TSZBZCh-kvMCvQVk3dPBMMa7ll-DUiRgBUvf0MBLptm_Sgyn8btQKJ1KiL7MiO0a_ZqxYgred9SvcWYqnok1y4xNIi0k6jcEnnKNDkwtKddv6P7VToMskBGBvOdYzoukWJXjesUBT7RkhTr5joG4Nkqtj0yZhgdWdRK8yhnP4luxEdgZjpGDm9BQjONJqEOY-vFUiBRL8TGTSvO1Ih9fz7zdVdLvnzdb0cDtJh-gxmxA3IYWQ8tA7agP0ekBYLp9gE2uG-BpW14ltv05QE0LjkuZ-t0i693qW7nZKmW9SP_I1eZAe_iP4An17limoEdzkKiE33RfE5dUbyCHJfXQTJj8VU_5EUlbVtwKkVNPyxJpUpTp5m-QcpvgcC85w2V5PoITATkRZaGpZw9sE4N6e7qjnmtbrjt2XGc0Gg_OToduj1bUc4bW2enIscejgT0-dQbuY4_-NqIDazxyHv8A0wN8NQ?type=png)](https://mermaid.live/edit#pako:eNqNVG1vmzAQ_iuWP21aQkM6SIqmSjRto0khYqHappJ9cMKVeAMc2aYNi_rfdxi60qTTigQcz_m5597Enq5FAtSjqWTbDbm5WBYEL1WuGmBJJxmHQpMZq0AuaeOurwspHhTI-Busnuwfz95ArHgGcfM68EORNMax1uX8WGhyHU8yUSZ3GZNAFsNPK3lyHkDCGfGVAq3-G9bfbjO-ZpqLoglP-uRrGHVF5ikvdrF5mvgLuAepgIRS7CrygUTRrFPdHHY6rh_WT0Vsh6CAYUXRAs_64WeyEKUG1aGErMoES-L2TSZBZCh-kvMCvQVk3dPBMMa7ll-DUiRgBUvf0MBLptm_Sgyn8btQKJ1KiL7MiO0a_ZqxYgred9SvcWYqnok1y4xNIi0k6jcEnnKNDkwtKddv6P7VToMskBGBvOdYzoukWJXjesUBT7RkhTr5joG4Nkqtj0yZhgdWdRK8yhnP4luxEdgZjpGDm9BQjONJqEOY-vFUiBRL8TGTSvO1Ih9fz7zdVdLvnzdb0cDtJh-gxmxA3IYWQ8tA7agP0ekBYLp9gE2uG-BpW14ltv05QE0LjkuZ-t0i693qW7nZKmW9SP_I1eZAe_iP4An17limoEdzkKiE33RfE5dUbyCHJfXQTJj8VU_5EUlbVtwKkVNPyxJpUpTp5m-QcpvgcC85w2V5PoITATkRZaGpZw9sE4N6e7qjnmtbrjt2XGc0Gg_OToduj1bUc4bW2enIscejgT0-dQbuY4_-NqIDazxyHv8A0wN8NQ)

### Application Structure

```
hilal-technologic/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── (frontend)/               # Public-facing pages
│   │   │   ├── layout.tsx            # Root layout dengan header/footer
│   │   │   ├── page.tsx              # Homepage
│   │   │   ├── services/
│   │   │   │   ├── page.tsx          # Services listing
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx      # Individual service page
│   │   │   ├── portfolio/
│   │   │   │   ├── page.tsx          # Portfolio listing
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx      # Case study detail
│   │   │   ├── blog/
│   │   │   │   ├── page.tsx          # Blog listing
│   │   │   │   ├── [category]/
│   │   │   │   │   └── page.tsx      # Category listing
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx      # Blog post detail
│   │   │   ├── products/
│   │   │   │   ├── page.tsx          # Product listing
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx      # Product detail
│   │   │   ├── cart/
│   │   │   │   └── page.tsx          # Shopping cart
│   │   │   ├── checkout/
│   │   │   │   └── page.tsx          # Checkout flow
│   │   │   ├── account/
│   │   │   │   ├── orders/
│   │   │   │   │   └── page.tsx      # Order history
│   │   │   │   └── profile/
│   │   │   │       └── page.tsx      # Customer profile
│   │   │   ├── about/
│   │   │   │   └── page.tsx          # About & contact
│   │   │   └── search/
│   │   │       └── page.tsx          # Global search
│   │   ├── (payload)/
│   │   │   └── admin/                # Payload admin panel
│   │   │       └── [[...segments]]/
│   │   │           └── page.tsx
│   │   └── api/
│   │       ├── payment/
│   │       │   ├── webhook/          # Payment gateway webhooks
│   │       │   └── manual/           # Manual payment processing
│   │       ├── download/
│   │       │   └── [token]/          # Secure download endpoint
│   │       ├── email/                # Email sending endpoints
│   │       └── search/               # Search API
│   ├── payload/
│   │   ├── collections/              # Payload collections
│   │   │   ├── Users.ts
│   │   │   ├── Posts.ts
│   │   │   ├── Products.ts
│   │   │   ├── Orders.ts
│   │   │   ├── PaymentProofs.ts
│   │   │   ├── Projects.ts
│   │   │   ├── Services.ts
│   │   │   ├── Testimonials.ts
│   │   │   ├── DownloadTokens.ts
│   │   │   └── Media.ts
│   │   ├── access/                   # Access control functions
│   │   │   ├── isAdmin.ts
│   │   │   ├── isAdminOrSelf.ts
│   │   │   └── isLoggedIn.ts
│   │   ├── hooks/                    # Payload hooks
│   │   │   ├── generateInvoice.ts
│   │   │   ├── sendOrderEmail.ts
│   │   │   └── createDownloadToken.ts
│   │   └── payload.config.ts         # Payload configuration
│   ├── components/
│   │   ├── ui/                       # shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── form.tsx
│   │   │   ├── input.tsx
│   │   │   └── ...
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Navigation.tsx
│   │   │   └── MobileMenu.tsx
│   │   ├── sections/                 # Homepage sections
│   │   │   ├── Hero.tsx
│   │   │   ├── Services.tsx
│   │   │   ├── FeaturedProducts.tsx
│   │   │   ├── LatestPosts.tsx
│   │   │   └── Testimonials.tsx
│   │   ├── products/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductGrid.tsx
│   │   │   ├── ProductFilter.tsx
│   │   │   └── AddToCartButton.tsx
│   │   ├── blog/
│   │   │   ├── PostCard.tsx
│   │   │   ├── PostContent.tsx
│   │   │   ├── CodeBlock.tsx
│   │   │   └── TableOfContents.tsx
│   │   ├── cart/
│   │   │   ├── CartItem.tsx
│   │   │   ├── CartSummary.tsx
│   │   │   └── CartProvider.tsx
│   │   ├── checkout/
│   │   │   ├── CheckoutForm.tsx
│   │   │   ├── PaymentMethodSelector.tsx
│   │   │   └── OrderSummary.tsx
│   │   └── forms/
│   │       ├── ContactForm.tsx
│   │       └── PaymentProofUpload.tsx
│   ├── lib/
│   │   ├── email/
│   │   │   ├── sender.ts             # Email sending logic
│   │   │   ├── templates/            # Email template functions
│   │   │   │   ├── orderConfirmation.tsx
│   │   │   │   ├── paymentPending.tsx
│   │   │   │   ├── paymentApproved.tsx
│   │   │   │   ├── paymentRejected.tsx
│   │   │   │   ├── invoice.tsx
│   │   │   │   ├── downloadLink.tsx
│   │   │   │   └── contactNotification.tsx
│   │   │   └── config.ts
│   │   ├── payment/
│   │   │   ├── midtrans.ts           # Midtrans integration
│   │   │   ├── xendit.ts             # Xendit integration
│   │   │   ├── webhook-handler.ts
│   │   │   └── manual-transfer.ts
│   │   ├── download/
│   │   │   ├── token-generator.ts
│   │   │   ├── token-validator.ts
│   │   │   └── file-server.ts
│   │   ├── invoice/
│   │   │   ├── generator.ts          # PDF invoice generation
│   │   │   └── template.tsx
│   │   ├── storage/
│   │   │   ├── cloudflare-r2.ts      # R2 client
│   │   │   └── local-storage.ts      # Local file operations
│   │   ├── seo/
│   │   │   ├── metadata.ts           # Metadata generators
│   │   │   └── structured-data.ts    # JSON-LD generators
│   │   ├── validation/
│   │   │   └── schemas.ts            # Zod validation schemas
│   │   └── utils.ts                  # Utility functions
│   └── styles/
│       └── globals.css               # Global styles
├── emails/                           # React Email templates
│   ├── order-confirmation.tsx
│   ├── payment-pending.tsx
│   ├── payment-approved.tsx
│   ├── payment-rejected.tsx
│   ├── invoice.tsx
│   ├── download-link.tsx
│   └── contact-notification.tsx
├── public/
│   ├── products/                     # Digital product files (secured)
│   └── assets/                       # Static assets
├── .env.local                        # Environment variables
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

### Routing Strategy

**Frontend Routes (Public):**
- `/` - Homepage
- `/services` - Services listing
- `/services/[slug]` - Individual service page
- `/portfolio` - Portfolio listing
- `/portfolio/[slug]` - Case study detail
- `/blog` - Blog listing
- `/blog/[category]` - Category listing
- `/blog/[slug]` - Blog post detail
- `/products` - Product listing
- `/products/[slug]` - Product detail
- `/cart` - Shopping cart
- `/checkout` - Checkout flow
- `/account/orders` - Order history (protected)
- `/account/profile` - Customer profile (protected)
- `/about` - About & contact
- `/search` - Global search

**Admin Routes (Protected):**
- `/admin` - Payload CMS admin panel

**API Routes:**
- `/api/payment/webhook` - Payment gateway webhooks
- `/api/payment/manual/upload` - Upload payment proof
- `/api/payment/manual/approve` - Approve manual payment
- `/api/payment/manual/reject` - Reject manual payment
- `/api/download/[token]` - Secure download endpoint
- `/api/email/send` - Send email
- `/api/search` - Search API

## Components and Interfaces

### Core Data Types

```typescript
// User Types
interface User {
  id: string;
  email: string;
  name: string;
  phone?: string;
  role: 'admin' | 'customer';
  createdAt: Date;
  updatedAt: Date;
}

// Blog Post Types
interface BlogPost {
  id: string;
  title: string;
  slug: string;
  content: string; // Rich text content
  excerpt: string;
  featuredImage: Media;
  category: BlogCategory;
  author: User;
  tags: string[];
  metaTitle?: string;
  metaDescription?: string;
  publishedAt?: Date;
  status: 'draft' | 'published';
  createdAt: Date;
  updatedAt: Date;
}

type BlogCategory = 
  | 'web-development'
  | 'backend-api'
  | 'devops-vps'
  | 'product-saas'
  | 'tutorial-tips';

// Product Types
interface Product {
  id: string;
  name: string;
  slug: string;
  description: string;
  fullDescription: string; // Rich text
  category: ProductCategory;
  price: number;
  licenseTypes: LicenseType[];
  previewImages: Media[];
  demoUrl?: string;
  techStack: string[];
  features: string[];
  files: ProductFile[];
  status: 'active' | 'inactive';
  createdAt: Date;
  updatedAt: Date;
}

type ProductCategory = 
  | 'website-themes'
  | 'admin-templates'
  | 'ui-kits'
  | 'source-code'
  | 'plugins';

type LicenseType = 'personal' | 'commercial';

interface ProductFile {
  id: string;
  filename: string;
  filepath: string;
  filesize: number;
  licenseType: LicenseType;
}

// Order Types
interface Order {
  id: string;
  orderNumber: string; // Unique order ID
  customer: Customer;
  items: OrderItem[];
  subtotal: number;
  total: number;
  paymentMethod: PaymentMethod;
  paymentStatus: PaymentStatus;
  paymentProof?: PaymentProof;
  invoice?: Invoice;
  downloadTokens: DownloadToken[];
  createdAt: Date;
  updatedAt: Date;
}

interface OrderItem {
  id: string;
  product: Product;
  licenseType: LicenseType;
  price: number;
}

interface Customer {
  name: string;
  email: string;
  phone: string;
  userId?: string; // Optional link to User account
}

type PaymentMethod = 
  | 'midtrans-credit-card'
  | 'midtrans-ewallet'
  | 'midtrans-va'
  | 'xendit-credit-card'
  | 'xendit-ewallet'
  | 'xendit-va'
  | 'manual-bca'
  | 'manual-mandiri'
  | 'manual-bri';

type PaymentStatus = 
  | 'pending'           // Order created, awaiting payment
  | 'pending-verification' // Manual transfer uploaded, awaiting admin approval
  | 'paid'              // Payment confirmed
  | 'failed'            // Payment failed
  | 'rejected'          // Manual transfer rejected
  | 'refunded';         // Payment refunded

// Payment Proof Types
interface PaymentProof {
  id: string;
  order: Order;
  imageUrl: string;
  uploadedAt: Date;
  verifiedAt?: Date;
  verifiedBy?: User;
  status: 'pending' | 'approved' | 'rejected';
  rejectionReason?: string;
}

// Download Token Types
interface DownloadToken {
  id: string;
  token: string; // Unique secure token
  order: Order;
  productFile: ProductFile;
  expiresAt: Date;
  downloadCount: number;
  maxDownloads: number;
  createdAt: Date;
}

// Invoice Types
interface Invoice {
  id: string;
  invoiceNumber: string;
  order: Order;
  pdfUrl: string;
  generatedAt: Date;
}

// Portfolio Types
interface PortfolioItem {
  id: string;
  title: string;
  slug: string;
  client: string;
  category: string;
  techStack: string[];
  overview: string;
  problem: string; // Rich text
  solution: string; // Rich text
  result: string; // Rich text
  images: Media[];
  featuredImage: Media;
  relatedServices: Service[];
  status: 'published' | 'draft';
  createdAt: Date;
  updatedAt: Date;
}

// Service Types
interface Service {
  id: string;
  title: string;
  slug: string;
  description: string;
  fullDescription: string; // Rich text
  icon: string;
  features: string[];
  techStack: string[];
  pricing: string;
  relatedProjects: PortfolioItem[];
  order: number; // For sorting
  createdAt: Date;
  updatedAt: Date;
}

// Testimonial Types
interface Testimonial {
  id: string;
  clientName: string;
  company: string;
  testimonial: string;
  photo?: Media;
  featured: boolean;
  order: number;
  createdAt: Date;
  updatedAt: Date;
}

// Media Types
interface Media {
  id: string;
  filename: string;
  url: string;
  alt?: string;
  width?: number;
  height?: number;
  mimeType: string;
  filesize: number;
  createdAt: Date;
}
```

### Component Interfaces

```typescript
// Cart Context
interface CartContextType {
  items: CartItem[];
  addItem: (product: Product, licenseType: LicenseType) => void;
  removeItem: (itemId: string) => void;
  clearCart: () => void;
  total: number;
  itemCount: number;
}

interface CartItem {
  id: string;
  product: Product;
  licenseType: LicenseType;
  price: number;
}

// Checkout Form
interface CheckoutFormData {
  customerName: string;
  customerEmail: string;
  customerPhone: string;
  paymentMethod: PaymentMethod;
}

// Contact Form
interface ContactFormData {
  name: string;
  email: string;
  phone: string;
  subject: string;
  message: string;
}

// Search Results
interface SearchResult {
  type: 'post' | 'product';
  id: string;
  title: string;
  slug: string;
  excerpt: string;
  image?: Media;
  category?: string;
  price?: number;
}
```

### Payment Integration

```typescript
// Midtrans Integration
interface MidtransConfig {
  serverKey: string;
  clientKey: string;
  isProduction: boolean;
}

interface MidtransTransaction {
  orderId: string;
  grossAmount: number;
  customerDetails: {
    firstName: string;
    email: string;
    phone: string;
  };
  itemDetails: Array<{
    id: string;
    name: string;
    price: number;
    quantity: number;
  }>;
}

interface MidtransWebhook {
  transaction_status: string;
  order_id: string;
  gross_amount: string;
  payment_type: string;
  transaction_time: string;
  signature_key: string;
}

// Xendit Integration
interface XenditConfig {
  secretKey: string;
  publicKey: string;
  webhookToken: string;
}

interface XenditInvoice {
  externalId: string;
  amount: number;
  payerEmail: string;
  description: string;
  successRedirectUrl: string;
  failureRedirectUrl: string;
}

interface XenditWebhook {
  id: string;
  external_id: string;
  status: string;
  amount: number;
  paid_at?: string;
}
```

### Email System

```typescript
// Email Configuration
interface EmailConfig {
  host: string;
  port: number;
  secure: boolean;
  auth: {
    user: string;
    pass: string;
  };
  from: {
    name: string;
    email: string;
  };
}

// Email Templates
interface EmailTemplate {
  to: string;
  subject: string;
  html: string;
  attachments?: EmailAttachment[];
}

interface EmailAttachment {
  filename: string;
  path?: string;
  content?: Buffer;
  contentType?: string;
}

// Email Types
type EmailType = 
  | 'order-confirmation'
  | 'payment-pending'
  | 'payment-approved'
  | 'payment-rejected'
  | 'invoice'
  | 'download-link'
  | 'contact-notification';

interface EmailData {
  type: EmailType;
  to: string;
  data: Record<string, any>;
}
```

## Data Models

### Database Schema (PostgreSQL)

```sql
-- Users Table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  phone VARCHAR(50),
  role VARCHAR(20) NOT NULL CHECK (role IN ('admin', 'customer')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Blog Posts Table
CREATE TABLE posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(500) NOT NULL,
  slug VARCHAR(500) UNIQUE NOT NULL,
  content TEXT NOT NULL,
  excerpt TEXT,
  featured_image_id UUID REFERENCES media(id),
  category VARCHAR(50) NOT NULL,
  author_id UUID REFERENCES users(id),
  tags TEXT[],
  meta_title VARCHAR(500),
  meta_description TEXT,
  published_at TIMESTAMP,
  status VARCHAR(20) NOT NULL CHECK (status IN ('draft', 'published')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products Table
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(500) NOT NULL,
  slug VARCHAR(500) UNIQUE NOT NULL,
  description TEXT NOT NULL,
  full_description TEXT NOT NULL,
  category VARCHAR(50) NOT NULL,
  price DECIMAL(10, 2) NOT NULL,
  license_types VARCHAR(20)[] NOT NULL,
  demo_url VARCHAR(500),
  tech_stack TEXT[],
  features TEXT[],
  status VARCHAR(20) NOT NULL CHECK (status IN ('active', 'inactive')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Product Files Table
CREATE TABLE product_files (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  filename VARCHAR(500) NOT NULL,
  filepath VARCHAR(1000) NOT NULL,
  filesize BIGINT NOT NULL,
  license_type VARCHAR(20) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Product Preview Images (Junction Table)
CREATE TABLE product_preview_images (
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  media_id UUID REFERENCES media(id) ON DELETE CASCADE,
  order_index INTEGER NOT NULL,
  PRIMARY KEY (product_id, media_id)
);

-- Orders Table
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_number VARCHAR(50) UNIQUE NOT NULL,
  customer_name VARCHAR(255) NOT NULL,
  customer_email VARCHAR(255) NOT NULL,
  customer_phone VARCHAR(50) NOT NULL,
  user_id UUID REFERENCES users(id),
  subtotal DECIMAL(10, 2) NOT NULL,
  total DECIMAL(10, 2) NOT NULL,
  payment_method VARCHAR(50) NOT NULL,
  payment_status VARCHAR(30) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Order Items Table
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
  product_id UUID REFERENCES products(id),
  product_name VARCHAR(500) NOT NULL,
  license_type VARCHAR(20) NOT NULL,
  price DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Payment Proofs Table
CREATE TABLE payment_proofs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
  image_url VARCHAR(1000) NOT NULL,
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  verified_at TIMESTAMP,
  verified_by_id UUID REFERENCES users(id),
  status VARCHAR(20) NOT NULL CHECK (status IN ('pending', 'approved', 'rejected')),
  rejection_reason TEXT
);

-- Download Tokens Table
CREATE TABLE download_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  token VARCHAR(255) UNIQUE NOT NULL,
  order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
  product_file_id UUID REFERENCES product_files(id),
  expires_at TIMESTAMP NOT NULL,
  download_count INTEGER DEFAULT 0,
  max_downloads INTEGER DEFAULT 5,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Invoices Table
CREATE TABLE invoices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_number VARCHAR(50) UNIQUE NOT NULL,
  order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
  pdf_url VARCHAR(1000) NOT NULL,
  generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Portfolio Items Table
CREATE TABLE portfolio_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(500) NOT NULL,
  slug VARCHAR(500) UNIQUE NOT NULL,
  client VARCHAR(255) NOT NULL,
  category VARCHAR(100),
  tech_stack TEXT[],
  overview TEXT NOT NULL,
  problem TEXT NOT NULL,
  solution TEXT NOT NULL,
  result TEXT NOT NULL,
  featured_image_id UUID REFERENCES media(id),
  status VARCHAR(20) NOT NULL CHECK (status IN ('published', 'draft')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Portfolio Images (Junction Table)
CREATE TABLE portfolio_images (
  portfolio_id UUID REFERENCES portfolio_items(id) ON DELETE CASCADE,
  media_id UUID REFERENCES media(id) ON DELETE CASCADE,
  order_index INTEGER NOT NULL,
  PRIMARY KEY (portfolio_id, media_id)
);

-- Services Table
CREATE TABLE services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(500) NOT NULL,
  slug VARCHAR(500) UNIQUE NOT NULL,
  description TEXT NOT NULL,
  full_description TEXT NOT NULL,
  icon VARCHAR(100),
  features TEXT[],
  tech_stack TEXT[],
  pricing VARCHAR(500),
  order_index INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Service Portfolio Relation (Junction Table)
CREATE TABLE service_portfolio (
  service_id UUID REFERENCES services(id) ON DELETE CASCADE,
  portfolio_id UUID REFERENCES portfolio_items(id) ON DELETE CASCADE,
  PRIMARY KEY (service_id, portfolio_id)
);

-- Testimonials Table
CREATE TABLE testimonials (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_name VARCHAR(255) NOT NULL,
  company VARCHAR(255),
  testimonial TEXT NOT NULL,
  photo_id UUID REFERENCES media(id),
  featured BOOLEAN DEFAULT FALSE,
  order_index INTEGER NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Media Table
CREATE TABLE media (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  filename VARCHAR(500) NOT NULL,
  url VARCHAR(1000) NOT NULL,
  alt VARCHAR(500),
  width INTEGER,
  height INTEGER,
  mime_type VARCHAR(100) NOT NULL,
  filesize BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for Performance
CREATE INDEX idx_posts_slug ON posts(slug);
CREATE INDEX idx_posts_category ON posts(category);
CREATE INDEX idx_posts_status ON posts(status);
CREATE INDEX idx_posts_published_at ON posts(published_at DESC);
CREATE INDEX idx_products_slug ON products(slug);
CREATE INDEX idx_products_category ON products(category);
CREATE INDEX idx_products_status ON products(status);
CREATE INDEX idx_orders_order_number ON orders(order_number);
CREATE INDEX idx_orders_customer_email ON orders(customer_email);
CREATE INDEX idx_orders_payment_status ON orders(payment_status);
CREATE INDEX idx_download_tokens_token ON download_tokens(token);
CREATE INDEX idx_download_tokens_expires_at ON download_tokens(expires_at);
CREATE INDEX idx_portfolio_slug ON portfolio_items(slug);
CREATE INDEX idx_services_slug ON services(slug);
```

### Payload CMS Collections Configuration

Payload CMS akan menghandle semua collections di atas dengan configuration yang sesuai. Setiap collection akan memiliki:
- Access control berdasarkan role (admin/customer)
- Hooks untuk automation (email sending, token generation, etc.)
- Validation rules
- Admin UI customization

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

