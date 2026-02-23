# 🎯 Admin Panel - Quick Start Guide

## Overview
Zevon website now has a **separate admin panel** with secure authentication to manage products, prices, and view customer messages.

---

## 🔐 Admin Portal Access

### Login Credentials
- **URL:** `admin.html`
- **Username:** `admin`
- **Password:** `zevon123`

### Access Steps:
1. Open `admin.html` in your browser
2. Or click **"Admin Panel"** link in the website footer
3. Enter credentials and login

---

## 📊 Admin Panel Features

### 1. Dashboard
- **Total Products Count** - Display all active products
- **Messages Count** - View pending customer inquiries
- **Total Inventory Value** - Calculate total worth of all products
- **Quick Stats** - Categories, average price, and more

### 2. Product Management
#### Add New Product:
- Enter Product Name
- Select Category (Car Frames / Jewelry / Gift Sets)
- Set Price (₹)
- Add Description
- Click "Add Product"

#### Edit Product:
- Click **Edit** button next to any product
- Update details in modal popup
- Save changes

#### Delete Product:
- Click **Delete** button next to any product
- Confirm deletion

#### Product List:
- View all products in a table
- Filter by category (on products.html)
- See real-time price updates

### 3. Customer Messages
- View all customer inquiries from contact form
- See Name, Email, Message, and Timestamp
- Delete messages as needed
- Messages automatically saved in real-time

### 4. Settings
- **Change Password** - Update admin credentials
- **Store Information** - Edit:
  - Store Name
  - Email Address
  - Location
  - Phone Number
  - Instagram Handle

---

## 🔄 How Data Flows

### Products Management:
```
Admin Panel → Add/Edit/Delete Products → Stored in Browser localStorage
                                         ↓
Admin Dashboard shows stats → Products page displays all items → Home page shows sample
```

### Customer Messages:
```
Customer fills Contact Form → Message saved to localStorage
                           ↓
Admin Panel → Messages section → View and manage messages
```

---

## 💾 Data Storage

All data is stored in **Browser Local Storage** (automatically):
- ✅ Products data
- ✅ Customer messages
- ✅ Admin credentials
- ✅ Store information

**Note:** Data persists as long as browser cache is not cleared.

---

## 🛠️ Customization

### Change Default Credentials:
1. Login to admin panel
2. Go to **Settings** → **Change Password**
3. Enter current password and new password
4. Save changes

### Update Store Details:
1. Go to **Settings** → **Store Information**
2. Edit any field
3. Click "Save Changes"

---

## 📱 Mobile Responsive

The admin panel is fully responsive:
- ✅ Desktop computers
- ✅ Tablets
- ✅ Mobile phones

---

## ⚡ Key Features

- **Real-time Updates** - Changes appear instantly
- **No Database Required** - Uses browser storage
- **Automatic Backups** - Data persists between sessions
- **Easy to Use** - Intuitive interface
- **Secure Authentication** - Protected admin access
- **Product Images** - Auto-assigned based on category

---

## 🔒 Security Notes

⚠️ **Important:**
- This is a demo admin panel using browser localStorage
- For production, consider:
  - Backend database (MongoDB, PostgreSQL, etc.)
  - Encrypted password storage
  - Multi-factor authentication
  - Access logs and audit trails

---

## 📋 Admin Checklist

### First Login:
- [ ] Change default password
- [ ] Update store information
- [ ] Add first batch of products

### Daily Tasks:
- [ ] Check customer messages
- [ ] Review new inquiries
- [ ] Update product prices if needed
- [ ] Monitor inventory

### Weekly Tasks:
- [ ] Add seasonal products
- [ ] Remove out-of-stock items
- [ ] Update product descriptions
- [ ] Respond to customer messages

---

## 🐛 Troubleshooting

### Lost Admin Access?
**Clear browser cache and use default credentials again**

### Products Not Showing?
**Refresh the page or clear browser cache**

### Messages Disappearing?
**Login to admin panel → Messages → Messages are saved there**

---

## 📞 Support

For issues or feature requests:
- Email: zevon.gift@gmail.com
- Instagram: @_zevon._8

---

## 📝 File Structure

```
zevon.in/
├── index.html              (Home page)
├── products.html           (Product catalog)
├── admin.html              (Admin login page)
├── admin-dashboard.html    (Admin panel)
├── styles.css              (Main styling)
├── script.js               (Shared scripts)
└── README.md               (This file)
```

---

**Last Updated:** February 23, 2026
**Version:** 1.0 - Admin Panel Edition
