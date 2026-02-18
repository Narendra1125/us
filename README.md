# Upsilon Security - Cybersecurity Training Platform

A modern, responsive web application for cybersecurity education, similar to Cybrary.it. Built with Next.js, TypeScript, MongoDB, and Tailwind CSS.

## Features

- 🎓 **Course Management**: Browse, search, and filter courses by category and level
- 🔐 **Authentication**: Secure email/password signup and login with JWT
- 👤 **User Profiles**: User management with role-based access (user/admin)
- 📚 **Course Details**: Comprehensive course pages with curriculum, instructor info, and enrollment
- 🌙 **Dark Mode**: Toggle between light and dark themes
- 📱 **Responsive Design**: Fully responsive for desktop, tablet, and mobile
- 🎨 **Modern UI**: Clean design with animations using Framer Motion
- 🔒 **Protected Routes**: Authentication-required routes for enrolled courses
- 👨‍💼 **Admin Dashboard**: Full CRUD operations for course management

## Tech Stack

- **Frontend**: Next.js 14 (App Router), React 18, TypeScript
- **Styling**: Tailwind CSS, Framer Motion
- **Backend**: Next.js API Routes
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT tokens with HTTP-only cookies
- **Notifications**: React Hot Toast

## Project Structure

```
upsilon-security/
├── app/
│   ├── api/              # API routes
│   │   ├── auth/         # Authentication endpoints
│   │   └── courses/      # Course endpoints
│   ├── admin/            # Admin dashboard
│   ├── about/           # About page
│   ├── blog/            # Blog page
│   ├── courses/         # Courses listing and detail pages
│   ├── login/           # Login page
│   ├── signup/          # Signup page
│   ├── layout.tsx        # Root layout
│   ├── page.tsx         # Home page
│   └── providers.tsx    # Theme provider
├── components/          # Reusable React components
├── lib/                 # Utility functions
├── models/              # MongoDB models
└── public/              # Static assets
```

## Getting Started

### 🚀 Quick Preview (No Installation Required)

**Can't install software?** See [QUICK_PREVIEW.md](./QUICK_PREVIEW.md) for deploying to Vercel (free) without any local installation!

### Prerequisites (For Local Development)

- Node.js 18+ and npm/yarn
- MongoDB (local or Atlas)

### Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd upsilon-security
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env.local` file in the root directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/upsilon-security
   # Or for MongoDB Atlas:
   # MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/upsilon-security

   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your-secret-key-here-change-in-production
   JWT_SECRET=your-jwt-secret-key-here-change-in-production
   ```

4. **Start MongoDB:**
   Make sure MongoDB is running on your system or use MongoDB Atlas.

5. **Run the development server:**
   ```bash
   npm run dev
   ```

6. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Creating an Admin User

To create an admin user, you can use MongoDB directly or create a script. Here's a quick way using MongoDB shell:

```javascript
use upsilon-security
db.users.insertOne({
  name: "Admin User",
  email: "admin@upsilon.com",
  password: "$2a$10$...", // Use bcrypt to hash password
  role: "admin",
  createdAt: new Date(),
  updatedAt: new Date()
})
```

Or create a temporary API route to seed an admin user.

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Create new user account
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user

### Courses
- `GET /api/courses` - List courses (with search, filter, pagination)
- `POST /api/courses` - Create course (admin only)
- `GET /api/courses/[id]` - Get course details
- `PUT /api/courses/[id]` - Update course (admin only)
- `DELETE /api/courses/[id]` - Delete course (admin only)
- `POST /api/courses/[id]/enroll` - Enroll in course (authenticated)

## Pages

- `/` - Home page with hero, features, featured courses, testimonials
- `/courses` - Browse all courses with search and filters
- `/courses/[id]` - Course detail page
- `/about` - About page
- `/blog` - Blog listing page
- `/login` - Login page
- `/signup` - Signup page
- `/admin` - Admin dashboard (admin only)

## Features in Detail

### Course Categories
- Cybersecurity Fundamentals
- Ethical Hacking
- Network Security
- Cloud Security
- Incident Response
- Compliance & Governance
- Penetration Testing
- Security Operations

### Course Levels
- Beginner
- Intermediate
- Advanced

### Dark Mode
The application includes a fully functional dark mode toggle that persists user preference in localStorage.

### Responsive Design
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Mobile navigation menu
- Responsive grid layouts

## Development

### Build for Production
```bash
npm run build
npm start
```

### Linting
```bash
npm run lint
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGODB_URI` | MongoDB connection string | Yes |
| `NEXTAUTH_URL` | Application URL | Yes |
| `NEXTAUTH_SECRET` | Secret for NextAuth | Yes |
| `JWT_SECRET` | Secret for JWT tokens | Yes |

## Security Features

- Password hashing with bcrypt
- JWT tokens stored in HTTP-only cookies
- Protected API routes with authentication middleware
- Role-based access control (admin/user)
- Input validation and sanitization

## Future Enhancements

- [ ] Unit tests with Jest/React Testing Library
- [ ] Video player integration
- [ ] Progress tracking
- [ ] Certificates generation
- [ ] Payment integration
- [ ] Email notifications
- [ ] Course reviews and ratings
- [ ] Discussion forums
- [ ] Advanced search with filters
- [ ] Course recommendations

## License

This project is created for educational purposes.

## Support

For issues and questions, please create an issue in the repository.

---

Built with ❤️ for cybersecurity education
