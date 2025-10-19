# Google Sheets Backend Setup Guide

This application uses Google Sheets as a database with Google Apps Script as the API layer.

## Step 1: Create Google Sheets

Create a new Google Sheet with the following tabs:

### 1. Products Sheet
Columns (in this exact order):
- `ID` - Product ID (auto-generated)
- `Name` - Product name
- `Description` - Product description
- `Price` - Price in Rs.
- `ImageURL` - Product image URL
- `Stock` - Available quantity
- `Category` - Product category

### 2. Orders Sheet
Columns (in this exact order):
- `OrderID` - Order ID (auto-generated)
- `CustomerName` - Customer name
- `CustomerEmail` - Customer email
- `CustomerPhone` - Customer phone
- `DeliveryAddress` - Delivery address
- `Items` - JSON string of order items
- `TotalAmount` - Total order amount
- `Status` - Order status (pending/processing/shipped/delivered/cancelled)
- `CreatedAt` - Order timestamp

## Step 2: Create Google Apps Script

1. In your Google Sheet, go to **Extensions > Apps Script**
2. Delete any existing code
3. Copy and paste the following script:

```javascript
function doGet(e) {
  const action = e.parameter.action;
  
  if (action === 'getProducts') {
    return getProducts();
  } else if (action === 'getProduct') {
    return getProduct(e.parameter.id);
  } else if (action === 'getOrders') {
    return getOrders();
  }
  
  return ContentService.createTextOutput(JSON.stringify({error: 'Invalid action'}))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  const data = JSON.parse(e.postData.contents);
  const action = data.action;
  
  if (action === 'createProduct') {
    return createProduct(data.product);
  } else if (action === 'updateProduct') {
    return updateProduct(data.product);
  } else if (action === 'deleteProduct') {
    return deleteProduct(data.id);
  } else if (action === 'createOrder') {
    return createOrder(data.order);
  } else if (action === 'updateOrderStatus') {
    return updateOrderStatus(data.orderId, data.status);
  }
  
  return ContentService.createTextOutput(JSON.stringify({error: 'Invalid action'}))
    .setMimeType(ContentService.MimeType.JSON);
}

function getProducts() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Products');
  const data = sheet.getDataRange().getValues();
  const products = [];
  
  for (let i = 1; i < data.length; i++) {
    const row = data[i];
    if (row[0]) {
      products.push({
        id: row[0].toString(),
        name: row[1],
        description: row[2],
        price: parseFloat(row[3]),
        imageUrl: row[4],
        stock: parseInt(row[5]),
        category: row[6] || ''
      });
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({products: products}))
    .setMimeType(ContentService.MimeType.JSON);
}

function getProduct(id) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Products');
  const data = sheet.getDataRange().getValues();
  
  for (let i = 1; i < data.length; i++) {
    const row = data[i];
    if (row[0].toString() === id) {
      const product = {
        id: row[0].toString(),
        name: row[1],
        description: row[2],
        price: parseFloat(row[3]),
        imageUrl: row[4],
        stock: parseInt(row[5]),
        category: row[6] || ''
      };
      return ContentService.createTextOutput(JSON.stringify({product: product}))
        .setMimeType(ContentService.MimeType.JSON);
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({product: null}))
    .setMimeType(ContentService.MimeType.JSON);
}

function createProduct(product) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Products');
  const id = Date.now().toString();
  
  sheet.appendRow([
    id,
    product.name,
    product.description,
    product.price,
    product.imageUrl,
    product.stock,
    product.category
  ]);
  
  const newProduct = {
    id: id,
    ...product
  };
  
  return ContentService.createTextOutput(JSON.stringify({product: newProduct}))
    .setMimeType(ContentService.MimeType.JSON);
}

function updateProduct(product) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Products');
  const data = sheet.getDataRange().getValues();
  
  for (let i = 1; i < data.length; i++) {
    if (data[i][0].toString() === product.id) {
      sheet.getRange(i + 1, 1, 1, 7).setValues([[
        product.id,
        product.name,
        product.description,
        product.price,
        product.imageUrl,
        product.stock,
        product.category
      ]]);
      break;
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({product: product}))
    .setMimeType(ContentService.MimeType.JSON);
}

function deleteProduct(id) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Products');
  const data = sheet.getDataRange().getValues();
  
  for (let i = 1; i < data.length; i++) {
    if (data[i][0].toString() === id) {
      sheet.deleteRow(i + 1);
      break;
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({success: true}))
    .setMimeType(ContentService.MimeType.JSON);
}

function createOrder(order) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Orders');
  const orderId = Date.now().toString();
  const createdAt = new Date().toISOString();
  
  sheet.appendRow([
    orderId,
    order.customerName,
    order.customerEmail,
    order.customerPhone,
    order.deliveryAddress,
    JSON.stringify(order.items),
    order.totalAmount,
    'pending',
    createdAt
  ]);
  
  const newOrder = {
    orderId: orderId,
    ...order,
    status: 'pending',
    createdAt: createdAt
  };
  
  return ContentService.createTextOutput(JSON.stringify({order: newOrder}))
    .setMimeType(ContentService.MimeType.JSON);
}

function getOrders() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Orders');
  const data = sheet.getDataRange().getValues();
  const orders = [];
  
  for (let i = 1; i < data.length; i++) {
    const row = data[i];
    if (row[0]) {
      orders.push({
        orderId: row[0].toString(),
        customerName: row[1],
        customerEmail: row[2],
        customerPhone: row[3],
        deliveryAddress: row[4],
        items: JSON.parse(row[5]),
        totalAmount: parseFloat(row[6]),
        status: row[7],
        createdAt: row[8]
      });
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({orders: orders}))
    .setMimeType(ContentService.MimeType.JSON);
}

function updateOrderStatus(orderId, status) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Orders');
  const data = sheet.getDataRange().getValues();
  
  for (let i = 1; i < data.length; i++) {
    if (data[i][0].toString() === orderId) {
      sheet.getRange(i + 1, 8).setValue(status);
      break;
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({success: true}))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Click **Save** (💾 icon)
5. Click **Deploy > New deployment**
6. Click the gear icon ⚙️ next to "Select type" and choose **Web app**
7. Configure:
   - Description: "Daraz Clone API"
   - Execute as: **Me**
   - Who has access: **Anyone**
8. Click **Deploy**
9. **Copy the Web app URL** - you'll need this!

## Step 3: Configure Your App

1. Create a `.env` file in your project root:
```env
VITE_GOOGLE_APPS_SCRIPT_URL=your_web_app_url_here
VITE_ADMIN_USERNAME=admin
VITE_ADMIN_PASSWORD=your_secure_password_here
```

2. Replace the values:
   - `your_web_app_url_here` - The URL from Google Apps Script
   - `your_secure_password_here` - Choose a strong password for admin access

3. Install dependencies:
```bash
npm install
```

4. Start the development server:
```bash
npm run dev
```

## Step 4: Admin Access

1. Navigate to `/admin/login`
2. Use the credentials from your `.env` file
3. Start adding products!

## Features

### Admin Dashboard
- Add, edit, and delete products
- Manage product stock levels
- View and manage orders
- Update order status (pending → processing → shipped → delivered)

### Customer Shop
- Browse products
- Search products
- Add to cart
- Checkout with delivery details
- Cash on Delivery payment

## Tips

- Use direct image URLs (Imgur, Cloudinary, Google Drive with public access)
- Keep product IDs unique
- Regularly backup your Google Sheet
- Monitor orders in the Orders sheet
- Update stock levels as needed

## Troubleshooting

**Products not loading?**
- Verify Google Apps Script is deployed as "Web app"
- Check "Who has access" is set to "Anyone"
- Ensure sheet names match exactly (Products, Orders)
- Check browser console for errors

**Can't login to admin?**
- Verify `.env` file exists and has correct credentials
- Check VITE_ADMIN_USERNAME and VITE_ADMIN_PASSWORD values
- Restart the development server after changing `.env`

**Orders not saving?**
- Verify Orders sheet exists with correct columns
- Check Google Apps Script execution logs
- Ensure API URL is correctly configured
