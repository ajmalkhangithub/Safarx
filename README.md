# Safar - Package Delivery & Travel Platform

A comprehensive dual-role platform that connects travelers with package senders, allowing users to operate as both travelers (carrying packages) and senders (sending packages).

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features Implemented](#features-implemented)
- [Tech Stack](#tech-stack)
- [Setup Instructions](#setup-instructions)
- [Testing Guide](#testing-guide)
- [API Endpoints](#api-endpoints)
- [Project Structure](#project-structure)

## 🎯 Project Overview

Safar is a full-stack application that enables:
- **Travelers**: Post trips and earn money by carrying packages
- **Senders**: Post package delivery requests and find matching travelers
- **Dual Role Users**: Seamlessly switch between traveler and sender roles

## ✨ Features Implemented

### 1. User Authentication & Profile Management
- ✅ User registration and login
- ✅ Email and phone verification (OTP)
- ✅ Profile setup with photo and ID document upload
- ✅ Profile completion tracking
- ✅ Multi-role support (Traveler/Sender)

### 2. Dual Role User Flow
- ✅ Multiple roles per user (can be both traveler and sender)
- ✅ Active role switching via Profile or Home screen
- ✅ Combined dashboard for dual-role users
- ✅ Seamless transition between posting trips & packages
- ✅ Role-based navigation

### 3. Package Management
- ✅ Post package delivery requests
- ✅ View all active package requests
- ✅ Filter packages by location, compensation, date
- ✅ Package status tracking
- ✅ Matching algorithm to find suitable travelers

### 4. Trip Management
- ✅ Post travel trips
- ✅ View available trips
- ✅ Filter trips by date, location, transport mode
- ✅ Trip status management
- ✅ Matching algorithm to find suitable packages

### 5. Booking System
- ✅ Send booking requests (sender to traveler)
- ✅ View booking requests (traveler perspective)
- ✅ Accept/reject booking requests
- ✅ Booking status tracking
- ✅ Payment integration (Stripe)

### 6. Dashboard Features
- ✅ Sender Dashboard (package stats, bookings, earnings)
- ✅ Traveler Dashboard (trip stats, bookings, earnings)
- ✅ Combined Dashboard (for dual-role users)
- ✅ Recent activity tracking
- ✅ Statistics and analytics

### 7. Additional Features
- ✅ Wallet system
- ✅ Message system (in-app messaging)
- ✅ Delivery tracking
- ✅ Review and rating system
- ✅ Notification system

## 🛠 Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (implied), OTP verification
- **Payment**: Stripe integration
- **File Upload**: Multer (for images/documents)

### Frontend
- **Framework**: React Native with Expo
- **Navigation**: Expo Router
- **State Management**: React Hooks (useState, useEffect)
- **Storage**: AsyncStorage
- **HTTP Client**: Axios
- **UI Components**: React Native components with Ionicons

## 📦 Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- Expo CLI (`npm install -g expo-cli`)
- Git

### Backend Setup

1. **Navigate to Backend directory**
   ```bash
   cd Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create `.env` file** in Backend directory:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/safar
   # OR for MongoDB Atlas:
   # MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/safar
   
   JWT_SECRET=your_jwt_secret_key_here
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_email_app_password
   STRIPE_SECRET_KEY=your_stripe_secret_key
   ```

4. **Start the server**
   ```bash
   npm start
   # or
   node server.js
   ```

   Server should run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to Frontend directory**
   ```bash
   cd Frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Update API Base URL** in screens that use axios:
   - Open files like `HomeScreen.js`, `ProfileSetupScreen.js`, etc.
   - Update `BASE_URL` constant:
   ```javascript
   const BASE_URL = "http://YOUR_IP_ADDRESS:5000/api";
   // Example: "http://192.168.1.100:5000/api"
   ```
   
   **Important**: Use your computer's local IP address, not `localhost` or `127.0.0.1`, as the mobile device/emulator needs to access it.

4. **Start Expo development server**
   ```bash
   npx expo start
   ```

5. **Run on device/emulator**
   - Press `a` for Android emulator
   - Press `i` for iOS simulator
   - Scan QR code with Expo Go app on physical device

## 🧪 Testing Guide

### 1. Testing User Registration & Authentication

#### Test Registration
1. Open the app
2. Navigate to Register screen
3. Fill in:
   - Full Name
   - Email
   - Phone Number
   - Password
4. Submit registration
5. **Expected**: User account created, redirected to verification

#### Test Email Verification
1. After registration, check email
2. Click verification link or use OTP
3. **Expected**: Email verified, status updated

#### Test Phone Verification
1. Go to Profile Setup screen
2. Enter phone number
3. Click "Verify Phone (OTP)"
4. Check email for OTP code
5. Enter OTP in verification screen
6. **Expected**: Phone verified

#### Test Login
1. Navigate to Login screen
2. Enter registered email and password
3. Submit
4. **Expected**: Successful login, redirected based on profile completion

### 2. Testing Profile Setup & Dual Role

#### Test Initial Profile Setup (Sender)
1. After login/registration, select "Sender/Receiver" role
2. Fill profile information:
   - Full Name
   - Email
   - Phone
   - Address
3. Upload profile photo (optional)
4. Upload ID document (optional)
5. Complete verifications
6. Click "Save & Continue"
7. **Expected**: 
   - Profile saved
   - Redirected to Sender Dashboard
   - User has "sender" role

#### Test Adding Second Role (Traveler)
1. Go to Profile screen
2. You should see "Add Traveler Role" button
3. Click it
4. Complete profile setup for traveler role
5. **Expected**:
   - User now has both roles
   - Redirected to Combined Dashboard
   - Can switch between roles

#### Test Role Switching
1. Open Profile screen (as dual-role user)
2. You should see role toggle buttons
3. Click "Traveler" button
4. **Expected**:
   - Active role switches to "traveler"
   - Redirected to Traveler Dashboard
   - All traveler features accessible

5. Go back to Profile
6. Click "Sender" button
7. **Expected**:
   - Active role switches to "sender"
   - Redirected to Sender Dashboard
   - All sender features accessible

### 3. Testing Package Management

#### Test Post Package Request
1. Login as sender (or switch to sender role)
2. Navigate to "Post Package Request" screen
3. Fill in package details:
   - Package Name
   - Description
   - Weight
   - Compensation
   - Origin Address (city, street, etc.)
   - Destination Address
   - Estimated Delivery Date
   - Package Type
   - Photos (optional)
4. Submit
5. **Expected**: 
   - Package created successfully
   - Appears in sender's package list
   - Available for travelers to see

#### Test View Package Requests
1. As a traveler, navigate to package requests list
2. **Expected**: See all active packages
3. Apply filters:
   - Location filter
   - Compensation range
   - Date range
4. **Expected**: Results filtered accordingly

#### Test Find Matching Trips for Package
1. As sender, select a package
2. Navigate to "Find Matching Trips"
3. **Expected**: 
   - See list of trips matching package route
   - Trips sorted by match score
   - Can see trip details and traveler info

### 4. Testing Trip Management

#### Test Post Trip
1. Login as traveler (or switch to traveler role)
2. Navigate to "Post Trip" screen
3. Fill in trip details:
   - Trip Name
   - Description
   - Origin Address
   - Destination Address
   - Departure Date
   - Arrival Date
   - Transport Mode
   - Available Space
   - Max Weight
   - Accepted Item Types
4. Submit
5. **Expected**:
   - Trip created successfully
   - Appears in traveler's trip list
   - Available for senders to see

#### Test View Available Trips
1. As sender, navigate to trips list
2. **Expected**: See all active trips
3. Apply filters:
   - Date
   - Origin/Destination city
   - Transport mode
4. **Expected**: Results filtered accordingly

### 5. Testing Booking System

#### Test Send Booking Request
1. As sender, find a matching trip for your package
2. Click on a trip
3. Click "Send Booking Request"
4. Add optional message
5. Submit
6. **Expected**:
   - Booking request created
   - Status: "pending"
   - Traveler receives notification

#### Test View Booking Requests (Traveler)
1. As traveler, navigate to booking requests
2. **Expected**: See all pending booking requests
3. View request details:
   - Package information
   - Sender information
   - Message
   - Compensation amount

#### Test Accept/Reject Booking
1. As traveler, view booking request
2. Click "Accept" or "Reject"
3. **Expected**:
   - If accepted: Status changes to "accepted", payment flow initiated
   - If rejected: Status changes to "rejected", sender notified

### 6. Testing Dashboards

#### Test Sender Dashboard
1. Login as sender (single role)
2. Navigate to Sender Dashboard
3. **Expected to see**:
   - Total packages count
   - Active bookings count
   - Pending bookings count
   - Recent packages
   - Quick actions (Post Package, etc.)

#### Test Traveler Dashboard
1. Login as traveler (single role)
2. Navigate to Traveler Dashboard
3. **Expected to see**:
   - Total trips count
   - Active bookings count
   - Pending bookings count
   - Total earnings
   - Recent trips
   - Quick actions (Post Trip, etc.)

#### Test Combined Dashboard
1. Login as dual-role user
2. Should automatically redirect to Combined Dashboard
3. **Expected to see**:
   - Role toggle at top (Sender/Traveler)
   - Sender stats section
   - Traveler stats section
   - Combined recent activity
   - Quick actions for both roles

### 7. Testing Navigation Flow

#### Test Home Screen Role Selection
1. Logout or clear app data
2. Open app (should show Home screen)
3. **Expected**: See "SELECT ROLE" card
4. Click "Traveler" or "Sender/Receiver"
5. **Expected**: Navigate to Profile Setup with selected role

#### Test Automatic Navigation
1. Complete profile setup
2. **Expected**: 
   - Single role → Redirected to appropriate dashboard
   - Dual role → Redirected to Combined Dashboard

#### Test Role-Based Navigation
1. As dual-role user, switch roles
2. **Expected**: 
   - Navigation updates based on active role
   - Appropriate features accessible
   - Dashboard reflects current role

### 8. Testing API Endpoints (Using Postman/Thunder Client)

#### Test Role Endpoints

**Get User Roles**
```
GET http://localhost:5000/api/role/:userId
```
**Expected Response**:
```json
{
  "message": "User roles retrieved successfully",
  "data": {
    "roles": ["sender", "traveler"],
    "activeRole": "sender",
    "profileComplete": true,
    "isDualRole": true
  }
}
```

**Switch Role**
```
PATCH http://localhost:5000/api/role/:userId/switch
Body: { "role": "traveler" }
```
**Expected Response**:
```json
{
  "message": "Role switched successfully",
  "data": {
    "userId": "...",
    "activeRole": "traveler",
    "roles": ["sender", "traveler"]
  }
}
```

**Add Role**
```
POST http://localhost:5000/api/role/:userId/add
Body: { "role": "traveler" }
```

#### Test Combined Dashboard
```
GET http://localhost:5000/api/dashboard/:userId
```
**Expected Response**:
```json
{
  "message": "Combined dashboard data retrieved successfully",
  "data": {
    "isDualRole": true,
    "activeRole": "sender",
    "roles": ["sender", "traveler"],
    "sender": {
      "stats": {
        "totalPackages": 5,
        "activeBookings": 2,
        "pendingBookings": 1,
        "totalEarnings": 150.00
      },
      "recentPackages": [...]
    },
    "traveler": {
      "stats": {
        "totalTrips": 3,
        "activeBookings": 1,
        "pendingBookings": 0,
        "totalEarnings": 200.00
      },
      "recentTrips": [...]
    },
    "recentActivity": [...]
  }
}
```

## 📡 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/send-otp` - Send OTP for phone verification
- `POST /api/auth/verify-otp` - Verify OTP
- `POST /api/auth/send-verification-email` - Send email verification
- `GET /api/auth/verify-email/:token` - Verify email

### Profile
- `POST /api/profile/setup` - Setup/update profile
- `GET /api/profile/:userId` - Get user profile
- `PATCH /api/profile/:userId` - Update profile

### Role Management
- `GET /api/role/:userId` - Get user roles
- `PATCH /api/role/:userId/switch` - Switch active role
- `POST /api/role/:userId/add` - Add role to user

### Dashboard
- `GET /api/dashboard/:userId` - Get combined dashboard data
- `GET /api/sender/:userId/dashboard` - Get sender dashboard
- `GET /api/traveler/:userId/dashboard` - Get traveler dashboard

### Packages
- `POST /api/packages` - Create package request
- `GET /api/packages` - Get all packages (with filters)
- `GET /api/packages/:packageId` - Get package details
- `GET /api/packages/:packageId/matching-trips` - Get matching trips

### Trips
- `POST /api/trips` - Create trip
- `GET /api/trips` - Get all trips (with filters)
- `GET /api/trips/:tripId` - Get trip details
- `GET /api/trips/:userId/matching-packages` - Get matching packages

### Bookings
- `POST /api/bookings/:userId` - Create booking request
- `GET /api/bookings/traveler/:userId` - Get traveler bookings
- `GET /api/bookings/sender/:userId` - Get sender bookings
- `PATCH /api/bookings/:bookingId/accept` - Accept booking
- `PATCH /api/bookings/:bookingId/reject` - Reject booking

## 📁 Project Structure

```
Safar/
├── Backend/
│   ├── config/
│   │   └── db.js                 # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js     # Authentication logic
│   │   ├── profileController.js # Profile management
│   │   ├── roleController.js     # Role switching
│   │   ├── combinedDashboardController.js # Combined dashboard
│   │   ├── packageController.js  # Package management
│   │   ├── tripController.js     # Trip management
│   │   ├── bookingController.js  # Booking management
│   │   └── ...
│   ├── models/
│   │   ├── User.js              # User model (with roles)
│   │   ├── Package.js           # Package model
│   │   ├── Trip.js              # Trip model
│   │   ├── BookingRequest.js    # Booking model
│   │   └── ...
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── profileRoutes.js
│   │   ├── roleRoutes.js        # Role management routes
│   │   ├── combinedDashboardRoutes.js
│   │   └── ...
│   ├── server.js                # Express server
│   └── package.json
│
└── Frontend/
    └── src/
        └── app/
            ├── (auth)/
            │   ├── LoginScreen.js
            │   ├── RegisterScreen.js
            │   └── OtpScreen.js
            └── (main)/
                ├── HomeScreen.js              # Role selection
                ├── ProfileScreen.js           # Role toggle
                ├── ProfileSetupScreen.js      # Profile setup
                ├── CombinedDashboardScreen.js # Dual role dashboard
                ├── SenderDashboardScreen.js
                ├── TravelerDashboardScreen.js
                ├── PostPackageRequestScreen.js
                ├── PostTripScreen.js
                └── ...
```

## 🔍 Common Issues & Solutions

### Issue: Cannot connect to backend from mobile device
**Solution**: 
- Use your computer's local IP address (not localhost)
- Ensure both devices are on same network
- Check firewall settings
- Verify backend server is running

### Issue: MongoDB connection error
**Solution**:
- Verify MongoDB is running
- Check MONGODB_URI in .env file
- For Atlas: Ensure IP is whitelisted

### Issue: Role switching not working
**Solution**:
- Verify user has multiple roles in database
- Check API endpoint is accessible
- Ensure userId is correct in API calls

### Issue: Combined Dashboard not showing
**Solution**:
- Verify user has `roles` array with multiple values
- Check `isDualRole` flag in API response
- Ensure navigation logic checks for dual role

## 📝 Testing Checklist

- [ ] User registration and login
- [ ] Email and phone verification
- [ ] Profile setup (single role)
- [ ] Adding second role
- [ ] Role switching via Profile screen
- [ ] Role switching via Home screen
- [ ] Post package request
- [ ] Post trip
- [ ] View packages with filters
- [ ] View trips with filters
- [ ] Find matching trips for package
- [ ] Find matching packages for trip
- [ ] Send booking request
- [ ] Accept/reject booking
- [ ] Sender dashboard functionality
- [ ] Traveler dashboard functionality
- [ ] Combined dashboard functionality
- [ ] Navigation flow
- [ ] API endpoints (via Postman)

## 🚀 Next Steps

To continue development, consider:
1. Implement notification system with role-based filtering
2. Add real-time messaging
3. Enhance matching algorithm with distance calculation
4. Add payment processing completion
5. Implement review and rating system
6. Add push notifications
7. Enhance UI/UX with animations
8. Add search functionality
9. Implement caching for better performance
10. Add analytics and reporting

## 📞 Support

For issues or questions:
1. Check the Common Issues section above
2. Review API endpoint documentation
3. Check server logs for errors
4. Verify database connections
5. Test API endpoints directly with Postman

---

**Happy Testing! 🎉**
