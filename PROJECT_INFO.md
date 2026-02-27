# EcoKilo - Circular Economy Platform

A modern, interactive web application that connects households with recyclers to exchange plastic waste for money and rewards.

## 🌟 Features

### 🏠 Home Dashboard
- **Total Earnings Card** - Display cumulative earnings from recycling
- **Green Score** - Eco score with progress bar (0-1000 points)
- **Impact Dashboard** - Beautiful visual representation of environmental impact:
  - Plastic Recycled (kg) with animated counter
  - CO₂ Saved (kg) with animated counter
  - Trees Equivalent with animated counter
- **Rewards & Badges** - Bronze, Silver, Gold badges with achievement tracking
- **Help & Support** - Quick access to support chat
- **Dark Mode Toggle** - Switch between light and dark themes
- **Notifications** - Bell icon for alerts

### 📸 Add Waste Screen
- **Photo Upload** - Camera and gallery upload options
- **Waste Type Selection** - Grid layout for selecting:
  - Plastic Bottles (₹30/kg)
  - Plastic Bags (₹20/kg)
  - Mixed Waste (₹25/kg)
  - Other (₹22/kg)
- **Weight Estimate** - Input field with AI suggestion
- **Real-time Validation** - Continue button enabled when all fields are filled

### 💰 Price Estimation Screen
- **Estimated Amount Display** - Large, highlighted amount card
- **Calculation Breakdown** - Shows rate × weight formula
- **Waste Details Summary** - Review waste type, weight, and rate
- **Navigation** - Continue to schedule pickup or go back to edit

### 📅 Schedule Pickup Screen
- **Date Picker** - Calendar input with minimum date validation
- **Time Slot Selector** - Four time slots to choose from:
  - 9:00 AM - 11:00 AM
  - 11:00 AM - 1:00 PM
  - 2:00 PM - 4:00 PM
  - 4:00 PM - 6:00 PM
- **Address Auto-fill** - Pre-populated address with map icon
- **Pickup Summary** - Review all details before confirmation
- **Confirm Pickup** - Submit request with toast notification

### 📦 Requests Screen
- **Active Requests** - List of ongoing pickups with status badges
- **Completed Requests** - History of completed pickups
- **Status Indicators**:
  - Pending (Yellow)
  - Accepted (Blue)
  - On the Way (Purple)
  - Completed (Green)
- **Request Cards** - Show waste type, date, weight, amount, and time
- **Empty State** - Friendly message when no requests exist
- **Clickable Cards** - Navigate to detailed tracking view

### 🚚 Request Details / Tracking Screen
- **Status Stepper** - Visual progress tracker with 4 stages
- **Waste Details** - Estimated vs actual weight comparison
- **Pickup Details** - Date, time slot, and address
- **Recycler Information** - Name and phone number
- **Call Functionality** - Direct phone link to recycler
- **Live Status Updates** - Dynamic messages based on current status
- **Completion Celebration** - Success message with reward points

### 🪙 Rewards Screen
- **Points Balance** - Large display of current reward points
- **Badge System** - Four achievement levels:
  - Eco Starter (Bronze) - 100 points
  - Green Warrior (Silver) - 500 points
  - Eco Champion (Gold) - 1000 points
  - Planet Saver (Platinum) - 2000 points
- **Progress Tracking** - Visual progress bars for locked badges
- **Redeem Rewards** - Multiple coupon options:
  - ₹50 Amazon Voucher (500 points)
  - ₹100 Grocery Voucher (1000 points)
  - ₹200 Shopping Voucher (2000 points)
  - Plant a Tree (300 points)
- **Leaderboard** - Top 5 users with rankings and points
- **Current User Highlight** - Your position highlighted in leaderboard

### 👤 Profile Screen
- **Profile Card** - Avatar, name, email, and phone
- **Edit Profile** - Modal dialog for updating information
- **Stats Display**:
  - Green Score
  - Total Recycled (kg)
  - Total Earnings (₹)
- **Wallet Balance** - Large card showing available balance
- **Withdraw Function** - Button to withdraw to bank
- **Menu Items**:
  - Transaction History
  - Pickup History
  - Saved Addresses
  - Payment Methods
  - Settings
- **Preferences**:
  - Dark Mode Toggle
  - Notifications Toggle
  - Email Updates Toggle
- **Logout Button** - Red outlined button

### 🎨 Design Features
- **Eco-Friendly Theme** - Green, white, and blue color palette
- **Rounded Cards** - Modern card-based UI with soft shadows
- **Smooth Animations** - Motion animations on hover and tap
- **Responsive Design** - Mobile-first approach, max-width container
- **Bottom Navigation** - Fixed navigation with 5 tabs
- **Gradient Backgrounds** - Beautiful gradient overlays
- **Interactive Elements** - Hover effects and click animations
- **Toast Notifications** - User feedback for actions
- **Loading States** - Skeleton loaders where applicable

## 🛠️ Technical Stack

- **React** - Component-based architecture
- **React Router** - Data mode routing with nested routes
- **TypeScript** - Type-safe code
- **Tailwind CSS** - Utility-first styling
- **Motion (Framer Motion)** - Smooth animations
- **Lucide React** - Icon library
- **Radix UI** - Accessible component primitives
- **Sonner** - Toast notifications
- **Context API** - Global state management

## 📱 Navigation Structure

```
/ (Home)
/add-waste (Add Waste)
/price-estimation (Price Estimation)
/schedule-pickup (Schedule Pickup)
/requests (Requests List)
/request/:id (Request Details)
/rewards (Rewards)
/profile (Profile)
```

## 🎯 Key Interactions

1. **Add Waste Flow**:
   Home → Add Waste → Price Estimation → Schedule Pickup → Requests

2. **Track Request**:
   Requests → Click Request Card → View Detailed Tracking

3. **Redeem Rewards**:
   Rewards → Select Coupon → Redeem (if enough points)

4. **Edit Profile**:
   Profile → Edit Icon → Modal Dialog → Save Changes

5. **View Impact**:
   Home → Impact Dashboard → Animated Counters

## 💡 Features Highlights

- **Gamification** - Badges, leaderboard, and reward points
- **Real-time Updates** - Dynamic status tracking
- **AI Suggestions** - Weight estimation from photo upload
- **Eco Tracking** - Environmental impact visualization
- **User Engagement** - Multiple reward redemption options
- **Accessibility** - Keyboard navigation and screen reader support

## 🌱 Environmental Impact Calculation

- **CO₂ Saved** = Plastic Recycled × 2.8
- **Trees Equivalent** = Plastic Recycled ÷ 10

## 🎁 Reward System

- Earn points based on amount earned (50% conversion)
- Unlock badges at different point thresholds
- Redeem points for various coupons and benefits
- Compete on leaderboard with other users

---

Built with ❤️ for a greener planet 🌍
