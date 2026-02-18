# Setup Instructions for Upsilon Security

## Quick Start Guide

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Environment Variables

Create a `.env.local` file in the root directory:

```env
MONGODB_URI=mongodb://localhost:27017/upsilon-security
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key-change-this-in-production
JWT_SECRET=your-jwt-secret-change-this-in-production
```

**For MongoDB Atlas (Cloud):**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/upsilon-security
```

**Generate secrets:**
You can generate secure random strings using:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3. Start MongoDB

**Local MongoDB:**
- Make sure MongoDB is installed and running
- On Windows: MongoDB usually runs as a service
- On Mac/Linux: `sudo systemctl start mongod` or `brew services start mongodb-community`

**MongoDB Atlas (Cloud):**
- Create a free account at https://www.mongodb.com/cloud/atlas
- Create a cluster and get your connection string
- Update `MONGODB_URI` in `.env.local`

### 4. Seed the Database (Optional)

To populate the database with sample data:

**Option 1: Using the API endpoint (easiest)**
```bash
# After starting the dev server, make a POST request:
curl -X POST http://localhost:3000/api/seed
```

**Option 2: Using the seed script**
```bash
# Install ts-node if not already installed
npm install -g ts-node

# Run the seed script
npx ts-node scripts/seed.ts
```

This will create:
- Admin user: `admin@upsilon.com` / `admin123`
- Regular user: `user@example.com` / `user123`
- 5 sample courses

### 5. Start the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Default Login Credentials

After seeding:

**Admin Account:**
- Email: `admin@upsilon.com`
- Password: `admin123`
- Access: Full admin dashboard

**Regular User Account:**
- Email: `user@example.com`
- Password: `user123`
- Access: Standard user features

## Troubleshooting

### MongoDB Connection Issues

1. **Check if MongoDB is running:**
   ```bash
   # Windows
   net start MongoDB
   
   # Mac/Linux
   sudo systemctl status mongod
   ```

2. **Verify connection string format:**
   - Local: `mongodb://localhost:27017/upsilon-security`
   - Atlas: `mongodb+srv://user:pass@cluster.mongodb.net/dbname`

3. **Check firewall/network settings** if using Atlas

### Port Already in Use

If port 3000 is already in use:
```bash
# Kill the process using port 3000
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Mac/Linux
lsof -ti:3000 | xargs kill
```

Or change the port in `package.json`:
```json
"dev": "next dev -p 3001"
```

### Build Errors

1. **Clear Next.js cache:**
   ```bash
   rm -rf .next
   npm run build
   ```

2. **Reinstall dependencies:**
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

### TypeScript Errors

Make sure you have TypeScript installed:
```bash
npm install -D typescript @types/node @types/react @types/react-dom
```

## Production Deployment

### Build for Production

```bash
npm run build
npm start
```

### Environment Variables for Production

Make sure to set secure values for:
- `NEXTAUTH_SECRET`
- `JWT_SECRET`
- `MONGODB_URI`
- `NEXTAUTH_URL` (should be your production domain)

### Security Checklist

- [ ] Change all default passwords
- [ ] Use strong, unique secrets
- [ ] Enable HTTPS in production
- [ ] Set secure cookie flags (`secure: true` in production)
- [ ] Remove or protect the `/api/seed` endpoint
- [ ] Set up proper CORS policies
- [ ] Enable rate limiting
- [ ] Set up monitoring and logging

## Next Steps

1. Customize the branding and content
2. Add your own courses through the admin dashboard
3. Configure email service for notifications
4. Set up payment processing (if needed)
5. Deploy to your preferred hosting platform

## Support

For issues or questions, check the main README.md file or create an issue in the repository.
