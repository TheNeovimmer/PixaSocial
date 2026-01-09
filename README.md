# 🎨 PixaSocial

<div align="center">

![PixaSocial](https://img.shields.io/badge/PixaSocial-Social%20Media%20Management-blue?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-14.0-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-18.2-blue?style=for-the-badge&logo=react)
![MongoDB](https://img.shields.io/badge/MongoDB-7.3-green?style=for-the-badge&logo=mongodb)
![Node.js](https://img.shields.io/badge/Node.js-18.17.1-green?style=for-the-badge&logo=node.js)

**A comprehensive social media management platform for creating, editing, and scheduling posts across multiple platforms**

[Features](#-features) • [Installation](#-installation) • [Configuration](#-configuration) • [Usage](#-usage) • [Tech Stack](#-tech-stack)

---

</div>

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Environment Variables](#-environment-variables)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

## 🎯 Overview

**PixaSocial** is a powerful, all-in-one social media management platform that enables users to create, edit, and schedule content across multiple social media platforms. With built-in image and video editing capabilities, AI-powered content generation, and seamless integration with major social networks, PixaSocial streamlines your social media workflow.

### Key Highlights

- ✨ **Multi-Platform Support**: Manage Facebook, Instagram, LinkedIn, Pinterest, and Twitter from one dashboard
- 🎨 **Built-in Editor**: Advanced image and video editing tools powered by Fabric.js
- 🤖 **AI Integration**: Leverage OpenAI for content generation and optimization
- 📅 **Smart Scheduling**: Schedule posts with timezone support and calendar view
- 📊 **Analytics Dashboard**: Track your social media performance with detailed insights
- ☁️ **Cloud Storage**: Seamless integration with AWS S3 for media management

## ✨ Features

### 🎨 Content Creation
- **Rich Media Editor**: Create stunning visuals with advanced editing tools
- **Image Editor**: Filters, effects, text overlays, shapes, and drawing tools
- **Video Editor**: Edit and enhance video content
- **Template System**: Pre-designed templates for quick content creation
- **Media Library**: Organize and manage your media assets

### 📱 Social Media Integration
- **Multi-Account Management**: Connect and manage multiple social media accounts
- **Platform Support**:
  - 📘 Facebook
  - 📷 Instagram
  - 💼 LinkedIn
  - 📌 Pinterest
  - 🐦 Twitter
- **Bulk Posting**: Post to multiple platforms simultaneously
- **Platform-Specific Optimization**: Tailor content for each platform

### 📅 Scheduling & Automation
- **Calendar View**: Visual calendar interface for managing scheduled posts
- **Timezone Support**: Schedule posts according to your target audience's timezone
- **Recurring Posts**: Set up recurring content schedules
- **Auto-Posting**: Automated posting via cron jobs

### 🤖 AI-Powered Features
- **Content Generation**: Generate engaging captions and content using OpenAI
- **Content Optimization**: AI-powered suggestions for better engagement

### 📊 Analytics & Insights
- **Dashboard Analytics**: Comprehensive overview of your social media performance
- **Post Statistics**: Track engagement metrics across platforms
- **Visual Charts**: Interactive charts and graphs for data visualization

### 👥 User Management
- **Role-Based Access**: Admin and user roles with different permissions
- **User Profiles**: Customizable user profiles and settings
- **Team Collaboration**: Manage team members and their access

## 🛠 Tech Stack

### Frontend
- **Next.js 14.0** - React framework with SSR
- **React 18.2** - UI library
- **Redux** - State management
- **Zustand** - Lightweight state management
- **Bootstrap 5** - CSS framework
- **Fabric.js** - Canvas manipulation for image editing
- **Chart.js** - Data visualization
- **FullCalendar** - Calendar component

### Backend
- **Node.js 18.17.1** - Runtime environment
- **Next.js API Routes** - Serverless API endpoints
- **MongoDB** - Database (via Mongoose)
- **JWT** - Authentication
- **Bcrypt** - Password hashing

### Services & Integrations
- **AWS S3** - Cloud storage for media files
- **OpenAI API** - AI content generation
- **Pexels API** - Stock images
- **Nodemailer** - Email notifications
- **Puppeteer** - Browser automation

### Development Tools
- **ESLint** - Code linting
- **Multer** - File upload handling
- **Moment.js** - Date manipulation
- **Axios** - HTTP client

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** v18.17.1 or higher
- **npm** or **yarn** package manager
- **MongoDB** database (local or cloud instance)
- **AWS Account** (for S3 storage)
- **Social Media App Credentials**:
  - Facebook App ID & Secret
  - LinkedIn Client ID & Secret
  - Pinterest App ID & Secret
  - Twitter API credentials

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/TheNeoivmmer/PixaSocial.git
   cd PixaSocial
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   # Copy the configuration template
   # Edit next.config.js with your credentials
   ```

4. **Configure the application**
   - Update `next.config.js` with your API keys and credentials
   - Set up MongoDB connection string
   - Configure AWS S3 bucket details

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   ```
   http://localhost:3016
   ```

## ⚙️ Configuration

### Environment Setup

Edit `next.config.js` and configure the following:

#### Database Configuration
```javascript
DB_URL: 'mongodb://localhost:27017/pixasocial'
// or
DB_URL: 'mongodb+srv://username:password@cluster.mongodb.net/pixasocial'
```

#### AWS S3 Configuration
```javascript
ACCESS_KEY_ID: 'your-aws-access-key',
SECRET_ACCESS_KEY: 'your-aws-secret-key',
REGION: 'us-east-1',
BUCKET_NAME: 'pixasocial',
S3_PATH: 'uploads/'
```

#### Social Media API Credentials
```javascript
// Facebook
FACEBOOK_APP_ID: 'your-facebook-app-id',
FACEBOOK_SECRET_KEY: 'your-facebook-secret',
FACEBOOK_REDIRECT_URL: 'http://localhost:3016/social/facebook'

// LinkedIn
LINKEDIN_CLIENT_ID: 'your-linkedin-client-id',
LINKEDIN_SECRET_KEY: 'your-linkedin-secret',
LINKEDIN_REDIRECT_URL: '/social/linkedin'

// Pinterest
PINTEREST_APP_ID: 'your-pinterest-app-id',
PINTEREST_SECRET_KEY: 'your-pinterest-secret',
PINTEREST_REDIRECT_URL: '/api/social-pintrest'
```

#### OpenAI Configuration
```javascript
OPENAI_API_KEY: 'your-openai-api-key'
```

#### Email Configuration (Mandrill)
```javascript
MANDRILL_KEY: 'your-mandrill-api-key',
MANDRILL_EMAIL: 'your-email@domain.com'
```

#### JWT Configuration
```javascript
TOKEN_SECRET: 'your-secret-key',
TOKEN_LIFE: '24h'
```

## 💻 Usage

### Development Mode
```bash
npm run dev
```
Runs the application in development mode with hot-reload enabled.

### Production Build
```bash
npm run build
npm start
```
Creates an optimized production build and starts the server.

### Linting
```bash
npm run lint
```
Runs ESLint to check code quality.

## 📁 Project Structure

```
PixaSocial/
├── public/                 # Static assets
│   ├── assets/            # Images, videos, icons
│   └── uploads/           # User uploads
├── src/
│   ├── components/        # React components
│   │   ├── common/        # Common UI components
│   │   ├── editor/        # Editor configuration
│   │   ├── imageEditor/   # Image editing tools
│   │   ├── post/          # Post creation components
│   │   └── utils/         # Utility functions
│   ├── pages/             # Next.js pages
│   │   ├── api/           # API routes
│   │   │   ├── models/    # MongoDB models
│   │   │   └── lib/       # API utilities
│   │   ├── admin/         # Admin dashboard pages
│   │   ├── auth/          # Authentication pages
│   │   └── social/        # Social media integration pages
│   ├── redux/             # Redux store configuration
│   ├── zu_store/          # Zustand store
│   └── styles/            # Global styles
├── server.js              # Custom Next.js server
├── next.config.js         # Next.js configuration
└── package.json           # Dependencies
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Posts
- `GET /api/post` - Get all posts
- `POST /api/post` - Create a new post
- `PUT /api/post/:id` - Update a post
- `DELETE /api/post/:id` - Delete a post

### Media
- `POST /api/media` - Upload media files
- `GET /api/media` - Get media files
- `DELETE /api/media/:id` - Delete media file

### Social Media
- `GET /api/social` - Get connected social accounts
- `POST /api/social` - Connect social account
- `DELETE /api/social/:id` - Disconnect social account

### Dashboard
- `GET /api/dashboard` - Get dashboard statistics

### Templates
- `GET /api/templates` - Get all templates
- `POST /api/templates` - Create template
- `PUT /api/templates/:id` - Update template

## 🔐 Environment Variables

The application uses environment variables defined in `next.config.js`. Key variables include:

- `DB_URL` - MongoDB connection string
- `TOKEN_SECRET` - JWT secret key
- `OPENAI_API_KEY` - OpenAI API key
- `ACCESS_KEY_ID` - AWS access key
- `SECRET_ACCESS_KEY` - AWS secret key
- `BUCKET_NAME` - S3 bucket name
- Social media API credentials (Facebook, LinkedIn, Pinterest)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow the existing code style
- Write meaningful commit messages
- Add comments for complex logic
- Test your changes thoroughly
- Update documentation as needed

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**TheNeoivmmer**

- GitHub: [@TheNeoivmmer](https://github.com/TheNeoivmmer)
- Project Link: [https://github.com/TheNeoivmmer/PixaSocial](https://github.com/TheNeoivmmer/PixaSocial)

---

<div align="center">

**Made with ❤️ by TheNeoivmmer**

⭐ Star this repo if you find it helpful!

</div>
