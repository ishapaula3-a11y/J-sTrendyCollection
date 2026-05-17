# J's Trendy Collection - E-Commerce Website

## 🎯 Project Overview

A complete, user-friendly e-commerce website for selling personalized souvenirs and gifts. This project is organized, easy to navigate, and ready to deploy.

**Current Date:** 2026-05-17  
**Owner:** Jemaica Lumigue Andilabina

---

## 📁 Project Structure

```
J-sTrendyCollection/
├── index.html                    # Home page with slider
├── README.md                     # This documentation
│
├── css/                          # All stylesheets
│   ├── home.css
│   ├── product.css
│   ├── eachproduct.css
│   ├── sixproducts.css
│   ├── checkout.css
│   ├── form.css
│   ├── login.css
│   ├── contact.css
│   ├── admin-style.css
│   └── thanku.css
│
├── js/                           # JavaScript files
│   ├── jquery-3.7.1.min.js
│   └── slider.js
│
├── pages/                        # Main pages
│   ├── home.html
│   ├── product.html
│   ├── contactus.html
│   ├── login.html
│   ├── thanku.html
│   ├── checkout.html
│   └── admin.html
│
├── products/                     # Product category pages
│   ├── mug.html
│   ├── mug1.html through mug3.html
│   ├── bag.html
│   ├── bag1.html through bag3.html
│   ├── giftset.html
│   ├── gift1.html through gift3.html
│   ├── keychain.html
│   ├── key1.html through key3.html
│   ├── hairclip.html
│   ├── hair1.html through hair3.html
│   ├── snack.html
│   └── snack1.html through snack3.html
│
├── orders/                       # Order form pages
│   ├── orderform.html
│   └── form1.html through form17.html
│
├── admin/                        # Admin pages
│   ├── admin.html
│   ├── view.html
│   ├── transactions.html
│   └── reports.html
│
└── images/                       # Image assets
    ├── logo.jpg
    ├── images1.png through images10c.jpg
    └── contact photo.png
```

---

## 🎨 Color Scheme

- **Primary Background:** `#f8ede3` (Light Nude)
- **Secondary Background:** `#e7d3c1` (Darker Nude)
- **Header/Accent:** `#d6b8a2` (Medium Brown)
- **Dark Accent:** `#8b5e3c` (Warm Brown)
- **Text Dark:** `#4a2f1d` (Very Dark Brown)
- **Text Medium:** `#333` (Dark Gray)

---

## 📊 How to Use This Website

### For Customers:

1. **Browse Home Page** (`index.html`)
   - View image slider with featured products
   - Navigate to Products, Contact Us, or Login

2. **Browse Products**
   - View product categories:
     - Mugs (`products/mug.html`)
     - Bags (`products/bag.html`)
     - Gift Sets (`products/giftset.html`)
     - Keychains (`products/keychain.html`)
     - Hair Clips (`products/hairclip.html`)
     - Snacks (`products/snack.html`)

3. **Select Product**
   - View details, price, stock
   - Enter quantity
   - Click "Buy" to proceed

4. **Checkout** (`checkout.html`)
   - Enter billing information
   - Select payment method
   - Submit order

5. **Confirmation** (`thanku.html`)
   - See thank you message
   - Expected delivery: 3-5 days

### For Admin:

1. **Login** (`pages/login.html`)
   - Access admin dashboard

2. **Admin Dashboard** (`admin/admin.html`)
   - View Products (`admin/view.html`)
   - View Transactions (`admin/transactions.html`)
   - View Reports (`admin/reports.html`)

---

## 🛍️ Product Categories

### 1. Mugs
- Customized Mug Picture (₱200)
- Customized Mug Name (₱150)
- Customized Mug Calendar (₱100)

### 2. Bags
- Customized Name Bag (₱400)
- Customized Name Pouch (₱150)
- Customized Transparent Bag (₱250)

### 3. Gift Sets
- Giftset Customized (₱250)
- Giftset Refreshing (₱200)
- Giftset Perfume (₱300)

### 4. Keychains
- Sea Keychain (₱70)
- Travel Keychain (₱100)
- Photo Keychain (₱40)

### 5. Hair Clips
- Sea Clamp (₱150)
- Flower Clip (₱50)
- Customized Name Clip (₱70)

### 6. Snacks
- Kiddie Snacks (₱100)
- Cookies (₱100)
- Chocolate (₱120)

---

## 🔧 Setup Instructions

### 1. **Clone the Repository**
```bash
git clone https://github.com/ishapaula3-a11y/J-sTrendyCollection.git
cd J-sTrendyCollection
```

### 2. **Add Product Images**
Create or add these images to `/images` folder:
```
- logo.jpg (120x120px)
- images1.png through images4.jpg (slider)
- images5a.jpg, 5b.jpg, 5c.jpg (mugs)
- images6a.jpg, 6b.jpg, 6c.jpg (gift sets)
- images7a.jpg, 7b.jpg, 7c.jpg (bags)
- images8a.jpg, 8b.jpg, 8c.jpg (keychains)
- images9a.jpg, 9b.jpg, 9c.jpg (hair clips)
- images10a.jpg, 10b.jpg, 10c.jpg (snacks)
- contact photo.png (owner photo)
```

### 3. **Testing**
- Open `index.html` in web browser
- Test navigation between pages
- Test product ordering flow
- Test admin login

### 4. **Database Setup** (Optional)
- Currently uses static HTML forms
- To make it dynamic, add backend (PHP, Node.js, etc.)
- Connect checkout forms to database

---

## 📋 Page Structure

| Page | Purpose | Location |
|------|---------|----------|
| Home | Landing page with slider | `index.html` |
| Products | Main products page | `pages/product.html` |
| Product Categories | Category browsing | `products/` folder |
| Product Details | Individual product info | `products/mug1.html` etc. |
| Order Forms | Order summary | `orders/form1.html` - `form17.html` |
| Checkout | Billing information | `pages/checkout.html` |
| Thank You | Order confirmation | `pages/thanku.html` |
| Contact Us | Owner contact info | `pages/contactus.html` |
| Login | Admin access | `pages/login.html` |
| Admin Dashboard | Admin control panel | `admin/admin.html` |
| View Products | Product management | `admin/view.html` |
| Transactions | Order management | `admin/transactions.html` |
| Reports | Sales reports | `admin/reports.html` |

---

## ✨ Features

✅ **Responsive Design** - Works on desktop and mobile  
✅ **Image Slider** - Automatic product carousel  
✅ **Product Categories** - Organized by type  
✅ **Shopping Cart Flow** - Browse → Select → Checkout  
✅ **Admin Panel** - View products, transactions, and reports  
✅ **Contact Page** - Owner information and social links  
✅ **Clean Navigation** - Easy menu structure  
✅ **Professional Styling** - Warm, inviting color scheme  

---

## 🔐 Admin Access

**Login Page:** `pages/login.html`  
**Default Credentials:** (Set up in backend)
- Username: (configured by admin)
- Password: (configured by admin)

**Note:** Currently form-based; requires backend implementation for actual authentication.

---

## 📞 Contact Information

**Owner:** Jemaica Lumigue Andilabina  
**Email:** andilabina.jemaica@email.com  
**Facebook:** Jemaica Andilabina  
**Address:** #32 Purok 3, Oroquieta City, 7207 Misamis Occidental, Philippines  

---

## 📄 Copyright

Copyright 2026 | All Rights Reserved | Jemaica Andilabina

---

## 🚀 Future Enhancements

- [ ] Backend database integration (PHP/MySQL or Node.js/MongoDB)
- [ ] Real payment gateway (Stripe, PayPal, GCash)
- [ ] User accounts and order history
- [ ] Shopping cart functionality
- [ ] Email notifications for orders
- [ ] Inventory management system
- [ ] Customer reviews and ratings
- [ ] Search functionality
- [ ] Mobile app
- [ ] Multi-language support

---

## 📧 Support

For questions or issues, contact the owner at: **andilabina.jemaica@email.com**

---

## 💡 Tips for Customization

### Change Colors:
Edit CSS files and update color values:
```css
/* Example: Change primary background color */
body {
    background: linear-gradient(to right, #f8ede3, #e7d3c1);
}
```

### Update Product Info:
Edit individual product HTML files in `/products` folder

### Add New Products:
1. Create new HTML file in `/products` folder
2. Create order form in `/orders` folder
3. Add image to `/images` folder
4. Update category page with link to new product

### Update Contact Info:
Edit `pages/contactus.html` with new information

---

## ⚠️ Important Notes

1. **Images Required:** Website needs product images to display properly
2. **Backend Required:** For real transactions, implement a backend system
3. **Security:** Before going live, implement proper authentication and payment security
4. **Mobile Testing:** Test on various devices for responsiveness

---

**Last Updated:** 2026-05-17  
**Version:** 1.0  
**Status:** ✅ Ready for Deployment
