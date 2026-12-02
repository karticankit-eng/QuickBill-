<!DOCTYPE html>
<html lang="en">
<head>
<meta name="google-site-verification" content="_-eDPF68tCWyMrf91pkLyH5ikrO2M72einbl4TDWUxc" />
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shop Billing & Dashboard</title>
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
  <style>
    :root {
      --primary: #1565c0;
      --primary-dark: #0d47a1;
      --accent: #2e7d32;
      --danger: #c62828;
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); }
    header {
      background: var(--primary);
      color: #fff;
      padding: 14px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 20;
    }
    header h1 { margin: 0; font-size: 18px; font-weight: 800; }
    .shop-badge {
      background: rgba(255,255,255,0.2);
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      border: none;
      color: #fff;
    }
    nav {
      display: flex;
      background: #fff;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 50px;
      z-index: 15;
    }
    nav button {
      flex: 1;
      padding: 12px 4px;
      border: none;
      background: none;
      font-weight: 700;
      font-size: 13px;
      color: var(--muted);
      border-bottom: 3px solid transparent;
      cursor: pointer;
    }
    nav button.active {
      color: var(--primary);
      border-bottom-color: var(--primary);
    }
    .container { max-width: 900px; margin: 0 auto; padding: 14px; }
    .auth-wrapper { max-width: 440px; margin: 30px auto; padding: 14px; }
    .card {
      background: var(--card);
      border-radius: 10px;
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.06);
      border: 1px solid var(--border);
    }
    .card h2 { margin: 0 0 12px; font-size: 16px; font-weight: 800; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 10px; }
    .col { display: flex; flex-direction: column; gap: 10px; }
    input, select, button.btn {
      padding: 11px 12px;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      font-size: 14px;
    }
    input, select { flex: 1; min-width: 110px; background: #fff; }
    button.btn {
      border: none;
      background: var(--primary);
      color: #fff;
      font-weight: 700;
      cursor: pointer;
    }
    button.btn:hover { background: var(--primary-dark); }
    button.btn-green { background: var(--accent); }
    button.btn-red { background: var(--danger); }
    button.btn-gray { background: #475569; }
    button.btn-sm { padding: 7px 10px; font-size: 12px; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td { padding: 8px 6px; border-bottom: 1px solid var(--border); text-align: left; }
    th { background: #f8fafc; font-weight: 700; }

    /* Centered Bold Shop Header on Bill */
    .bill-header-box {
      text-align: center;
      border-bottom: 2px dashed #334155;
      padding-bottom: 12px;
      margin-bottom: 12px;
    }
    .bill-shop-title {
      font-size: 24px;
      font-weight: 900;
      letter-spacing: 0.5px;
      text-transform: uppercase;
      color: #0f172a;
      margin: 0;
    }
    .bill-shop-meta {
      font-size: 14px;
      font-weight: 800;
      color: #1e293b;
      margin-top: 6px;
      line-height: 1.5;
    }
    .bill-date-line {
      font-size: 12px;
      font-weight: 700;
      color: var(--muted);
      margin-top: 4px;
    }

    .total-box {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 19px;
      font-weight: 800;
      padding: 12px 0;
    }
    .preview-box {
      background: #f1f5f9;
      padding: 8px 12px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 700;
      color: var(--primary-dark);
      margin-bottom: 10px;
      display: flex;
      justify-content: space-between;
    }
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }
    .stat {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 12px;
    }
    .stat .label { font-size: 12px; color: var(--muted); font-weight: 600; }
    .stat .val { font-size: 20px; font-weight: 800; margin-top: 4px; color: var(--primary); }
    #reader, #prodReader {
      width: 100%;
      max-width: 400px;
      margin: 10px auto 0;
      border-radius: 8px;
      overflow: hidden;
      display: none;
      border: 2px solid var(--primary);
    }
    .scan-status {
      font-size: 12px;
      color: var(--accent);
      font-weight: 700;
      margin-top: 6px;
      text-align: center;
    }
    .hidden { display: none !important; }
    @media print {
      header, nav, .no-print { display: none !important; }
      body { background: #fff; }
      .container { padding: 0; max-width: 100%; }
      .card { box-shadow: none; border: none; padding: 6px; margin: 0; }
      .bill-shop-title { font-size: 26px; font-weight: 900; color: #000; }
      .bill-shop-meta { font-size: 15px; font-weight: 900; color: #000; }
    }
  </style>
</head>
<body>

  <!-- AUTH SCREEN -->
  <div id="authScreen" class="auth-wrapper">
    <div class="card">
      <h2 style="text-align:center; color:var(--primary);">Shop Login / Register</h2>
      <p style="font-size:13px; color:var(--muted); text-align:center; margin-top:0;">
        Enter your shop name, owner name, and password. New shops automatically create an account with pre-loaded products.
      </p>
      <div class="col">
        <input type="text" id="authShopName" list="existingShopsDatalist" placeholder="Shop Name *" autocomplete="off" oninput="prefillExistingShopDetails()" />
        <datalist id="existingShopsDatalist"></datalist>
        <input type="text" id="authOwnerName" placeholder="Owner Name *" />
        <input type="text" id="authAddress" placeholder="Shop Address / City" />
        <input type="tel" id="authPhone" placeholder="Phone Number (Optional)" />
        <input type="password" id="authPassword" placeholder="Password *" />
        <button class="btn btn-green" onclick="loginOrRegisterShop()">Login / Create Shop</button>
      </div>
      <p id="authError" style="color:var(--danger); font-size:13px; font-weight:700; margin:10px 0 0; text-align:center;"></p>
    </div>
  </div>

  <!-- MAIN APP -->
  <div id="appScreen" class="hidden">
    <header>
      <h1 id="headerShopName">My Shop</h1>
      <button class="shop-badge no-print" onclick="logoutShop()">Logout / Switch</button>
    </header>

    <nav class="no-print">
      <button id="tab-bill" class="active" onclick="showTab('bill')">Billing</button>
      <button id="tab-products" onclick="showTab('products')">Products</button>
      <button id="tab-dashboard" onclick="showTab('dashboard')">Monthly Dashboard</button>
      <button id="tab-settings" onclick="showTab('settings')">Shop & Password</button>
    </nav>

    <div class="container">

      <!-- PAGE 1: BILLING -->
      <section id="sec-bill">
        <div class="card no-print">
          <h2>1. Barcode Scanner</h2>
          <div class="row">
            <button id="btnScanToggle" class="btn" style="flex:1;" onclick="toggleScanner()">Open Camera Scanner</button>
          </div>
          <div id="reader"></div>
          <div id="scanStatus" class="scan-status"></div>
          <div class="row" style="margin-top:10px;">
            <input type="text" id="barcodeInput" placeholder="Type barcode number" onkeydown="if(event.key==='Enter') addByBarcode()" />
            <button class="btn btn-sm btn-green" onclick="addByBarcode()">Add</button>
          </div>
        </div>

        <div class="card no-print">
          <h2>2. Loose Item / Custom Rate Entry</h2>
          <div class="row">
            <input type="text" id="looseSearch" list="savedProductList" placeholder="Search or enter item name" oninput="onLooseInput()" />
            <datalist id="savedProductList"></datalist>
          </div>
          <div class="row">
            <input type="number" id="looseRate" placeholder="Rate (₹)" min="0" step="0.01" oninput="updateLoosePreview()" />
            <input type="number" id="looseQty" placeholder="Quantity / Qty" value="1" min="0.01" step="0.01" oninput="updateLoosePreview()" />
          </div>
          <div class="preview-box">
            <span>Item Total:</span>
            <span id="looseLineTotal">₹0.00</span>
          </div>
          <button class="btn btn-green" style="width:100%;" onclick="addLooseItem()">Add to Bill</button>
        </div>

        <div class="card">
          <div class="bill-header-box">
            <p id="billShopTitle" class="bill-shop-title">SHOP NAME</p>
            <div id="billShopMeta" class="bill-shop-meta"></div>
            <div id="billDate" class="bill-date-line"></div>
          </div>

          <table>
            <thead>
              <tr>
                <th>Item</th>
                <th>Rate</th>
                <th>Qty</th>
                <th>Amount</th>
                <th class="no-print">Remove</th>
              </tr>
            </thead>
            <tbody id="billItemsBody"></tbody>
          </table>
          <div class="total-box">
            <span>Grand Total:</span>
            <span id="billTotal">₹0.00</span>
          </div>
          <div class="row no-print">
            <button class="btn btn-green" style="flex:1" onclick="saveBill()">Save Bill</button>
            <button class="btn btn-gray" onclick="window.print()">Print Bill</button>
            <button class="btn btn-sm btn-red" onclick="clearCurrentBill()">Clear</button>
          </div>
        </div>
      </section>

      <!-- PAGE 2: PRODUCT MANAGEMENT -->
      <section id="sec-products" class="hidden">
        <div class="card">
          <h2>Add New Product & Barcode</h2>
          <div class="row">
            <input type="text" id="prodName" placeholder="Product Name" />
            <input type="text" id="prodBarcode" placeholder="Barcode Number" />
            <button type="button" class="btn btn-sm" onclick="scanForProductForm()">Scan</button>
          </div>
          <div id="prodReader"></div>
          <div class="row">
            <input type="number" id="prodPrice" placeholder="Price (₹)" min="0" step="0.01" />
            <button class="btn btn-green" onclick="saveProduct()">Save Product</button>
          </div>
        </div>

        <div class="card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px; gap:8px; flex-wrap:wrap;">
            <h2 style="margin:0;">Product List (<span id="prodCount">0</span>)</h2>
            <input type="text" id="prodFilter" placeholder="Search product or barcode..." style="max-width:220px; padding:6px 10px;" oninput="renderProducts()" />
          </div>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Barcode</th>
                <th>Price</th>
                <th>Action</th>
              </tr>
            </thead>
            <tbody id="productListBody"></tbody>
          </table>
        </div>
      </section>

      <!-- PAGE 3: MONTHLY DASHBOARD -->
      <section id="sec-dashboard" class="hidden">
        <div class="card">
          <h2>Monthly Sales Report</h2>
          <div class="row">
            <input type="month" id="monthPicker" onchange="renderDashboard()" />
          </div>
          <div class="stats-grid">
            <div class="stat">
              <div class="label">Monthly Sales</div>
              <div class="val" id="statMonthSales">₹0.00</div>
            </div>
            <div class="stat">
              <div class="label">Total Bills</div>
              <div class="val" id="statBillCount">0</div>
            </div>
            <div class="stat">
              <div class="label">Items Sold</div>
              <div class="val" id="statItemCount">0</div>
            </div>
          </div>
        </div>

        <div class="card">
          <h2>Saved Bills History</h2>
          <table>
            <thead>
              <tr>
                <th>Date / Time</th>
                <th>Items</th>
                <th>Total</th>
              </tr>
            </thead>
            <tbody id="monthBillsBody"></tbody>
          </table>
        </div>
      </section>

      <!-- PAGE 4: SHOP DETAILS & PASSWORD SETTINGS -->
      <section id="sec-settings" class="hidden">
        <div class="card">
          <h2>Update Shop Details</h2>
          <div class="col">
            <input type="text" id="editOwnerName" placeholder="Owner Name" />
            <input type="text" id="editAddress" placeholder="Shop Address / City" />
            <input type="tel" id="editPhone" placeholder="Phone Number" />
            <button class="btn" onclick="updateShopDetails()">Save Details</button>
          </div>
        </div>

        <div class="card">
          <h2>Change Shop Password</h2>
          <div class="col">
            <input type="password" id="oldPassword" placeholder="Old Password" />
            <input type="password" id="newPassword" placeholder="New Password" />
            <button class="btn btn-green" onclick="changeShopPassword()">Update Password</button>
          </div>
        </div>
      </section>

    </div>
  </div>

  <script>
    const STORAGE_KEY = "multi_shop_billing_v5_en";
    const DEFAULT_PRODUCTS = [
      { name: "Parle-G Biscuits", barcode: "8901719110016", price: 10 },
      { name: "Maggi Noodles 70g", barcode: "8901058851298", price: 14 },
      { name: "Tata Salt 1kg", barcode: "8904043901015", price: 28 },
      { name: "Aashirvaad Atta 5kg", barcode: "8901725121112", price: 245 },
      { name: "Fortune Mustard Oil 1L", barcode: "8906007280115", price: 145 },
      { name: "Amul Butter 100g", barcode: "8901262010016", price: 58 },
      { name: "Dettol Soap 75g", barcode: "8901396311010", price: 36 },
      { name: "Colgate Toothpaste 100g", barcode: "8901314010520", price: 65 },
      { name: "Lifebuoy Soap 125g", barcode: "8901030702112", price: 38 },
      { name: "Surf Excel 1kg", barcode: "8901030612213", price: 135 },
      { name: "Red Label Tea 250g", barcode: "8901030654329", price: 120 },
      { name: "Dairy Milk Chocolate", barcode: "7622201421113", price: 20 },
      { name: "Lays Chips 50g", barcode: "8901491101813", price: 20 },
      { name: "Coca Cola 750ml", barcode: "8901764012211", price: 40 },
      { name: "Basmati Rice 1kg", barcode: "8900001000015", price: 90 },
      { name: "Sugar 1kg", barcode: "8900001000022", price: 44 },
      { name: "Toor Dal 1kg", barcode: "8900001000039", price: 155 },
      { name: "Besan 500g", barcode: "8900001000046", price: 52 },
      { name: "Good Day Biscuits", barcode: "8901063011012", price: 20 },
      { name: "Hide & Seek Biscuits", barcode: "8901719122019", price: 30 },
      { name: "Bourbon Biscuits", barcode: "8901063022018", price: 25 },
      { name: "Amul Milk 500ml", barcode: "8901262101011", price: 28 },
      { name: "Amul Dahi 200g", barcode: "8901262102018", price: 25 },
      { name: "Amul Paneer 200g", barcode: "8901262103015", price: 85 },
      { name: "Sunflower Oil 1L", barcode: "8906007280214", price: 130 },
      { name: "Refined Soyabean Oil 1L", barcode: "8906007280313", price: 122 },
      { name: "Poha 500g", barcode: "8900001000053", price: 35 },
      { name: "Suji / Rava 500g", barcode: "8900001000060", price: 32 },
      { name: "Maida 500g", barcode: "8900001000077", price: 28 },
      { name: "Chana Dal 1kg", barcode: "8900001000084", price: 88 },
      { name: "Moong Dal 1kg", barcode: "8900001000091", price: 118 },
      { name: "Urad Dal 1kg", barcode: "8900001000107", price: 126 },
      { name: "Turmeric Powder 100g", barcode: "8900001000114", price: 34 },
      { name: "Red Chilli Powder 100g", barcode: "8900001000121", price: 42 },
      { name: "Coriander Powder 100g", barcode: "8900001000138", price: 26 },
      { name: "Garam Masala 100g", barcode: "8900001000145", price: 68 },
      { name: "Clinic Plus Shampoo 175ml", barcode: "8901030751011", price: 95 },
      { name: "Dove Soap 100g", barcode: "8901030761010", price: 62 },
      { name: "Rin Detergent Bar 250g", barcode: "8901030631016", price: 22 },
      { name: "Vim Dishwash Gel 500ml", barcode: "8901030641015", price: 105 },
      { name: "Sprite 750ml", barcode: "8901764022210", price: 40 },
      { name: "Pepsi 750ml", barcode: "8901491201810", price: 40 },
      { name: "Frooti Mango 600ml", barcode: "8901719201011", price: 35 },
      { name: "Mineral Water 1L", barcode: "8900001000152", price: 20 }
    ];

    let state = loadState();
    let currentBill = [];
    let html5QrCode = null;
    let prodQrCode = null;
    let scannerRunning = false;
    let lastScannedCode = "";
    let lastScanTime = 0;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return { activeShop: null, shops: {} };
        const parsed = JSON.parse(raw);
        return parsed && parsed.shops ? parsed : { activeShop: null, shops: {} };
      } catch {
        return { activeShop: null, shops: {} };
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function populateExistingShops() {
      const dl = document.getElementById("existingShopsDatalist");
      dl.innerHTML = Object.keys(state.shops).map(n => `<option value="${n}"></option>`).join("");
    }

    function prefillExistingShopDetails() {
      const name = document.getElementById("authShopName").value.trim();
      const existing = state.shops[name];
      if (existing) {
        document.getElementById("authOwnerName").value = existing.ownerName || "";
        document.getElementById("authAddress").value = existing.address || "";
        document.getElementById("authPhone").value = existing.phone || "";
      }
    }

    function loginOrRegisterShop() {
      const name = document.getElementById("authShopName").value.trim();
      const ownerName = document.getElementById("authOwnerName").value.trim();
      const address = document.getElementById("authAddress").value.trim();
      const phone = document.getElementById("authPhone").value.trim();
      const pass = document.getElementById("authPassword").value;
      const errEl = document.getElementById("authError");
      errEl.textContent = "";

      if (!name || !ownerName || !pass) {
        errEl.textContent = "Please enter Shop Name, Owner Name, and Password.";
        return;
      }

      if (state.shops[name]) {
        if (state.shops[name].password !== pass) {
          errEl.textContent = "Incorrect password!";
          return;
        }
        state.shops[name].ownerName = ownerName;
        if (address) state.shops[name].address = address;
        if (phone) state.shops[name].phone = phone;
      } else {
        state.shops[name] = {
          password: pass,
          ownerName,
          address,
          phone,
          products: JSON.parse(JSON.stringify(DEFAULT_PRODUCTS)),
          bills: []
        };
      }

      state.activeShop = name;
      currentBill = [];
      saveState();
      document.getElementById("authPassword").value = "";
      openApp();
    }

    function logoutShop() {
      stopScannerIfRunning();
      state.activeShop = null;
      currentBill = [];
      saveState();
      document.getElementById("appScreen").classList.add("hidden");
      document.getElementById("authScreen").classList.remove("hidden");
      populateExistingShops();
    }

    function openApp() {
      if (!state.activeShop || !state.shops[state.activeShop]) return logoutShop();
      document.getElementById("authScreen").classList.add("hidden");
      document.getElementById("appScreen").classList.remove("hidden");
      loadSettingsForm();
      updateUIHeader();
      renderBill();
      renderDatalist();
      showTab("bill");
    }

    function getShopData() {
      return state.shops[state.activeShop];
    }

    function loadSettingsForm() {
      const shop = getShopData();
      document.getElementById("editOwnerName").value = shop.ownerName || "";
      document.getElementById("editAddress").value = shop.address || "";
      document.getElementById("editPhone").value = shop.phone || "";
    }

    function updateShopDetails() {
      const ownerName = document.getElementById("editOwnerName").value.trim();
      const address = document.getElementById("editAddress").value.trim();
      const phone = document.getElementById("editPhone").value.trim();
      if (!ownerName) return alert("Please enter Owner Name.");
      const shop = getShopData();
      shop.ownerName = ownerName;
      shop.address = address;
      shop.phone = phone;
      saveState();
      updateUIHeader();
      alert("Shop details updated.");
    }

    function showTab(tabName) {
      ["bill", "products", "dashboard", "settings"].forEach(t => {
        document.getElementById("sec-" + t).classList.toggle("hidden", t !== tabName);
        document.getElementById("tab-" + t).classList.toggle("active", t === tabName);
      });
      if (tabName !== "bill") stopScannerIfRunning();
      if (tabName === "products") renderProducts();
      if (tabName === "dashboard") renderDashboard();
      if (tabName === "settings") loadSettingsForm();
    }

    function changeShopPassword() {
      const oldPass = document.getElementById("oldPassword").value;
      const newPass = document.getElementById("newPassword").value;
      const shop = getShopData();
      if (!oldPass || !newPass) return alert("Please enter both old and new password.");
      if (shop.password !== oldPass) return alert("Old password is incorrect.");
      shop.password = newPass;
      saveState();
      document.getElementById("oldPassword").value = "";
      document.getElementById("newPassword").value = "";
      alert("Password updated successfully.");
    }

    function updateUIHeader() {
      const shop = getShopData();
      document.getElementById("headerShopName").textContent = state.activeShop;
      document.getElementById("billShopTitle").textContent = state.activeShop;

      const metaParts = [];
      if (shop.ownerName) metaParts.push("Owner: " + shop.ownerName);
      if (shop.address) metaParts.push("Address: " + shop.address);
      if (shop.phone) metaParts.push("Phone: " + shop.phone);
      document.getElementById("billShopMeta").textContent = metaParts.join(" | ");

      document.getElementById("billDate").textContent = "Date: " + new Date().toLocaleString("en-IN");
    }

    function saveProduct() {
      const name = document.getElementById("prodName").value.trim();
      const barcode = document.getElementById("prodBarcode").value.trim();
      const price = parseFloat(document.getElementById("prodPrice").value);
      if (!name || isNaN(price) || price < 0) return alert("Please enter valid product name and price.");

      const shop = getShopData();
      if (barcode) {
        const existingIdx = shop.products.findIndex(p => p.barcode === barcode);
        if (existingIdx !== -1) {
          shop.products[existingIdx] = { name, barcode, price };
        } else {
          shop.products.unshift({ name, barcode, price });
        }
      } else {
        shop.products.unshift({ name, barcode: "", price });
      }

      saveState();
      document.getElementById("prodName").value = "";
      document.getElementById("prodBarcode").value = "";
      document.getElementById("prodPrice").value = "";
      renderProducts();
      renderDatalist();
    }

    function deleteProduct(idx) {
      const shop = getShopData();
      shop.products.splice(idx, 1);
      saveState();
      renderProducts();
      renderDatalist();
    }

    function renderProducts() {
      const shop = getShopData();
      const filter = (document.getElementById("prodFilter")?.value || "").trim().toLowerCase();
      const tbody = document.getElementById("productListBody");
      document.getElementById("prodCount").textContent = shop.products.length;

      const filtered = shop.products
        .map((p, idx) => ({ ...p, idx }))
        .filter(p => !filter || p.name.toLowerCase().includes(filter) || (p.barcode && p.barcode.includes(filter)));

      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="4" style="color:var(--muted)">No products found.</td></tr>`;
        return;
      }
      tbody.innerHTML = filtered.map(p => `
        <tr>
          <td><strong>${p.name}</strong></td>
          <td>${p.barcode || "-"}</td>
          <td>₹${Number(p.price).toFixed(2)}</td>
          <td><button class="btn btn-sm btn-gray" onclick="deleteProduct(${p.idx})">Delete</button></td>
        </tr>
      `).join("");
    }

    function renderDatalist() {
      const shop = getShopData();
      document.getElementById("savedProductList").innerHTML = shop.products
        .map(p => `<option value="${p.name}"></option>`)
        .join("");
    }

    function onLooseInput() {
      const val = document.getElementById("looseSearch").value.trim().toLowerCase();
      const shop = getShopData();
      const found = shop.products.find(p => p.name.toLowerCase() === val);
      if (found) {
        document.getElementById("looseRate").value = found.price;
      }
      updateLoosePreview();
    }

    function updateLoosePreview() {
      const rate = parseFloat(document.getElementById("looseRate").value) || 0;
      const qty = parseFloat(document.getElementById("looseQty").value) || 0;
      document.getElementById("looseLineTotal").textContent = "₹" + (rate * qty).toFixed(2);
    }

    function addLooseItem() {
      const name = document.getElementById("looseSearch").value.trim();
      const rate = parseFloat(document.getElementById("looseRate").value);
      const qty = parseFloat(document.getElementById("looseQty").value);
      if (!name || isNaN(rate) || rate < 0 || isNaN(qty) || qty <= 0) {
        return alert("Please enter valid item name, rate, and quantity.");
      }
      currentBill.push({ name, rate, qty, total: rate * qty });
      document.getElementById("looseSearch").value = "";
      document.getElementById("looseRate").value = "";
      document.getElementById("looseQty").value = "1";
      updateLoosePreview();
      renderBill();
    }

    function addByBarcode(scannedCode) {
      const code = (scannedCode || document.getElementById("barcodeInput").value).trim();
      if (!code) return alert("Please enter a barcode.");
      const shop = getShopData();
      const prod = shop.products.find(p => p.barcode === code);
      if (!prod) {
        document.getElementById("scanStatus").textContent = "Unknown barcode: " + code + " (Add in Products tab)";
        return;
      }
      const existing = currentBill.find(item => item.name === prod.name && item.rate === prod.price);
      if (existing) {
        existing.qty += 1;
        existing.total = existing.qty * existing.rate;
      } else {
        currentBill.push({ name: prod.name, rate: prod.price, qty: 1, total: prod.price });
      }
      document.getElementById("barcodeInput").value = "";
      document.getElementById("scanStatus").textContent = "Added: " + prod.name + " (₹" + prod.price + ")";
      renderBill();
    }

    function removeBillItem(idx) {
      currentBill.splice(idx, 1);
      renderBill();
    }

    function clearCurrentBill() {
      currentBill = [];
      renderBill();
    }

    function renderBill() {
      updateUIHeader();
      const tbody = document.getElementById("billItemsBody");
      let grandTotal = 0;
      if (!currentBill.length) {
        tbody.innerHTML = `<tr><td colspan="5" style="color:var(--muted)">Bill is empty.</td></tr>`;
        document.getElementById("billTotal").textContent = "₹0.00";
        return;
      }
      tbody.innerHTML = currentBill.map((item, i) => {
        grandTotal += item.total;
        return `
          <tr>
            <td><strong>${item.name}</strong></td>
            <td>₹${Number(item.rate).toFixed(2)}</td>
            <td>${item.qty}</td>
            <td><strong>₹${Number(item.total).toFixed(2)}</strong></td>
            <td class="no-print"><button class="btn btn-sm btn-gray" onclick="removeBillItem(${i})">X</button></td>
          </tr>
        `;
      }).join("");
      document.getElementById("billTotal").textContent = "₹" + grandTotal.toFixed(2);
    }

    function saveBill() {
      if (!currentBill.length) return alert("Please add items to the bill first.");
      const shop = getShopData();
      const total = currentBill.reduce((sum, i) => sum + i.total, 0);
      const itemCount = currentBill.reduce((sum, i) => sum + i.qty, 0);
      shop.bills.push({
        id: Date.now(),
        date: new Date().toISOString(),
        items: currentBill,
        itemCount,
        total
      });
      saveState();
      currentBill = [];
      renderBill();
      alert("Bill saved! Total: ₹" + total.toFixed(2));
    }

    function renderDashboard() {
      const picker = document.getElementById("monthPicker");
      if (!picker.value) {
        const now = new Date();
        picker.value = now.getFullYear() + "-" + String(now.getMonth() + 1).padStart(2, "0");
      }
      const selectedMonth = picker.value;
      const shop = getShopData();
      const monthBills = shop.bills.filter(b => b.date.startsWith(selectedMonth));

      const totalSales = monthBills.reduce((s, b) => s + b.total, 0);
      const totalItems = monthBills.reduce((s, b) => s + b.itemCount, 0);

      document.getElementById("statMonthSales").textContent = "₹" + totalSales.toFixed(2);
      document.getElementById("statBillCount").textContent = monthBills.length;
      document.getElementById("statItemCount").textContent = totalItems;

      const tbody = document.getElementById("monthBillsBody");
      if (!monthBills.length) {
        tbody.innerHTML = `<tr><td colspan="3" style="color:var(--muted)">No bills found for this month.</td></tr>`;
        return;
      }
      tbody.innerHTML = monthBills.slice().reverse().map(b => `
        <tr>
          <td>${new Date(b.date).toLocaleString("en-IN")}</td>
          <td>${b.items.map(x => `${x.name} (${x.qty})`).join(", ")}</td>
          <td><strong>₹${Number(b.total).toFixed(2)}</strong></td>
        </tr>
      `).join("");
    }

    async function stopScannerIfRunning() {
      if (!scannerRunning || !html5QrCode) return;
      try {
        await html5QrCode.stop();
        await html5QrCode.clear();
      } catch {}
      document.getElementById("reader").style.display = "none";
      const btn = document.getElementById("btnScanToggle");
      btn.textContent = "Open Camera Scanner";
      btn.classList.remove("btn-red");
      scannerRunning = false;
    }

    async function toggleScanner() {
      if (scannerRunning) {
        await stopScannerIfRunning();
        return;
      }
      const readerEl = document.getElementById("reader");
      const btn = document.getElementById("btnScanToggle");
      readerEl.style.display = "block";
      document.getElementById("scanStatus").textContent = "Starting camera...";

      html5QrCode = new Html5Qrcode("reader");
      try {
        await html5QrCode.start(
          { facingMode: "environment" },
          { fps: 12, qrbox: { width: 240, height: 150 } },
          (decodedText) => {
            const now = Date.now();
            if (decodedText === lastScannedCode && now - lastScanTime < 1500) return;
            lastScannedCode = decodedText;
            lastScanTime = now;
            addByBarcode(decodedText);
          }
        );
        scannerRunning = true;
        btn.textContent = "Stop Camera";
        btn.classList.add("btn-red");
        document.getElementById("scanStatus").textContent = "Point camera at a barcode...";
      } catch {
        readerEl.style.display = "none";
        document.getElementById("scanStatus").textContent = "";
        alert("Unable to open camera. Please allow camera permission and use HTTPS or localhost.");
      }
    }

    async function scanForProductForm() {
      const box = document.getElementById("prodReader");
      if (box.style.display === "block") {
        if (prodQrCode) {
          try { await prodQrCode.stop(); await prodQrCode.clear(); } catch {}
        }
        box.style.display = "none";
        return;
      }
      box.style.display = "block";
      prodQrCode = new Html5Qrcode("prodReader");
      try {
        await prodQrCode.start(
          { facingMode: "environment" },
          { fps: 10, qrbox: { width: 220, height: 140 } },
          async (code) => {
            document.getElementById("prodBarcode").value = code;
            try { await prodQrCode.stop(); await prodQrCode.clear(); } catch {}
            box.style.display = "none";
          }
        );
      } catch {
        box.style.display = "none";
        alert("Camera permission denied.");
      }
    }

    populateExistingShops();
    if (state.activeShop && state.shops[state.activeShop]) {
      openApp();
    }
  </script>
</body>
</html>
