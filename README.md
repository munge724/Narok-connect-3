<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Narok Market - Simes Agencies</title>

    <!-- APP ICONS & PWA SETUP -->
    <meta name="theme-color" content="#c41e3a">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Narok Market">
    <link rel="manifest" href="data:application/json;base64,ewogICJuYW1lIjogIk5hcm9rIE1hcmtldCAtIFNpbWVzIEFnZW5jaWVzIiwKICAic2hvcnRfbmFtZSI6ICJOYXJvayBNYXJrZXQiLAogICJzdGFydF91cmwiOiAiLiIsCiAgImRpc3BsYXkiOiAic3RhbmRhbG9uZSIsCiAgImJhY2tncm91bmRfY29sb3IiOiAiI2ZmZmZmZiIsCiAgInRoZW1lX2NvbG9yIjogIiNjNDFlM2EiLAogICJpY29ucyI6IFt7CiAgICAic3JjIjogImRhdGE6aW1hZ2UvcG5nO2Jhc2U2NCxpVkJPUncwS0dnb0FBQUFOU1VoRVVnQUFBQlFBQUFBcUNBSUFBQUJCMFpYZ05RQUFBQmliU1ZCVUFBQUFBRkRVSURCRnhhU2dDQUFBQVlaMFZsR1JUZ05BQUFBSWtKUVdSQUFBQUNRaXdGZ1FBQUFDSmNObHdBQUFBR1ZDWkFBQUFBQ1NJUm90QUFBQUlRVU1FbE1BQUFBQlFJQUNVTWdBQUFBQUNRQUFBQWdBQURVUXc4dEFYd0FBRkFTVVZPUks1Q1lJSSIsCiAgICAic2l6ZXMiOiAiMTI4eDEyOCIsCiAgICAidHlwZSI6ICJpbWFnZS9wbmciCiAgfV0KfQ==">

    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: Arial, sans-serif; background: white; color: #c41e3a; }
        header { background: white; color: #c41e3a; padding: 1rem; text-align: center; position: sticky; top: 0; z-index: 100; border-bottom: 3px solid #c41e3a; }
        header h1 { color: #c41e3a; font-size: 1.5rem; margin-top: 5px; }
        header h2 { color: #c41e3a; font-size: 1.1rem; margin: 0; letter-spacing: 2px; }
        header p { color: #c41e3a; font-weight: bold; font-size: 0.9rem; }

.container { max-width: 1200px; margin: 1rem auto; padding: 0 15px; }
.auth-box,.post-box,.dashboard,.admin-box {
            background: white; padding: 1.5rem; border-radius: 10px; margin: 1rem 0;
            box-shadow: 0 2px 8px rgba(196,30,58,0.2); border: 1px solid #c41e3a;
        }
.hidden { display: none; }
.btn {
            background: #c41e3a; color: white; border: none; padding: 12px 20px;
            border-radius: 6px; cursor: pointer; width: 100%; font-size: 1rem; margin-top: 10px;
        }
.btn:hover { background: #a01830; }
.btn-red { background: #dc3545; }
.btn-green { background: #28a745; }

        input, select, textarea {
            width: 100%; padding: 12px; margin: 8px 0; border: 2px solid #c41e3a; border-radius: 6px; font-size: 1rem; color: #333;
        }

        h1, h2, h3, h4, p, label, strong { color: #c41e3a; }

.nav { display: flex; justify-content: center; align-items: center; flex-wrap: wrap; gap: 10px; margin-top: 10px; }
.nav-btn { background: #c41e3a; padding: 8px 15px; border-radius: 5px; border: none; color: white; cursor: pointer; }
.nav-btn:hover { background: #a01830; }

.product-grid {
            display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px; margin: 1rem 0;
        }
.product-card {
            background: white; border-radius: 10px; overflow: hidden; box-shadow: 0 2px 8px rgba(196,30,58,0.2); border: 1px solid #c41e3a;
        }
.product-card img { width: 100%; height: 200px; object-fit: cover; }
.product-info { padding: 1rem; }
.price { color: #c41e3a; font-size: 1.4rem; font-weight: bold; margin: 5px 0; }
.seller-info {
            background: #fff5f5; padding: 10px; border-radius: 5px; margin-top: 10px; font-size: 0.9rem; border: 1px solid #c41e3a;
        }
.payment-badge {
            display: inline-block; background: #c41e3a; color: white; padding: 3px 8px;
            border-radius: 12px; font-size: 0.8rem; margin-right: 5px;
        }
        table { width: 100%; margin-top: 1rem; border-collapse: collapse; }
        th, td { padding: 10px; text-align: left; border-bottom: 1px solid #c41e3a; font-size: 0.9rem; color: #c41e3a; }
        th { background: #fff5f5; }
        a { color: #c41e3a; text-decoration: none; font-weight: bold; }
        a:hover { text-decoration: underline; }

        footer { background: #c41e3a; color: white; text-align: center; padding: 1.5rem; margin-top: 3rem; }
        footer p { color: white; }

        #imagePreview { max-width: 100%; height: 150px; object-fit: cover; margin: 10px 0; border: 2px solid #c41e3a; border-radius: 5px; display: none; }
.file-label { display: block; text-align: center; padding: 20px; border: 2px dashed #c41e3a; border-radius: 6px; cursor: pointer; margin: 8px 0; }
.file-label:hover { background: #fff5f5; }
.stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 15px; margin: 15px 0; }
.stat-card { background: #fff5f5; padding: 15px; border-radius: 8px; text-align: center; border: 1px solid #c41e3a; }
.stat-number { font-size: 2rem; font-weight: bold; color: #c41e3a; }
.install-banner { background: #28a745; color: white; padding: 15px; text-align: center; margin: 10px; border-radius: 8px; }
    </style>
</head>
<body>
    <header>
        <h2>SIMES AGENCIES</h2>
        <h1>🛍️ Narok Online Market Place</h1>
        <p>Empowered by Simes Agencies</p>
        <div class="nav" id="navButtons">
            <button class="nav-btn" onclick="showMarket()">Market</button>
            <button class="nav-btn" id="loginBtn" onclick="showLogin()">Login / Register</button>
            <button class="nav-btn hidden" id="dashBtn" onclick="showDashboard()">My Dashboard</button>
            <button class="nav-btn hidden" id="adminBtn" onclick="showAdmin()">Admin Panel</button>
            <button class="nav-btn btn-red hidden" id="logoutBtn" onclick="logout()">Logout</button>
        </div>
    </header>

    <div class="container">
        <div id="installBanner" class="install-banner hidden">
            <strong>📱 Install App:</strong> Gonga menu ya Chrome > "Add to Home Screen" kupata app ya ukweli!
            <button onclick="hideBanner()" style="background:white;color:#28a745;border:none;padding:5px 10px;border-radius:4px;margin-left:10px;">Sawa</button>
        </div>

        <!-- LOGIN / REGISTER -->
        <div id="authScreen" class="auth-box hidden">
            <h2 id="authTitle">Login to Account</h2>
            <input type="text" id="username" placeholder="Your Username">
            <input type="password" id="password" placeholder="Password">
            <div id="regFields" class="hidden">
                <input type="text" id="fullName" placeholder="Full Name">
                <input type="text" id="phone" placeholder="Phone Number: 07xx xxx xxx">
            </div>
            <button class="btn" onclick="handleAuth()" id="authBtn">Login</button>
            <p style="text-align:center; margin-top:0.5rem;">
                <a href="#" onclick="toggleAuth()" id="toggleText">No account? Register here</a>
            </p>
        </div>

        <!-- MARKETPLACE - ALL PRODUCTS -->
        <div id="marketScreen">
            <h2>All Products in Narok Market</h2>
            <div class="product-grid" id="allProducts"></div>
        </div>

        <!-- SELLER DASHBOARD -->
        <div id="dashboardScreen" class="dashboard hidden">
            <h2>Welcome, <span id="sellerName"></span> 👋</h2>

            <!-- POST NEW ITEM -->
            <div class="post-box">
                <h3>➕ Post New Product</h3>
                <input type="text" id="itemName" placeholder="Product Name" value="T-Shirt">
                <input type="number" id="itemPrice" placeholder="Price Ksh" value="500">

                <label class="file-label" for="itemImageFile">
                    📷 Click Here to Upload Photo / Take Photo
                </label>
                <input type="file" id="itemImageFile" accept="image/*" capture="environment" style="display:none;" onchange="previewImage()">
                <img id="imagePreview" src="" alt="Photo Preview">

                <textarea id="itemDesc" placeholder="Describe your product...">Quality product</textarea>

                <h4>Payment Details</h4>
                <select id="paymentMode">
                    <option value="M-Pesa">M-Pesa</option>
                    <option value="Airtel Money">Airtel Money</option>
                    <option value="Bank">Bank Transfer</option>
                    <option value="Cash">Cash on Delivery</option>
                </select>
                <input type="text" id="paymentNumber" placeholder="Till/Paybill/Number: e.g. 123456">
                <input type="text" id="sellerContact" placeholder="WhatsApp Number: 07xx xxx xxx">

                <button class="btn" onclick="postItem()">Post Product to Market</button>
            </div>

            <!-- MY ITEMS -->
            <div class="post-box">
                <h3>📦 My Products</h3>
                <table>
                    <thead>
                        <tr>
                            <th>Product</th>
                            <th>Price</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="myItemsTable"></tbody>
                </table>
            </div>
        </div>

        <!-- ADMIN PANEL - MKUU TU -->
        <div id="adminScreen" class="admin-box hidden">
            <h2>🔐 Admin Controller - Simes Agencies</h2>
            <p>Umeingia kama Admin. Hapa ndio unaona wote walio-register.</p>

            <div class="stats">
                <div class="stat-card">
                    <div class="stat-number" id="totalUsers">0</div>
                    <div>Total Users</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="totalProducts">0</div>
                    <div>Total Products</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="totalSellers">0</div>
                    <div>Active Sellers</div>
                </div>
            </div>

            <h3>👥 Registered Users</h3>
            <table>
                <thead>
                    <tr>
                        <th>#</th>
                        <th>Full Name</th>
                        <th>Username</th>
                        <th>Phone</th>
                    </tr>
                </thead>
                <tbody id="usersTable"></tbody>
            </table>

            <h3 style="margin-top:20px;">📦 All Products Posted</h3>
            <table>
                <thead>
                    <tr>
                        <th>Product</th>
                        <th>Price</th>
                        <th>Seller</th>
                        <th>Contact</th>
                    </tr>
                </thead>
                <tbody id="allItemsTable"></tbody>
            </table>
        </div>
    </div>

    <footer>
        <p>&copy; 2026 Narok Online Market Place | Empowered by Simes Agencies</p>
        <p>Business in Your Hands</p>
    </footer>

    <script>
        // DATA STORAGE - MEMORY ONLY, NO LOCALSTORAGE
        let users = [];
        let products = [];
        let currentUser = null;
        let isRegistering = false;
        let currentImageBase64 = '';

        // ADMIN USERNAME - BADILISHA HII UKITAKA
        const ADMIN_USERNAME = 'simesadmin';

        // PWA INSTALL PROMPT
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            document.getElementById('installBanner').classList.remove('hidden');
        });

        function hideBanner() {
            document.getElementById('installBanner').classList.add('hidden');
        }

        // IMAGE UPLOAD
        function previewImage() {
            const file = document.getElementById('itemImageFile').files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    currentImageBase64 = e.target.result;
                    document.getElementById('imagePreview').src = currentImageBase64;
                    document.getElementById('imagePreview').style.display = 'block';
                }
                reader.readAsDataURL(file);
            }
        }

        // AUTH SYSTEM
        function toggleAuth() {
            isRegistering =!isRegistering;
            document.getElementById('regFields').classList.toggle('hidden');
            document.getElementById('authTitle').textContent = isRegistering? 'Register Now' : 'Login to Account';
            document.getElementById('authBtn').textContent = isRegistering? 'Register' : 'Login';
            document.getElementById('toggleText').textContent = isRegistering? 'Have account? Login here' : 'No account? Register here';
        }

        function handleAuth() {
            const username = document.getElementById('username').value.trim();
            const password = document.getElementById('password').value.trim();

            if (!username ||!password) return alert('Fill in username and password!');

            if (isRegistering) {
                const fullName = document.getElementById('fullName').value.trim();
                const phone = document.getElementById('phone').value.trim();
                if (!fullName ||!phone) return alert('Fill in full name and phone number!');

                if (users.find(u => u.username === username)) return alert('Username taken. Choose another!');

                const newUser = {
                    id: Date.now(),
                    username,
                    password,
                    fullName,
                    phone
                };
                users.push(newUser);
                alert('Registered! Login now.');
                toggleAuth();
                document.getElementById('username').value = '';
                document.getElementById('password').value = '';
            } else {
                const user = users.find(u => u.username === username && u.password === password);
                if (!user) return alert('Wrong username or password!');

                currentUser = user;
                updateNav();

                if (username === ADMIN_USERNAME) {
                    showAdmin();
                } else {
                    showDashboard();
                }
            }
        }

        function logout() {
            currentUser = null;
            updateNav();
            showMarket();
        }

        function updateNav() {
            if (currentUser) {
                document.getElementById('loginBtn').classList.add('hidden');
                document.getElementById('dashBtn').classList.remove('hidden');
                document.getElementById('logoutBtn').classList.remove('hidden');
                document.getElementById('sellerName').textContent = currentUser.fullName;

                if (currentUser.username === ADMIN_USERNAME) {
                    document.getElementById('adminBtn').classList.remove('hidden');
                } else {
                    document.getElementById('adminBtn').classList.add('hidden');
                }
            } else {
                document.getElementById('loginBtn').classList.remove('hidden');
                document.getElementById('dashBtn').classList.add('hidden');
                document.getElementById('logoutBtn').classList.add('hidden');
                document.getElementById('adminBtn').classList.add('hidden');
            }
        }

        // NAVIGATION
        function showLogin() {
            hideAll();
            document.getElementById('authScreen').classList.remove('hidden');
        }

        function showMarket() {
            hideAll();
            document.getElementById('marketScreen').classList.remove('hidden');
            loadAllProducts();
        }

        function showDashboard() {
            if (!currentUser) return showLogin();
            hideAll();
            document.getElementById('dashboardScreen').classList.remove('hidden');
            document.getElementById('sellerContact').value = currentUser.phone;
            loadMyItems();
        }

        function showAdmin() {
            if (!currentUser || currentUser.username!== ADMIN_USERNAME) {
                alert('Access Denied! Admin only.');
                return showMarket();
            }
            hideAll();
            document.getElementById('adminScreen').classList.remove('hidden');
            loadAdminData();
        }

        function hideAll() {
            document.getElementById('authScreen').classList.add('hidden');
            document.getElementById('marketScreen').classList.add('hidden');
            document.getElementById('dashboardScreen').classList.add('hidden');
            document.getElementById('adminScreen').classList.add('hidden');
        }

        // ADMIN FUNCTIONS
        function loadAdminData() {
            document.getElementById('totalUsers').textContent = users.length;
            document.getElementById('totalProducts').textContent = products.length;
            const sellers = [...new Set(products.map(p => p.sellerId))].length;
            document.getElementById('totalSellers').textContent = sellers;

            const usersTable = document.getElementById('usersTable');
            if (users.length === 0) {
                usersTable.innerHTML = '<tr><td colspan="4">No users registered yet</td></tr>';
            } else {
                usersTable.innerHTML = users.map((u, index) => `
                    <tr>
                        <td>${index + 1}</td>
                        <td>${u.fullName}</td>
                        <td>${u.username} ${u.username === ADMIN_USERNAME? '👑' : ''}</td>
                        <td>${u.phone}</td>
                    </tr>
                `).join('');
            }

            const itemsTable = document.getElementById('allItemsTable');
            if (products.length === 0) {
                itemsTable.innerHTML = '<tr><td colspan="4">No products posted yet</td></tr>';
            } else {
                itemsTable.innerHTML = products.map(p => `
                    <tr>
                        <td>${p.name}</td>
                        <td>Ksh ${p.price.toLocaleString()}</td>
                        <td>${p.sellerName}</td>
                        <td>${p.sellerContact}</td>
                    </tr>
                `).join('');
            }
        }

        // MARKETPLACE LOGIC
        function loadAllProducts() {
            const div = document.getElementById('allProducts');
            if (products.length === 0) {
                div.innerHTML = '<p style="color:#c41e3a;">Market is still empty. Register and post your product!</p>';
                return;
            }

            div.innerHTML = products.map(p => `
                <div class="product-card">
                    <img src="${p.image}" alt="${p.name}">
                    <div class="product-info">
                        <h3>${p.name}</h3>
                        <p class="price">Ksh ${p.price.toLocaleString()}</p>
                        <p>${p.desc}</p>
                        <div class="seller-info">
                            <strong>Seller:</strong> ${p.sellerName}<br>
                            <span class="payment-badge">${p.paymentMode}</span> ${p.paymentNumber}<br>
                            <button class="btn" onclick="orderWhatsApp('${p.sellerContact}', '${p.name}', ${p.price})">
                                📱 Order via WhatsApp
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function postItem() {
            if (!currentUser) return alert('Login first!');
            if (!currentImageBase64) return alert('Please upload a photo!');

            const item = {
                id: Date.now(),
                sellerId: currentUser.id,
                sellerName: currentUser.fullName,
                name: document.getElementById('itemName').value,
                price: parseInt(document.getElementById('itemPrice').value),
                image: currentImageBase64,
                desc: document.getElementById('itemDesc').value,
                paymentMode: document.getElementById('paymentMode').value,
                paymentNumber: document.getElementById('paymentNumber').value,
                sellerContact: document.getElementById('sellerContact').value
            };

            if (!item.name ||!item.price ||!item.paymentNumber ||!item.sellerContact) {
                return alert('Fill all! Product, price, photo, payment and contact');
            }

            products.push(item);

            document.getElementById('itemName').value = 'T-Shirt';
            document.getElementById('itemPrice').value = '500';
            document.getElementById('itemImageFile').value = '';
            document.getElementById('imagePreview').style.display = 'none';
            document.getElementById('itemDesc').value = 'Quality product';
            document.getElementById('paymentNumber').value = '';
            currentImageBase64 = '';

            alert('Your product is in the market!');
            loadMyItems();
        }

        function loadMyItems() {
            const myItems = products.filter(p => p.sellerId === currentUser.id);
            const table = document.getElementById('myItemsTable');

            if (myItems.length === 0) {
                table.innerHTML = '<tr><td colspan="3">You haven\'t posted products yet</td></tr>';
                return;
            }

            table.innerHTML = myItems.map(p => `
                <tr>
                    <td>${p.name}</td>
                    <td>Ksh ${p.price.toLocaleString()}</td>
                    <td><button class="btn btn-red" style="padding:5px;" onclick="deleteItem(${p.id})">Delete</button></td>
                </tr>
            `).join('');
        }

        function deleteItem(id) {
            if (!confirm('Delete this product from market?')) return;
            products = products.filter(p => p.id!== id);
            loadMyItems();
            loadAllProducts();
        }

        function orderWhatsApp(phone, item, price) {
            const msg = `Hi, I saw ${item} on Narok Online Market.\n*Price:* Ksh ${price}\n Still available?`;
            const cleanPhone = phone.replace(/[^0-9]/g, '');
            const waPhone = cleanPhone.startsWith('0')? '254' + cleanPhone.substring(1) : cleanPhone;
            window.open(`https://wa.me/${waPhone}?text=${encodeURIComponent(msg)}`, '_blank');
        }

        // START APP
        updateNav();
        showMarket();

        // REGISTER SERVICE WORKER FOR APP
        if ('serviceWorker' in navigator) {
            const sw = `
                self.addEventListener('install', e => self.skipWaiting());
                self.addEventListener('fetch', e => e.respondWith(fetch(e.request).catch(() => caches.match(e.request))));
            `;
            const blob = new Blob([sw], {type: 'application/javascript'});
            navigator.serviceWorker.register(URL.createObjectURL(blob));
        }
    </script>
</body>
</html>
