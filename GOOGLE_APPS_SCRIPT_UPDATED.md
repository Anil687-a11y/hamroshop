# Updated Google Apps Script Code

Copy and paste this UPDATED code into your Google Apps Script editor to support payment methods:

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
    order.customerEmail || '',
    order.customerPhone,
    order.deliveryAddress,
    order.paymentMethod || 'cod',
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
        paymentMethod: row[5] || 'cod',
        items: JSON.parse(row[6]),
        totalAmount: parseFloat(row[7]),
        status: row[8],
        createdAt: row[9]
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
      sheet.getRange(i + 1, 9).setValue(status);
      break;
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({success: true}))
    .setMimeType(ContentService.MimeType.JSON);
}
```

## Important: Update Your Orders Sheet

Add a new column for Payment Method in your Orders sheet. The columns should now be:

```
OrderID | CustomerName | CustomerEmail | CustomerPhone | DeliveryAddress | PaymentMethod | Items | TotalAmount | Status | CreatedAt
```

## Steps to Update:

1. Open your Google Apps Script
2. Replace ALL the code with the code above
3. Save (Ctrl+S)
4. Deploy > Manage deployments > Edit (pencil icon) > New version > Deploy
5. Copy the new URL if it changed
6. Update your Orders sheet to add the "PaymentMethod" column (insert it between DeliveryAddress and Items)
