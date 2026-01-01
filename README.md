# 🍽️ Restaurant Promotion App - Complete MVP

A comprehensive restaurant promotion and loyalty system with SMS/push coupons, points tracking, POS integration, and automated campaigns.

## ✨ Features

### For Customers
- 📱 **Phone number login** (SMS OTP verification)
- 🎟️ **Receive digital coupons** via SMS and push notifications
- ⭐ **Earn points** on purchases and coupon redemptions
- 🎁 **Tiered rewards** (50pts = Free Drink, 100pts = Free Dessert, 300pts = $10 Off)
- 🎂 **Birthday & anniversary** promotions
- 📊 **Track points balance** and transaction history

### For Managers & Staff
- 🎯 **Create promotions** from templates (<30 seconds)
- 📅 **Schedule campaigns** with custom rules
- ⏰ **Time-window coupons** (lunch specials, happy hour)
- 🔄 **Override redemptions** before bill close
- 📈 **Performance analytics** (redemption rates, revenue impact)
- 👥 **Customer management** and points adjustments

### Technical Highlights
- ✅ **Single-use coupons** tied to phone numbers
- 🔒 **Coupon locking** at bill close (fraud prevention)
- 🔗 **POS integration** (Toast, Clover, or generic webhooks)
- 📧 **Provider-agnostic** SMS and push notifications
- 🌍 **Multi-location support** (separate profiles per location)
- 🤖 **Automated campaigns** (birthday, anniversary, expiration warnings)

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- Twilio account (for SMS)
- Firebase account (for push notifications)

### 1. Clone Repository
```bash
git clone <your-repo-url>
cd restaurant-promo-app
```

### 2. Database Setup
```bash
# Create database
createdb restaurant_promo

# Run schema
psql -d restaurant_promo -f docs/DATABASE_SCHEMA.sql
```

### 3. Backend Setup
```bash
cd backend
npm install
cp .env.example .env

# Edit .env with your credentials
nano .env

# Start server
npm run dev
```

Server runs at `http://localhost:3000`

### 4. Test API
```bash
# Health check
curl http://localhost:3000/health

# Send OTP
curl -X POST http://localhost:3000/api/v1/auth/send-otp \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"+15551234567","locationId":"<location-uuid>"}'
```

---

## 📁 Project Structure

```
restaurant-promo-app/
├── backend/
│   ├── config/
│   │   └── database.js          # PostgreSQL connection
│   ├── middleware/
│   │   └── auth.js               # JWT authentication
│   ├── routes/
│   │   ├── auth.js               # Login/signup endpoints
│   │   ├── coupons.js            # Coupon management
│   │   ├── points.js             # Points & rewards
│   │   ├── manager.js            # Manager operations
│   │   └── webhooks.js           # POS integration
│   ├── services/
│   │   ├── authService.js        # Phone OTP logic
│   │   ├── couponService.js      # Coupon generation/validation
│   │   ├── pointsService.js      # Points tracking
│   │   ├── notificationService.js # SMS/push notifications
│   │   └── providers/
│   │       ├── smsProviders.js   # Twilio, AWS SNS, etc.
│   │       └── pushProviders.js  # FCM, APNS, etc.
│   ├── jobs/
│   │   └── cron.js               # Scheduled tasks
│   ├── utils/
│   │   └── logger.js             # Winston logging
│   ├── server.js                 # Express app
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── customer-app/             # React Native (iOS/Android)
│   └── manager-dashboard/        # React web app
├── docs/
│   ├── DATABASE_SCHEMA.sql       # Complete DB schema
│   ├── API_DOCUMENTATION.md      # All API endpoints
│   ├── SETUP_GUIDE.md            # Deployment instructions
│   └── WORKFLOWS.md              # Process diagrams
└── README.md                     # This file
```

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [DATABASE_SCHEMA.sql](docs/DATABASE_SCHEMA.sql) | Complete PostgreSQL schema with tables, indexes, views |
| [API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md) | All REST API endpoints with examples |
| [SETUP_GUIDE.md](docs/SETUP_GUIDE.md) | Step-by-step deployment guide |
| [WORKFLOWS.md](docs/WORKFLOWS.md) | Visual workflow diagrams |

---

## 🎯 Use Cases

### Example 1: Daily Lunch Special
**Goal:** Drive lunch traffic with $2 off special

**Setup (Manager):**
1. Create promotion: "Lunch Special"
2. Discount: $2 off
3. Time window: 11am-2pm
4. Valid days: Monday-Friday
5. Points: 5 points per redemption
6. Expiration: Same day

**Result:**
- Coupons auto-issued at 11am daily
- SMS sent to all customers
- Valid only during lunch hours
- Auto-expires at 2pm
- 5 points awarded on redemption

### Example 2: Birthday Reward
**Goal:** Celebrate customer birthdays

**Setup (Admin):**
1. Create "Birthday" promotion template
2. Reward: Free dessert
3. Valid: ±14 days around birthday
4. Bonus points: 10

**Result:**
- System checks birthdays daily (6am)
- Auto-issues coupon on customer's birthday
- SMS: "Happy Birthday! Free dessert on us"
- Valid for 2 weeks
- 10 bonus points on redemption

### Example 3: Loyalty Rewards
**Goal:** Encourage repeat visits

**Setup (Admin):**
1. Configure reward tiers:
   - 50pts = Free Drink
   - 100pts = Free Dessert
   - 300pts = $10 Off
2. Points per dollar: 1
3. Points per coupon: 5

**Result:**
- Customer earns 1 point per $1 spent
- Bonus 5 points per coupon redeemed
- Auto-unlock rewards at milestones
- Push notification: "Reward unlocked!"
- Customer can claim when ready

---

## 🔧 Configuration

### SMS Providers Supported
- **Twilio** (recommended)
- **AWS SNS**
- **Vonage (Nexmo)**
- **Generic HTTP** (custom gateway)
- **Mock** (testing)

### Push Notification Providers
- **Firebase Cloud Messaging** (recommended)
- **Apple Push Notification Service**
- **Expo Push Notifications**
- **OneSignal**
- **Mock** (testing)

### POS Systems Supported
- **Toast POS** (webhook integration)
- **Clover POS** (webhook integration)
- **Generic/Manual** (REST API)
- Any POS with webhook capability

---

## 🔒 Security Features

✅ **JWT authentication** with secure tokens  
✅ **OTP verification** (10-minute expiration)  
✅ **Webhook signature verification**  
✅ **Rate limiting** (100 req/15min)  
✅ **SQL injection prevention** (parameterized queries)  
✅ **Single-use coupons** (database enforcement)  
✅ **Bill-close locking** (prevents fraud)  
✅ **Role-based access control** (customer/manager/admin)  

---

## 📊 Database Schema Highlights

### Key Tables
- **users** - Customers, managers, admins (phone-based auth)
- **coupons** - Individual coupon instances (single-use)
- **promotions** - Campaign definitions
- **points_ledger** - Immutable points transactions
- **rewards_tiers** - Point thresholds and rewards
- **notifications** - SMS/push delivery tracking
- **locations** - Multi-restaurant support

### Important Features
- Foreign key constraints for data integrity
- Indexes on frequently queried fields
- Audit logging for all transactions
- Auto-expiring coupons (cron job)
- Points balance calculated from ledger (accurate)

---

## 🧪 Testing

### Manual API Testing
```bash
# 1. Send OTP
curl -X POST http://localhost:3000/api/v1/auth/send-otp \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"+15551234567","locationId":"uuid"}'

# 2. Verify OTP
curl -X POST http://localhost:3000/api/v1/auth/verify-otp \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"+15551234567","code":"123456","locationId":"uuid"}'

# 3. Get coupons (use token from step 2)
curl http://localhost:3000/api/v1/coupons/my-coupons \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Webhook Testing
```bash
# Test coupon validation
curl -X POST http://localhost:3000/api/v1/webhooks/generic \
  -H "Content-Type: application/json" \
  -d '{
    "action": "validate_coupon",
    "couponCode": "ABC12XYZ"
  }'

# Test coupon redemption
curl -X POST http://localhost:3000/api/v1/webhooks/generic \
  -H "Content-Type: application/json" \
  -d '{
    "action": "redeem_coupon",
    "couponCode": "ABC12XYZ",
    "transactionId": "pos-12345",
    "amount": 25.50
  }'
```

---

## 🚢 Deployment

### Production Checklist
- [ ] Set strong `JWT_SECRET` (256-bit random key)
- [ ] Configure production database (managed PostgreSQL)
- [ ] Set up SSL/HTTPS (Let's Encrypt or cloud provider)
- [ ] Configure SMS provider (Twilio production account)
- [ ] Set up push notifications (Firebase production project)
- [ ] Configure POS webhooks (production URLs)
- [ ] Set `NODE_ENV=production`
- [ ] Enable database SSL (`DB_SSL=true`)
- [ ] Configure CORS for specific domains
- [ ] Set up logging/monitoring (CloudWatch, Datadog, etc.)
- [ ] Schedule database backups
- [ ] Test disaster recovery

### Deployment Platforms
- **Heroku** - Quick deployment (see SETUP_GUIDE.md)
- **AWS** - Scalable production (EC2 + RDS)
- **Google Cloud** - Cloud Run + Cloud SQL
- **DigitalOcean** - App Platform + Managed DB
- **Docker** - Containerized deployment

---

## 📈 Scaling Considerations

### For High Traffic
- Use connection pooling (already configured)
- Add Redis for caching (sessions, coupon validation)
- Implement read replicas (PostgreSQL)
- Use CDN for static assets
- Queue notifications (Bull/Redis)
- Horizontal scaling (multiple API instances)

### For Multiple Locations
- Already supported (location_id in database)
- Consider separate databases per region
- Use geo-distributed infrastructure
- Implement location-based routing

---

## 🤝 Contributing

This is a complete MVP ready for customization. Key areas to extend:

1. **Frontend** - Build customer app and manager dashboard
2. **Advanced Promotions** - Combo deals, BOGO, tiered discounts
3. **Analytics Dashboard** - Revenue impact, customer insights
4. **Referral System** - Friend referrals with rewards
5. **Social Sharing** - Share deals on social media
6. **Advanced POS Integration** - Direct API integration vs webhooks
7. **Email Notifications** - Complement SMS/push
8. **Multi-language Support** - i18n for international use

---

## 📝 License

MIT License - feel free to use and modify for your restaurant!

---

## 💬 Support

For questions or issues:
1. Check [API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md)
2. Review [WORKFLOWS.md](docs/WORKFLOWS.md)
3. See logs: `tail -f logs/combined.log`
4. Open an issue on GitHub

---

## 🎉 Credits

Built with:
- **Node.js** & **Express** - Backend API
- **PostgreSQL** - Database
- **React Native** - Mobile app
- **Twilio** - SMS delivery
- **Firebase** - Push notifications
- **Winston** - Logging
- **JWT** - Authentication

---

**Ready to launch your restaurant promotion system! 🚀**
