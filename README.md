# LiveCare Frontend

Frontend for **LiveCare**, a modern e-commerce platform for medical devices and cosmetic products built with **Next.js**. The application provides a responsive shopping experience, product management, PDF catalog viewing, and direct WhatsApp communication.

## Live Demo

**Frontend:** https://www.life-care-eg.com

**Backend API:** https://live-care-delta.vercel.app/

**Backend Repository:** https://github.com/muazyahia/life-Care-Backend

---

## Technologies

| Technology | Description |
|------------|-------------|
| Next.js 14 | React Framework (App Router) |
| TypeScript | Programming Language |
| CSS Modules | Component Styling |
| Axios | HTTP Client |
| Lucide React | Icons |
| Vercel | Deployment Platform |

---

## Features

- Responsive User Interface
- Product Catalog
- Product Categories & Search
- Admin Dashboard
- Product Management
- PDF Catalog Preview & Download
- Dynamic WhatsApp Integration
- REST API Integration

---

## Project Structure

```text
src/
├── app/
├── components/
├── lib/
├── styles/
└── types/
```

---

## Installation

### Requirements

- Node.js v18 or later
- LiveCare Backend API

### Install Dependencies

```bash
npm install
```

### Environment Variables

Create a `.env.local` file in the project root.

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_WHATSAPP_NUMBER=your_whatsapp_number
```

### Run the Application

```bash
npm run dev
```

The application will run on:

```text
http://localhost:3000
```

---

## Deployment

The project is ready for deployment on **Vercel**.

Required Environment Variables:

```env
NEXT_PUBLIC_API_URL=https://live-care-delta.vercel.app/api
NEXT_PUBLIC_WHATSAPP_NUMBER=your_whatsapp_number
```

---

## Architecture

- Component-Based Architecture
- REST API Integration
- Responsive Design
- Dynamic Routing
- Modular Code Structure
- Production Ready

---

## Backend

The frontend communicates with the LiveCare Backend API built with **Node.js**, **Express.js**, and **MongoDB**.

**Backend API:** https://live-care-delta.vercel.app/

**Backend Repository:** https://github.com/muazyahia/life-Care-Backend
