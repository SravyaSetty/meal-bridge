# Meal Bridge 🍽️

A full-stack food donation platform connecting donors with those in need, reducing food waste and fighting hunger.

## 🌟 Features

- **Donate Food**: Share surplus food with detailed information and images
- **Find Donations**: Search for available food donations by locality
- **Email Notifications**: Automatic email delivery of donor contact details
- **Image Management**: Cloudinary integration for food images
- **Responsive Design**: Beautiful UI with Bootstrap and Framer Motion animations

## 🛠️ Tech Stack

### Frontend
- React 18
- React Router v6
- Framer Motion (animations)
- Bootstrap 5
- Axios

### Backend
- Node.js & Express
- MongoDB (Mongoose)
- Cloudinary (image storage)
- Nodemailer (email service)
- Multer (file uploads)

## 📋 Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account
- Cloudinary account
- Gmail account with App Password enabled

## 🚀 Installation

### 1. Clone the repository
```bash
git clone https://github.com/SravyaSetty/meal-bridge.git
cd meal-bridge
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory (use `.env.example` as template):
```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password
RECIPIENT_EMAIL=your_email@gmail.com
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
```

### 4. Run the Application

**Backend** (from `backend` directory):
```bash
npm run dev
```
Server will run on `http://localhost:5000`

**Frontend** (from `frontend` directory):
```bash
npm run dev
```
App will run on `http://localhost:5173`

## 📁 Project Structure

```
meal-bridge/
├── backend/
│   ├── controllers/
│   │   ├── donationController.js
│   │   └── helpController.js
│   ├── models/
│   │   └── Donation.js
│   ├── routes/
│   │   ├── donationRoutes.js
│   │   └── helpRoutes.js
│   ├── utils/
│   │   └── cloudinary.js
│   ├── .env.example
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   └── package.json
└── README.md
```

## 🔑 Environment Variables

### Backend `.env`
- `MONGO_URI`: MongoDB connection string
- `PORT`: Server port (default: 5000)
- `CLOUDINARY_CLOUD_NAME`: Cloudinary cloud name
- `CLOUDINARY_API_KEY`: Cloudinary API key
- `CLOUDINARY_API_SECRET`: Cloudinary API secret
- `EMAIL_USER`: Gmail address for sending emails
- `EMAIL_PASS`: Gmail App Password
- `RECIPIENT_EMAIL`: Email to receive help queries

## 📧 Setting up Gmail App Password

1. Enable 2-Step Verification on your Google Account
2. Go to [App Passwords](https://myaccount.google.com/apppasswords)
3. Select "Mail" and "Other" (custom name)
4. Copy the generated 16-character password
5. Use this password in `EMAIL_PASS`

## 🎨 Features in Detail

### Donation Flow
1. Donor fills out form with food details and uploads image
2. Image is uploaded to Cloudinary
3. Donation is saved to MongoDB with locality info
4. Donation appears in public listings

### Acceptance Flow
1. Receiver finds donation by locality
2. Clicks "Accept" and provides email
3. System sends donor contact details via email
4. Donation is removed from listings
5. Image is deleted from Cloudinary

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the ISC License.

## 👤 Author

**Sravya Setty**
- GitHub: [@SravyaSetty](https://github.com/SravyaSetty)

## 🙏 Acknowledgments

- Built with ❤️ to reduce food waste and help communities
- Inspired by the need to connect food donors with those in need
