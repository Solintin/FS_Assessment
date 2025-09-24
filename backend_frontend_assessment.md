# SOLIU_ALLEY - Backend & Frontend Development Assessment Submission

## Section A – Backend (Core Focus)

### 1. Training Institute Booking System

**Database Structure:**
```sql
-- Users table (students)
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Courses table
CREATE TABLE courses (
  id INT PRIMARY KEY AUTO_INCREMENT,
  course_name VARCHAR(150) NOT NULL,
  description TEXT,
  is_active BOOLEAN DEFAULT true
);

-- Registrations table
CREATE TABLE registrations (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT,
  course_id INT,
  status ENUM('pending', 'confirmed', 'cancelled') DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (course_id) REFERENCES courses(id)
);
```

**API Endpoints Design:**
```javascript
// Student registration endpoints
POST /api/registrations - Create new registration
GET /api/courses - List available courses

// Admin dashboard endpoints  
GET /api/admin/registrations - Get all registrations with user/course details
GET /api/admin/registrations/:id - Get specific registration
PUT /api/admin/registrations/:id/status - Update registration status
```

**Example API Endpoint Implementation:**
```javascript
// POST /api/registrations
app.post('/api/registrations', async (req, res) => {
  try {
    const { name, email, courseId } = req.body;
    
    // Validate input
    if (!name || !email || !courseId) {
      return res.status(400).json({ error: 'Missing required fields' });
    }
    
    // Check if user exists or create new one
    let user = await db.query('SELECT id FROM users WHERE email = ?', [email]);
    if (user.length === 0) {
      const newUser = await db.query(
        'INSERT INTO users (name, email) VALUES (?, ?)', 
        [name, email]
      );
      user = [{ id: newUser.insertId }];
    }
    
    // Create registration
    const registration = await db.query(
      'INSERT INTO registrations (user_id, course_id) VALUES (?, ?)',
      [user[0].id, courseId]
    );
    
    res.status(201).json({ 
      message: 'Registration successful', 
      registrationId: registration.insertId 
    });
    
  } catch (error) {
    res.status(500).json({ error: 'Registration failed' });
  }
});
```

### 2. Image Upload System

**Security & Efficiency Considerations:**
```javascript
const multer = require('multer');
const path = require('path');
const crypto = require('crypto');

// Configure multer for secure uploads
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'uploads/profiles/');
  },
  filename: (req, file, cb) => {
    // Generate unique filename to prevent conflicts
    const uniqueName = crypto.randomUUID() + path.extname(file.originalname);
    cb(null, uniqueName);
  }
});

const upload = multer({
  storage: storage,
  limits: {
    fileSize: 5 * 1024 * 1024, // 5MB limit
    files: 1
  },
  fileFilter: (req, file, cb) => {
    // Only allow image files
    const allowedTypes = /jpeg|jpg|png|gif|webp/;
    const extname = allowedTypes.test(path.extname(file.originalname).toLowerCase());
    const mimetype = allowedTypes.test(file.mimetype);
    
    if (mimetype && extname) {
      return cb(null, true);
    } else {
      cb(new Error('Only image files are allowed'));
    }
  }
});

// Upload endpoint
app.post('/api/upload/profile', upload.single('profileImage'), async (req, res) => {
  try {
    if (!req.file) {
      return res.status(400).json({ error: 'No file uploaded' });
    }
    
    // Save file path to database
    await db.query(
      'UPDATE users SET profile_image = ? WHERE id = ?',
      [req.file.filename, req.user.id]
    );
    
    res.json({ 
      message: 'Upload successful',
      filename: req.file.filename,
      url: `/api/images/profile/${req.file.filename}`
    });
  } catch (error) {
    res.status(500).json({ error: 'Upload failed' });
  }
});
```

**Scalable Storage Strategy:**
- **Image Optimization:** Use sharp library for resizing and compression --Step1
- **Production/Large Scale:** Cloud storage (AWS S3, Cloudinary, or Google Cloud Storage)  --Step2
- **CDN Integration:** Serve images through CDN for faster delivery  --Step3

```javascript
// Example with AWS S3
const AWS = require('aws-sdk');
const s3 = new AWS.S3();

const uploadToS3 = (file, userId) => {
  const params = {
    Bucket: 'EduImageBucket',
    Key: `profiles/${userId}/${Date.now()}-${file.originalname}`,
    Body: file.buffer,
    ContentType: file.mimetype,
    ACL: 'public-read'
  };
  
  return s3.upload(params).promise();
};
```

## Section B – Frontend Awareness

### 3. React Contact Form

**Component Structure:**
```jsx
import React, { useState } from 'react';
import axios from 'axios';

const ContactForm = () => {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [submitStatus, setSubmitStatus] = useState(null);

  const handleChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);
    const token = localStorage.getItem('TOKEN')
    
    try {
      const response = await axios.post('/api/contact', {
        payload: JSON.stringify(formData)
        {
          headers: {
            Authorization: `Bearer ${token}`
          }
        }
      });
      
      if (response.ok) {
        setSubmitStatus('success');
        setFormData({ name: '', email: '', message: '' });
      } else {
        setSubmitStatus('error');
      }
    } catch (error) {
      setSubmitStatus('error');
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="contact-form">
      <div className="form-group">
        <label htmlFor="name">Name</label>
        <input
          type="text"
          id="name"
          name="name"
          value={formData.name}
          onChange={handleChange}
          required
        />
      </div>
      
      <div className="form-group">
        <label htmlFor="email">Email</label>
        <input
          type="email"
          id="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          required
        />
      </div>
      
      <div className="form-group">
        <label htmlFor="message">Message</label>
        <textarea
          id="message"
          name="message"
          value={formData.message}
          onChange={handleChange}
          required
        />
      </div>
      
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Sending...' : 'Send Message'}
      </button>
      
      {submitStatus === 'success' && (
        <p className="success">Message sent successfully!</p>
      )}
      {submitStatus === 'error' && (
        <p className="error">Failed to send message. Please try again.</p>
      )}
    </form>
  );
};

export default ContactForm;
```

**Backend API Connection:**
The form connects to the backend(server) through an axios request to `/api/contact` endpoint. The backend would handle this with:

```javascript
app.post('/api/contact', async (req, res) => {
  try {
    const { name, email, message } = req.body;
    
    // Save to database
    await db.query(
      'INSERT INTO contact_messages (name, email, message) VALUES (?, ?, ?)',
      [name, email, message]
    );
    
    // Optional: Send email notification
    // await sendEmail(adminEmail, 'New Contact Message', { name, email, message });
    
    res.status(201).json({ message: 'Message received' });
  } catch (error) {
    res.status(500).json({ error: 'Failed to send message' });
  }
});
```

### 4. Responsive Landing Page

**CSS Techniques for Responsiveness:**
```css
/* Mobile-first approach with CSS Grid */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Two-column layout using CSS Grid */
.content-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  margin: 2rem 0;
}

/* Desktop: Two columns */
@media (min-width: 768px) {
  .content-grid {
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
  }
  
  .container {
    padding: 0 40px;
  }
}

/* Large desktop */
@media (min-width: 1024px) {
  .content-grid {
    gap: 4rem;
  }
}

/* Flexible images */
.responsive-image {
  width: 100%;
  height: auto;
  object-fit: cover;
}

/* Responsive typography */
.main-heading {
  font-size: clamp(1.5rem, 4vw, 3rem);
  line-height: 1.2;
}

/* Alternative Flexbox approach */
.flex-container {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

@media (min-width: 768px) {
  .flex-container {
    flex-direction: row;
    align-items: center;
  }
  
  .flex-item {
    flex: 1;
  }
}
```

**Key Responsive Strategies:**
- **Mobile-first design:** Start with mobile styles, then enhance for larger screens
- **Flexible units:** Use `rem`, `em`, `vw`, `vh`, and percentages instead of fixed pixels
- **CSS Grid/Flexbox:** Modern layout methods that adapt naturally
- **Breakpoints:** Strategic media queries at 768px (tablet) and 1024px (desktop)
- **Fluid typography:** `clamp()` function for scalable text sizes

## Section C – Problem-Solving / Real-World Thinking

### 5. Daily Sales Tracking System

**Requirements Translation:**

**Database Structure:**
```sql
-- Products table
CREATE TABLE products (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100) NOT NULL, 
  price DECIMAL(10,2) NOT NULL,
  sku VARCHAR(50) UNIQUE,
  category VARCHAR(50)
  product_image VARCHAR(50)
  tax DECIMAL(10,2)

);

-- Sales table
CREATE TABLE sales (
  id INT PRIMARY KEY AUTO_INCREMENT,
  product_id INT,
  quantity INT NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  total_amount DECIMAL(10,2) NOT NULL,
  sale_channel ENUM('online', 'in-store') NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(id)
);

-- Daily summary table (for performance)
CREATE TABLE daily_sales_summary (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sale_date DATE NOT NULL,
  channel ENUM('online', 'in-store', 'total') NOT NULL,
  total_sales DECIMAL(12,2) NOT NULL,
  total_transactions INT NOT NULL,
  INDEX idx_date_channel (sale_date, channel)
);
```

**API Design:**
```javascript
// Core APIs for the sales system
GET /api/sales/daily/:date - Get sales for specific date
POST /api/sales - Record new sale
GET /api/sales/summary/:startDate/:endDate - Get sales summary
GET /api/products - List products for sale entry
GET /api/dashboard/today - Today's sales overview

// Example implementation
app.post('/api/sales', async (req, res) => {
  try {
    const { productId, quantity, saleChannel } = req.body;
    
    // Get product price
    const product = await db.query('SELECT price FROM products WHERE id = ?', [productId]);
    const unitPrice = product[0].price;
    const totalAmount = unitPrice * quantity;
    
    // Record sale
    await db.query(
      'INSERT INTO sales (product_id, quantity, unit_price, total_amount, sale_channel, sale_date) VALUES (?, ?, ?, ?, ?, CURDATE())',
      [productId, quantity, unitPrice, totalAmount, saleChannel]
    );
    
    // Update daily summary
    await updateDailySummary(new Date(), saleChannel, totalAmount);
    
    res.status(201).json({ message: 'Sale recorded successfully' });
  } catch (error) {
    res.status(500).json({ error: 'Failed to record sale' });
  }
});
```

**Frontend Approach:**
```jsx
// Simple dashboard component
const SalesDashboard = () => {
  const [todaysSales, setTodaysSales] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  
  useEffect(() => {
    fetchTodaysSales();
  }, []);
  
  const fetchTodaysSales = async () => {
    try {
      const response = await fetch('/api/dashboard/today');
      const data = await response.json();
      setTodaysSales(data);
    } catch (error) {
      console.error('Failed to fetch sales data');
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <div className="dashboard">
      <h2>Today's Sales</h2>
      {isLoading ? (
        <p>Loading...</p>
      ) : (
        <div className="sales-summary">
          <div className="metric">
            <h3>Total Sales</h3>
            <p>${todaysSales?.totalSales || 0}</p>
          </div>
          <div className="metric">
            <h3>Online Sales</h3>
            <p>${todaysSales?.onlineSales || 0}</p>
          </div>
          <div className="metric">
            <h3>In-Store Sales</h3>
            <p>${todaysSales?.inStoreSales || 0}</p>
          </div>
        </div>
      )}
    </div>
  );
};
```

**Potential Pitfalls & Solutions:**

1. **Data Inconsistency**
   - Implement data validation and regular reconciliation processes
   - Use database transactions to ensure data integrity
   - Use Idempotency to ensure no duplicate data(transaction)
   

2. **Manual Data Entry Errors**
   - Build intuitive interfaces with dropdown menus for products
   - Implement barcode scanning for in-store sales
   - Add confirmation screens for large transactions

3. **Scalability Issues**
   - Implement daily summary tables to avoid real-time calculations
   - Use database indexing on frequently queried fields (date, product_id)
   - Consider pagination for large data sets
   - Usage of Queue system for asynchronous actions(e.g invoice emailing)
   - Usage of Redis to store frequent data(e.g Products) to enahance speed and fast data accessibility


4. **Backup and Data Loss**
   - Implement automated daily backups
   - Use cloud database services with built-in redundancy
   - Export capabilities for local backups

5. **User Training and Adoption**
   - Create simple, intuitive interfaces
   - Provide clear documentation and training
   - Start with core features, add complexity gradually
