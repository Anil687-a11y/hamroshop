# Daraz Clone - Single Admin E-commerce Platform

A modern e-commerce web application built with React, TypeScript, and Google Sheets as the backend. Features a single admin seller who can manage products and orders, while multiple customers can browse and purchase items.

## Features

### Customer Features
- 🛍️ Browse products with search functionality
- 📱 Mobile-responsive design
- 🛒 Shopping cart management
- 📦 Order placement with delivery details
- 💰 Cash on Delivery payment

### Admin Features
- 🔐 Secure admin login
- ➕ Add new products
- ✏️ Edit existing products
- 🗑️ Delete products
- 📊 Manage product stock
- 📋 View all orders
- 🔄 Update order status (pending → processing → shipped → delivered)

## Tech Stack

- **Frontend**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI
- **State Management**: TanStack Query (React Query)
- **Routing**: React Router DOM
- **Backend**: Google Sheets + Google Apps Script
- **Forms**: React Hook Form + Zod

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Google Account (for Google Sheets backend)

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd daraz-clone-admin
```

2. Install dependencies:
```bash
npm install
```

3. Set up Google Sheets backend (see [GOOGLE_SHEETS_SETUP.md](./GOOGLE_SHEETS_SETUP.md))

4. Create `.env` file:
```env
VITE_GOOGLE_APPS_SCRIPT_URL=your_google_apps_script_url
VITE_ADMIN_USERNAME=admin
VITE_ADMIN_PASSWORD=your_secure_password
```

5. Start development server:
```bash
npm run dev
```

6. Open http://localhost:5173 in your browser

## Project Structure

```
src/
├── components/
│   ├── admin/              # Admin dashboard components
│   │   ├── AddProduct.tsx
│   │   ├── EditProductDialog.tsx
│   │   ├── OrdersManager.tsx
│   │   └── ProductsManager.tsx
│   └── ui/                 # Reusable UI components
├── contexts/
│   ├── AuthContext.tsx     # Admin authentication
│   └── CartContext.tsx     # Shopping cart state
├── lib/
│   ├── api.ts             # API functions for Google Sheets
│   └── utils.ts           # Utility functions
├── pages/
│   ├── AdminDashboard.tsx # Admin panel
│   ├── AdminLogin.tsx     # Admin login page
│   ├── Cart.tsx           # Shopping cart
│   ├── Checkout.tsx       # Checkout page
│   ├── OrderSuccess.tsx   # Order confirmation
│   ├── ProductDetail.tsx  # Product details
│   └── Shop.tsx           # Main shop page
├── types/
│   └── index.ts           # TypeScript types
├── App.tsx                # Main app component
└── main.tsx               # Entry point
```

## Usage

### Admin Access

1. Navigate to `/admin/login`
2. Enter admin credentials from `.env` file
3. Access admin dashboard to:
   - Add new products
   - Edit/delete existing products
   - View and manage orders
   - Update order statuses

### Customer Shopping

1. Browse products on the home page
2. Search for specific products
3. Click on a product to view details
4. Add items to cart
5. Proceed to checkout
6. Enter delivery information
7. Place order (Cash on Delivery)

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_GOOGLE_APPS_SCRIPT_URL` | Google Apps Script Web App URL | Yes |
| `VITE_ADMIN_USERNAME` | Admin login username | Yes |
| `VITE_ADMIN_PASSWORD` | Admin login password | Yes |

## Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Deployment

You can deploy this application to:
- Vercel
- Netlify
- GitHub Pages
- Any static hosting service

Make sure to set environment variables in your hosting platform.

## Security Notes

- Admin credentials are stored in environment variables
- Change default admin password before deployment
- Google Sheets API is publicly accessible (read/write)
- Consider adding rate limiting for production use
- For production, implement proper authentication backend

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Support

For issues and questions:
- Check [GOOGLE_SHEETS_SETUP.md](./GOOGLE_SHEETS_SETUP.md) for backend setup
- Open an issue on GitHub
- Review the code comments for implementation details

## Acknowledgments

- Built with React and TypeScript
- UI components from Radix UI
- Styled with Tailwind CSS
- Inspired by Daraz.pk
