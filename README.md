# FastParcel - Delivery Management Platform

A modern, full-stack delivery management platform built with Next.js 15. FastParcel connects customers who need deliveries with couriers who can fulfill them.

## Features

### Customer Features
- **User Authentication** - Secure sign up and login with session management
- **Create Delivery Jobs** - Submit delivery requests with detailed information
- **Payment Integration** - Secure payments via Stripe embedded checkout
- **Real-time Tracking** - Track delivery status with live updates
- **Interactive Maps** - Visual representation of pickup and delivery locations
- **Dashboard** - View all deliveries with status and history

### Courier Features
- **Job Marketplace** - Browse available delivery jobs
- **Accept Jobs** - Claim jobs and manage your deliveries
- **Status Updates** - Update job status through the delivery lifecycle
- **Customer Information** - Access contact details for coordination
- **Earnings Tracking** - View completed jobs and earnings

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Database**: PostgreSQL (Neon)
- **Payments**: Stripe
- **Payout**: PayPal
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **Authentication**: Custom session-based auth with cookies
- **Real-time Updates**: SWR with polling
- **Type Safety**: TypeScript

## Database Schema

### Users Table
- Authentication and profile information
- Role-based access (customer/courier)
- Contact details

### Jobs Table
- Delivery job details
- Pickup and delivery information
- Status tracking (created → processing → picking → delivering → completed)
- Pricing and payment status

### Transactions Table
- Payment records
- Stripe integration tracking
- Transaction history

## Getting Started

### Prerequisites

- Node.js 18+ installed
- A Neon PostgreSQL database
- A Stripe account (test mode is fine)

### Installation

1. **Clone or download the project**

2. **Install dependencies**
   \`\`\`bash
   pnpm install
   \`\`\`

3. **Set up environment variables**
   
   The following environment variables are already configured in your Vercel project:
   - `DATABASE_URL` - Neon PostgreSQL connection string
   - `STRIPE_SECRET_KEY` - Stripe secret key
   - `STRIPE_PUBLISHABLE_KEY` - Stripe publishable key
   - `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` - Stripe public key for client

4. **Initialize the database**
   
   Run the SQL scripts in the `scripts` folder to set up your database:
   - `001_create_tables.sql` - Creates the database schema
   - `002_seed_data.sql` - Adds sample data (optional)

5. **Run the development server**
   \`\`\`bash
   pnpm run dev
   \`\`\`

6. **Open your browser**
   
   Navigate to `http://localhost:3000`

## Project Structure

\`\`\`
fastparcel/
├── app/
│   ├── api/              # API routes
│   │   ├── auth/         # Authentication endpoints
│   │   ├── jobs/         # Job management endpoints
│   │   └── courier/      # Courier-specific endpoints
│   ├── customer/         # Customer dashboard and pages
│   ├── courier/          # Courier dashboard and pages
│   ├── signin/           # Sign in page
│   └── signup/           # Sign up page
├── components/
│   ├── customer/         # Customer-specific components
│   ├── courier/          # Courier-specific components
│   ├── tracking/         # Real-time tracking components
│   ├── maps/             # Map integration components
│   └── ui/               # Reusable UI components (shadcn)
├── lib/
│   ├── auth.ts           # Authentication utilities
│   ├── db.ts             # Database connection
│   ├── types.ts          # TypeScript type definitions
│   ├── geocoding.ts      # Address geocoding utilities
│   └── stripe.ts         # Stripe integration
├── hooks/
│   └── use-job-tracking.ts  # Real-time job tracking hook
└── scripts/
    └── *.sql             # Database initialization scripts
\`\`\`

## Usage

### As a Customer

1. **Sign Up** - Create a customer account
2. **Create Delivery** - Fill out the delivery form with:
   - Package details (name, description, category)
   - Pickup information (address, contact)
   - Delivery information (address, contact)
   - Package size and quantity
3. **Pay** - Complete payment via Stripe
4. **Track** - Monitor your delivery in real-time

### As a Courier

1. **Sign Up** - Create a courier account
2. **Browse Jobs** - View available delivery jobs
3. **Accept Job** - Claim a job you want to fulfill
4. **Update Status** - Progress through:
   - Picking (heading to pickup)
   - Delivering (heading to delivery)
   - Completed (delivered successfully)
5. **Earn** - Get paid for completed deliveries

## API Routes

### Authentication
- `POST /api/auth/signup` - Create new account
- `POST /api/auth/signin` - Sign in
- `POST /api/auth/signout` - Sign out

### Jobs (Customer)
- `GET /api/jobs` - List customer's jobs
- `POST /api/jobs` - Create new job
- `GET /api/jobs/[id]` - Get job details
- `PATCH /api/jobs/[id]` - Update job

### Courier
- `GET /api/courier/available-jobs` - List available jobs
- `GET /api/courier/my-jobs` - List courier's accepted jobs
- `POST /api/courier/accept-job` - Accept a job
- `POST /api/courier/update-status` - Update job status

### Payments
- `POST /api/payments/create-intent` - Create Stripe payment intent

## Deployment

### Deploy to Vercel

1. **Push to GitHub** - Click the GitHub icon in the v0 interface
2. **Deploy** - Click "Publish" to deploy to Vercel
3. **Configure** - Ensure environment variables are set in Vercel dashboard

### Environment Variables in Production

Make sure these are set in your Vercel project settings:
- `DATABASE_URL`
- `STRIPE_SECRET_KEY`
- `STRIPE_PUBLISHABLE_KEY`
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`

## Future Enhancements

- **Google Maps Integration** - Add `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` for live maps
- **Push Notifications** - Real-time alerts for status changes
- **Rating System** - Customer and courier ratings
- **Advanced Analytics** - Earnings reports and delivery metrics
- **Mobile App** - React Native companion app
- **WebSocket Support** - True real-time updates instead of polling

## Support

For issues or questions:
1. Check the code comments for implementation details
2. Review the database schema in `scripts/001_create_tables.sql`
3. Test with the sample data in `scripts/002_seed_data.sql`

## License


