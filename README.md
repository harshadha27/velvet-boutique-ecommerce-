
# Velvet Boutique – E-Commerce Shopping Platform

A modern, responsive e-commerce web application designed to provide a smooth online shopping experience. Velvet Boutique allows users to explore products, manage shopping carts, place orders, and track their purchases. It also includes an administrative dashboard for managing products, categories, and orders.

## ✨ Features

### Customer Features
- Google Authentication using Firebase.
- Browse available products.
- View individual product details.
- Search and filter products.
- Add products to the shopping cart.
- Update cart quantities.
- Proceed through the checkout flow.
- View order history.
- Track order status.
- Responsive shopping interface.

### Admin Features
- Dedicated admin dashboard.
- Product management.
- Add, edit, and delete products.
- Category management.
- View and manage customer orders.
- Update order statuses.

### UI/UX
- Modern boutique-inspired interface.
- Responsive navigation.
- Animated components and transitions.
- Interactive shopping cart.
- Product cards and category navigation.
- Toast notifications.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript |
| Styling | Tailwind CSS |
| Build Tool | Vite |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| Routing | React Router |
| Animations | Motion |
| Icons | Lucide React |
| Notifications | Sonner |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
velvet-boutique-ecommerce/
│
├── src/
│   ├── lib/
│   │   └── utils.ts
│   │
│   ├── App.tsx
│   ├── firebase.ts
│   ├── index.css
│   ├── main.tsx
│   └── types.ts
│
├── .env.example
├── .gitignore
├── firebase-applet-config.json
├── firestore.rules
├── firebase-blueprint.json
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js (LTS version recommended)
- npm
- Git
- Firebase account

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/velvet-boutique-ecommerce.git
```

### 2. Navigate to the project directory

```bash
cd velvet-boutique-ecommerce
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure Firebase

Create a Firebase project in the Firebase Console.

Enable the following services:

- Firebase Authentication
- Google Sign-In provider
- Cloud Firestore Database

Configure your Firebase application settings and update the Firebase configuration used by `src/firebase.ts`.

### 5. Configure Firestore

Deploy the Firestore security rules from `firestore.rules` to your Firebase project.

### 6. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🚀 Available Commands

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Build production application |
| `npm run preview` | Preview production build |
| `npm run lint` | Run TypeScript checks |

## 🔐 Security

- Firebase Authentication for user authentication.
- Firestore security rules for access control.
- User-specific shopping cart storage.
- Role-based administrative access.

**Important:** Review and configure the Firestore rules and administrator authorization before deploying the application publicly. Never commit private credentials or service-account keys.

## 🎯 Project Objective

The objective of Velvet Boutique is to develop a modern e-commerce platform that demonstrates practical full-stack development concepts, including frontend development, authentication, database integration, state management, product management, and order processing.

## 👩‍💻 Author

**Harshada Jadhav**

B.E. Computer Technology | YCCE, Nagpur

- GitHub: https://github.com/harshadha27
- LinkedIn: https://linkedin.com/in/harshada-jadhav-79a10225b

---

⭐ If you find this project interesting, consider giving the repository a star!
