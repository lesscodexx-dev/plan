# Requirements Document: Hilal Technologic Website

## Introduction

Hilal Technologic adalah platform terintegrasi yang menggabungkan tiga model bisnis: Agency/Software House untuk jasa development, Tech Blog untuk SEO dan traffic organik, serta Digital Product Store untuk passive income. Website ini dirancang untuk menciptakan ekosistem yang saling mendukung di mana visitor dapat datang dari blog, kemudian membeli produk digital atau menyewa jasa agency.

## Glossary

- **System**: Hilal Technologic Website Platform
- **Visitor**: Pengguna yang mengunjungi website tanpa autentikasi
- **Customer**: Pengguna yang telah membeli produk atau menggunakan jasa
- **Admin**: Pengguna dengan hak akses penuh untuk mengelola konten dan transaksi
- **Digital_Product**: Produk digital yang dijual (themes, templates, source code, plugins)
- **Order**: Transaksi pembelian produk digital
- **Payment_Proof**: Bukti transfer untuk pembayaran manual
- **Download_Token**: Token unik dengan expiry untuk mengamankan download produk
- **CMS**: Payload CMS 3.0 sebagai backend dan content management
- **Blog_Post**: Artikel blog untuk SEO dan content marketing
- **Service_Page**: Halaman yang menjelaskan layanan agency
- **Portfolio_Item**: Case study atau project showcase
- **Cart**: Keranjang belanja untuk produk digital
- **Checkout**: Proses pembayaran dan finalisasi order
- **Invoice**: Dokumen tagihan yang digenerate otomatis
- **Email_Template**: Template email menggunakan React Email
- **License_Type**: Tipe lisensi produk (Personal atau Commercial)

## Requirements

### Requirement 1: Homepage dan Landing Page

**User Story:** Sebagai visitor, saya ingin melihat overview lengkap tentang Hilal Technologic di homepage, sehingga saya dapat memahami layanan, produk, dan konten yang tersedia.

#### Acceptance Criteria

1. WHEN a visitor loads the homepage, THE System SHALL display a hero section with tagline "Build Modern Software & Digital Products"
2. WHEN the homepage is rendered, THE System SHALL display prominent CTA buttons for "Hire Us" and "Browse Products"
3. WHEN the homepage loads, THE System SHALL display service highlights section with links to service pages
4. WHEN the homepage loads, THE System SHALL display featured digital products with preview images and prices
5. WHEN the homepage loads, THE System SHALL display latest 3-6 blog posts with thumbnails and excerpts
6. WHEN the homepage loads, THE System SHALL display social proof section with client testimonials and project count
7. WHEN a visitor clicks any CTA button, THE System SHALL navigate to the appropriate page

### Requirement 2: Service Pages (Agency/Software House)

**User Story:** Sebagai potential client, saya ingin melihat detail layanan yang ditawarkan, sehingga saya dapat memutuskan untuk hire agency.

#### Acceptance Criteria

1. THE System SHALL provide separate pages for each service: Web Development, System/SaaS Development, API & Automation, dan Maintenance & Optimization
2. WHEN a visitor views a service page, THE System SHALL display service description, benefits, tech stack, dan pricing information
3. WHEN a service page is loaded, THE System SHALL display related portfolio items
4. WHEN a service page is loaded, THE System SHALL display contact CTA for inquiry
5. WHEN a service page is accessed, THE System SHALL implement SEO-friendly URLs and metadata
6. THE System SHALL allow Admin to manage service content through CMS

### Requirement 3: Portfolio dan Case Study

**User Story:** Sebagai potential client, saya ingin melihat portfolio dan case study, sehingga saya dapat menilai kualitas pekerjaan agency.

#### Acceptance Criteria

1. THE System SHALL display portfolio listing page with filter by category dan tech stack
2. WHEN a visitor views a portfolio item, THE System SHALL display project overview, tech stack used, dan problem-solution-result format
3. WHEN a portfolio detail is loaded, THE System SHALL display project images atau screenshots
4. THE System SHALL allow Admin to create, edit, dan delete portfolio items through CMS
5. WHEN displaying portfolio items, THE System SHALL show related services dan CTA for hiring

### Requirement 4: Blog dan Content Management

**User Story:** Sebagai visitor, saya ingin membaca artikel blog yang informatif, sehingga saya dapat belajar dan menemukan solusi untuk masalah saya.

#### Acceptance Criteria

1. THE System SHALL provide blog listing page with categories: Web Development, Backend & API, DevOps & VPS, Product & SaaS, Tutorial & Tips
2. WHEN a visitor views blog listing, THE System SHALL display posts with thumbnail, title, excerpt, author, dan publish date
3. WHEN a visitor reads a blog post, THE System SHALL display content with code syntax highlighting
4. WHEN a blog post is displayed, THE System SHALL support dark mode untuk reading experience
5. WHEN a blog post is loaded, THE System SHALL display internal links to related products dan services
6. THE System SHALL implement SEO on-page optimization untuk all blog posts
7. THE System SHALL allow Admin to create, edit, publish, dan unpublish blog posts through CMS
8. WHEN a blog post is created, THE System SHALL generate SEO-friendly slug automatically
9. THE System SHALL support featured images, meta descriptions, dan custom meta tags untuk blog posts

### Requirement 5: Digital Product Store - Product Listing

**User Story:** Sebagai visitor, saya ingin browse dan search produk digital, sehingga saya dapat menemukan produk yang sesuai kebutuhan.

#### Acceptance Criteria

1. THE System SHALL display product listing page dengan categories: Website Themes, Admin Dashboard Templates, UI Kit, Source Code Starter, Plugins/Components
2. WHEN a visitor views product listing, THE System SHALL provide filtering by category, price range, dan license type
3. WHEN a visitor views product listing, THE System SHALL provide search functionality by product name dan description
4. WHEN displaying products, THE System SHALL show product thumbnail, name, price, dan license types available
5. THE System SHALL allow Admin to create, edit, dan manage products through CMS
6. WHEN a product is created, THE System SHALL require product name, description, price, category, preview images, demo URL, dan downloadable files

### Requirement 6: Digital Product Store - Product Detail

**User Story:** Sebagai visitor, saya ingin melihat detail lengkap produk, sehingga saya dapat memutuskan untuk membeli.

#### Acceptance Criteria

1. WHEN a visitor views product detail, THE System SHALL display product name, full description, price, dan license options
2. WHEN a product detail is loaded, THE System SHALL display preview images atau screenshots dalam gallery format
3. WHEN a product detail is loaded, THE System SHALL display demo link jika tersedia
4. WHEN a product detail is loaded, THE System SHALL display tech stack dan features list
5. WHEN a product detail is loaded, THE System SHALL display "Add to Cart" button dengan license type selector
6. WHEN a visitor clicks "Add to Cart", THE System SHALL add product to cart dengan selected license type
7. THE System SHALL display related products di product detail page

### Requirement 7: Shopping Cart

**User Story:** Sebagai customer, saya ingin mengelola produk di cart, sehingga saya dapat review sebelum checkout.

#### Acceptance Criteria

1. WHEN a visitor adds product to cart, THE System SHALL store cart data in browser session
2. WHEN a visitor views cart, THE System SHALL display all items dengan product name, license type, price, dan subtotal
3. WHEN a visitor is in cart, THE System SHALL allow removing items from cart
4. WHEN cart is displayed, THE System SHALL show total price dan "Proceed to Checkout" button
5. WHEN cart is empty, THE System SHALL display empty state dengan CTA to browse products
6. THE System SHALL persist cart data across page navigation

### Requirement 8: Checkout Flow

**User Story:** Sebagai customer, saya ingin melakukan checkout dengan mudah, sehingga saya dapat membeli produk digital.

#### Acceptance Criteria

1. WHEN a customer proceeds to checkout, THE System SHALL display order summary dengan all cart items
2. WHEN checkout page loads, THE System SHALL display form untuk customer information: name, email, phone number
3. WHEN checkout page loads, THE System SHALL display payment method selection: Automatic (Midtrans/Xendit) atau Manual Transfer
4. WHEN customer selects automatic payment, THE System SHALL integrate dengan Midtrans/Xendit untuk credit card, e-wallet, dan virtual account
5. WHEN customer selects manual transfer, THE System SHALL display bank account details (BCA, Mandiri, BRI)
6. WHEN customer completes form dan clicks "Place Order", THE System SHALL validate all required fields
7. WHEN order is created, THE System SHALL generate unique order ID dan store order in database
8. WHEN order is created dengan automatic payment, THE System SHALL redirect to payment gateway
9. WHEN order is created dengan manual transfer, THE System SHALL display upload form untuk payment proof

### Requirement 9: Payment Processing - Automatic

**User Story:** Sebagai customer, saya ingin membayar dengan payment gateway, sehingga saya dapat langsung download produk setelah pembayaran berhasil.

#### Acceptance Criteria

1. WHEN customer is redirected to payment gateway, THE System SHALL pass order details dan amount to Midtrans/Xendit
2. WHEN payment is successful, THE System SHALL receive webhook notification from payment gateway
3. WHEN webhook is received dengan status success, THE System SHALL update order status to "Paid"
4. WHEN order status is updated to "Paid", THE System SHALL generate secure download token dengan expiry time
5. WHEN order is paid, THE System SHALL send email dengan invoice dan download link to customer
6. WHEN payment fails, THE System SHALL update order status to "Failed" dan notify customer via email

### Requirement 10: Payment Processing - Manual Transfer

**User Story:** Sebagai customer, saya ingin upload bukti transfer, sehingga admin dapat verify dan approve pembayaran saya.

#### Acceptance Criteria

1. WHEN customer selects manual transfer, THE System SHALL send email dengan bank account details dan order ID
2. WHEN customer uploads payment proof, THE System SHALL store image file dan create Payment_Proof record
3. WHEN payment proof is uploaded, THE System SHALL update order status to "Pending Verification"
4. WHEN payment proof is uploaded, THE System SHALL send notification email to Admin
5. THE System SHALL allow Admin to view pending payment proofs in CMS dashboard
6. WHEN Admin approves payment, THE System SHALL update order status to "Paid"
7. WHEN Admin approves payment, THE System SHALL generate secure download token
8. WHEN Admin approves payment, THE System SHALL send email dengan invoice dan download link to customer
9. WHEN Admin rejects payment, THE System SHALL update order status to "Rejected"
10. WHEN Admin rejects payment, THE System SHALL send email dengan rejection reason to customer

### Requirement 11: Download System

**User Story:** Sebagai customer yang telah membayar, saya ingin download produk dengan aman, sehingga saya dapat menggunakan produk yang dibeli.

#### Acceptance Criteria

1. WHEN download link is generated, THE System SHALL create unique Download_Token dengan expiry time (24-48 hours)
2. WHEN customer clicks download link, THE System SHALL validate token dan check expiry
3. WHEN token is valid, THE System SHALL serve digital product file from secured local VPS storage
4. WHEN token is expired, THE System SHALL display error message dan provide option to request new link
5. THE System SHALL log all download attempts dengan timestamp dan IP address
6. THE System SHALL allow customer to re-download dari order history jika token expired
7. THE System SHALL prevent direct access to product files tanpa valid token

### Requirement 12: Invoice Generation

**User Story:** Sebagai customer, saya ingin menerima invoice otomatis, sehingga saya memiliki bukti pembelian resmi.

#### Acceptance Criteria

1. WHEN order status is updated to "Paid", THE System SHALL generate invoice automatically
2. WHEN invoice is generated, THE System SHALL include order ID, customer details, product list, prices, total amount, dan payment method
3. WHEN invoice is generated, THE System SHALL include company information dan tax details jika applicable
4. WHEN invoice is generated, THE System SHALL create PDF file
5. WHEN invoice is ready, THE System SHALL send invoice as email attachment to customer
6. THE System SHALL allow customer to download invoice from order history
7. THE System SHALL allow Admin to regenerate atau edit invoice through CMS

### Requirement 13: Email System

**User Story:** Sebagai system administrator, saya ingin email notifications terkirim otomatis, sehingga customers dan admins mendapat update real-time.

#### Acceptance Criteria

1. THE System SHALL integrate dengan Zoho Mail SMTP untuk sending emails
2. THE System SHALL use React Email untuk email templates
3. THE System SHALL use Nodemailer sebagai SMTP client
4. WHEN order is created, THE System SHALL send Order Confirmation email to customer
5. WHEN manual transfer is selected, THE System SHALL send Payment Pending email dengan bank details
6. WHEN payment is approved (manual), THE System SHALL send Payment Approved email dengan download link
7. WHEN payment is rejected (manual), THE System SHALL send Payment Rejected email dengan reason
8. WHEN invoice is generated, THE System SHALL send Invoice email dengan PDF attachment
9. WHEN download link is generated, THE System SHALL send Download Link email dengan expiry information
10. WHEN contact form is submitted, THE System SHALL send notification email to Admin
11. THE System SHALL handle email sending failures gracefully dan log errors

### Requirement 14: User Authentication dan Authorization

**User Story:** Sebagai admin, saya ingin login ke CMS dengan aman, sehingga saya dapat mengelola konten dan transaksi.

#### Acceptance Criteria

1. THE System SHALL use Payload Auth built-in untuk authentication
2. THE System SHALL use JWT tokens untuk session management
3. THE System SHALL implement role-based access control: Admin dan Customer
4. WHEN Admin logs in, THE System SHALL grant access to CMS dashboard
5. WHEN Customer logs in, THE System SHALL grant access to order history dan profile
6. THE System SHALL require strong password dengan minimum requirements
7. THE System SHALL implement password reset functionality via email
8. THE System SHALL log all authentication attempts untuk security audit

### Requirement 15: Admin Dashboard (CMS)

**User Story:** Sebagai admin, saya ingin mengelola semua aspek website dari satu dashboard, sehingga saya dapat efficiently manage business.

#### Acceptance Criteria

1. THE System SHALL provide Payload CMS admin panel di /admin route
2. WHEN Admin accesses dashboard, THE System SHALL display overview dengan key metrics: total orders, pending payments, revenue
3. THE System SHALL allow Admin to manage Blog_Posts: create, edit, publish, unpublish, delete
4. THE System SHALL allow Admin to manage Digital_Products: create, edit, upload files, set prices, manage licenses
5. THE System SHALL allow Admin to manage Orders: view details, update status, process refunds
6. THE System SHALL allow Admin to manage Payment_Proofs: view, approve, reject dengan notes
7. THE System SHALL allow Admin to manage Portfolio_Items: create, edit, delete
8. THE System SHALL allow Admin to manage Service_Pages: edit content, update pricing
9. THE System SHALL allow Admin to manage Testimonials: create, edit, delete, feature on homepage
10. THE System SHALL allow Admin to manage Users: view customer list, edit roles
11. THE System SHALL provide search dan filtering untuk all collections

### Requirement 16: File Storage dan Media Management

**User Story:** Sebagai admin, saya ingin upload dan manage files dengan mudah, sehingga saya dapat mengelola assets website.

#### Acceptance Criteria

1. THE System SHALL store digital product files di local VPS storage dengan secured access
2. THE System SHALL use Cloudflare R2 untuk media assets (images, thumbnails)
3. WHEN Admin uploads digital product, THE System SHALL validate file type dan size
4. WHEN Admin uploads media, THE System SHALL optimize images automatically
5. THE System SHALL provide media library dalam CMS untuk browsing uploaded files
6. THE System SHALL implement access control untuk digital product files
7. THE System SHALL serve media files through CDN untuk performance

### Requirement 17: SEO dan Analytics

**User Story:** Sebagai business owner, saya ingin website ter-optimasi untuk SEO, sehingga saya dapat mendapat organic traffic dari Google.

#### Acceptance Criteria

1. THE System SHALL use Next.js Metadata API untuk dynamic meta tags
2. WHEN a page is loaded, THE System SHALL render appropriate title, description, dan Open Graph tags
3. THE System SHALL generate sitemap.xml automatically menggunakan next-sitemap
4. THE System SHALL generate robots.txt untuk search engine crawling
5. THE System SHALL implement structured data (JSON-LD) untuk blog posts dan products
6. THE System SHALL integrate Google Analytics 4 untuk tracking visitor behavior
7. THE System SHALL implement canonical URLs untuk preventing duplicate content
8. THE System SHALL ensure all pages have SEO-friendly URLs

### Requirement 18: Contact Form dan Inquiry

**User Story:** Sebagai visitor, saya ingin menghubungi agency untuk inquiry, sehingga saya dapat mendiskusikan project saya.

#### Acceptance Criteria

1. THE System SHALL provide contact form di About/Contact page
2. WHEN visitor submits contact form, THE System SHALL validate name, email, phone, dan message fields
3. WHEN contact form is submitted, THE System SHALL send notification email to Admin
4. WHEN contact form is submitted, THE System SHALL send confirmation email to visitor
5. THE System SHALL display WhatsApp button untuk direct messaging
6. THE System SHALL display email address untuk direct contact
7. THE System SHALL implement rate limiting untuk preventing spam submissions

### Requirement 19: Responsive Design dan Dark Mode

**User Story:** Sebagai visitor, saya ingin website responsive dan support dark mode, sehingga saya dapat browse dengan nyaman di device apapun.

#### Acceptance Criteria

1. THE System SHALL implement responsive design untuk mobile, tablet, dan desktop
2. WHEN visitor toggles dark mode, THE System SHALL switch color scheme untuk all pages
3. WHEN dark mode is enabled, THE System SHALL persist preference in browser storage
4. THE System SHALL ensure all components readable dalam both light dan dark mode
5. THE System SHALL use TailwindCSS 4 untuk styling consistency
6. THE System SHALL use shadcn/ui components untuk UI consistency

### Requirement 20: Performance dan Optimization

**User Story:** Sebagai visitor, saya ingin website load dengan cepat, sehingga saya dapat browse tanpa waiting time.

#### Acceptance Criteria

1. THE System SHALL implement Next.js App Router untuk optimal performance
2. THE System SHALL use server-side rendering untuk SEO-critical pages
3. THE System SHALL implement image optimization menggunakan Next.js Image component
4. THE System SHALL implement code splitting untuk reducing initial bundle size
5. THE System SHALL implement caching strategy untuk static assets
6. THE System SHALL achieve Lighthouse score minimal 90 untuk performance
7. THE System SHALL implement lazy loading untuk images dan components

### Requirement 21: Deployment dan Infrastructure

**User Story:** Sebagai developer, saya ingin deploy website ke VPS dengan reliable infrastructure, sehingga website dapat running 24/7.

#### Acceptance Criteria

1. THE System SHALL be deployed to VPS (Contabo/DigitalOcean/Vultr) dengan Ubuntu 22.04 LTS
2. THE System SHALL use Nginx sebagai reverse proxy dan SSL termination
3. THE System SHALL use PM2 sebagai process manager untuk Node.js application
4. THE System SHALL use Certbot untuk automatic SSL certificate renewal
5. THE System SHALL implement GitHub Actions untuk CI/CD pipeline
6. WHEN code is pushed to main branch, THE System SHALL automatically deploy to production
7. THE System SHALL implement health check endpoint untuk monitoring
8. THE System SHALL implement automated backup untuk database dan files
9. THE System SHALL use PostgreSQL 16 sebagai database dengan proper indexing

### Requirement 22: Security

**User Story:** Sebagai system administrator, saya ingin website secure dari common vulnerabilities, sehingga customer data terlindungi.

#### Acceptance Criteria

1. THE System SHALL implement HTTPS untuk all connections
2. THE System SHALL implement CSRF protection untuk all forms
3. THE System SHALL sanitize all user inputs untuk preventing XSS attacks
4. THE System SHALL implement rate limiting untuk API endpoints
5. THE System SHALL use environment variables untuk sensitive configuration
6. THE System SHALL implement secure file upload validation
7. THE System SHALL hash passwords menggunakan bcrypt atau argon2
8. THE System SHALL implement secure session management dengan httpOnly cookies
9. THE System SHALL log security events untuk audit trail
10. THE System SHALL implement Content Security Policy headers

### Requirement 23: Order History dan Customer Account

**User Story:** Sebagai customer, saya ingin melihat order history saya, sehingga saya dapat re-download produk atau check status order.

#### Acceptance Criteria

1. THE System SHALL provide customer account page dengan order history
2. WHEN customer views order history, THE System SHALL display all orders dengan order ID, date, products, total, dan status
3. WHEN customer clicks order detail, THE System SHALL display full order information dan invoice
4. WHEN order status is "Paid", THE System SHALL display download button untuk each product
5. WHEN download token is expired, THE System SHALL allow customer to request new download link
6. THE System SHALL allow customer to update profile information
7. THE System SHALL allow customer to view dan download all invoices

### Requirement 24: Testimonials dan Social Proof

**User Story:** Sebagai visitor, saya ingin melihat testimonials dari clients, sehingga saya dapat trust agency ini.

#### Acceptance Criteria

1. THE System SHALL display testimonials di homepage
2. WHEN Admin creates testimonial, THE System SHALL require client name, company, testimonial text, dan optional photo
3. THE System SHALL allow Admin to feature testimonials untuk homepage display
4. THE System SHALL display project count dan client count di homepage
5. THE System SHALL allow Admin to manage testimonials through CMS

### Requirement 25: Search Functionality

**User Story:** Sebagai visitor, saya ingin search content di website, sehingga saya dapat quickly find apa yang saya cari.

#### Acceptance Criteria

1. THE System SHALL provide global search functionality untuk blog posts dan products
2. WHEN visitor enters search query, THE System SHALL return relevant results dengan highlighting
3. WHEN search results are displayed, THE System SHALL show result count dan filter options
4. THE System SHALL implement search suggestions atau autocomplete
5. THE System SHALL log search queries untuk analytics dan improvement
