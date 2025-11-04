# Admire Oil Order Tracker

Live Demo: https://YOUR-USERNAME.github.io/admire-oil-tracker/

---

## How to Test

| Role | Login |
|------|-------|
| **Customer** | No login – just fill form |
| **Admin** | `admin` / `admin123` |
| **Branch** | e.g. `arusha` / `branch123` |

---

**Data is saved in browser** – works on **phone & laptop**

---

## For Developers (Optional)

```bash
# Clone & edit locally
git clone https://github.com/YOUR-USERNAME/admire-oil-tracker.git
cd admire-oil-tracker
# Edit index.html → git add . → git commit -m "update" → git push
---

### 4. Add the `index.html` File

Now click **“Add file” → “Create new file”**

**Name the file**: `index.html`

**Paste the full HTML code below** (this is your **complete tracker** – clean, no charts, fully working):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Admire Oil Order Tracker</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --black: #000000;
            --green: #10b981;
            --blue: #2563eb;
            --white: #ffffff;
            --light-gray: #f8f9fa;
            --border: #e2e8f0;
        }
        * { margin:0; padding:0; box-sizing:border-box; }
        body {
            font-family: 'Inter', sans-serif;
            background: var(--white);
            color: var(--black);
            line-height: 1.6;
        }
        .container { max-width: 1400px; margin: 0 auto; padding: 20px; }

        /* Header */
        header {
            background: var(--blue);
            color: var(--white);
            border-radius: 12px;
            margin-bottom: 30px;
            box-shadow: 0 4px 12px rgba(0,0,0,.1);
            position: sticky;
            top: 20px;
            z-index: 1000;
        }
        .logo {
            text-align: center;
            padding: 20px;
            font-size: 1.8rem;
            font-weight: 700;
        }
        .nav-tabs {
            display: flex;
            justify-content: center;
            list-style: none;
            background: rgba(255,255,255,0.1);
            border-top: 1px solid rgba(255,255,255,0.2);
        }
        .nav-tabs a {
            flex: 1;
            padding: 16px 20px;
            color: var(--white);
            font-weight: 600;
            text-align: center;
            text-decoration: none;
            transition: all 0.3s;
        }
        .nav-tabs a:hover { background: rgba(255,255,255,0.15); }
        .nav-tabs a.active {
            background: var(--white);
            color: var(--blue);
            font-weight: 700;
        }

        .tab-content { display: none; animation: fadeIn 0.5s ease; }
        .tab-content.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        /* Cards */
        .card {
            background: var(--white);
            border: 1px solid var(--border);
            border-radius: 12px;
            overflow: hidden;
            margin-bottom: 24px;
            box-shadow: 0 4px 12px rgba(0,0,0,.08);
        }
        .card-header {
            background: var(--blue);
            color: var(--white);
            padding: 16px 24px;
            font-weight: 600;
            font-size: 1.3rem;
        }
        .card-body { padding: 24px; }

        /* Form */
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 20px;
        }
        .form-group {
            display: flex;
            flex-direction: column;
        }
        label {
            color: var(--black);
            font-weight: 600;
            margin-bottom: 8px;
            font-size: 0.95rem;
        }
        input, select {
            padding: 14px 16px;
            border: 1px solid var(--border);
            border-radius: 8px;
            background: var(--white);
            color: var(--black);
            font-size: 1rem;
            transition: border 0.3s;
        }
        input::placeholder { color: #9ca3af; }
        input:focus, select:focus {
            outline: none;
            border-color: var(--blue);
            box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.1);
        }
        .btn {
            padding: 12px 16px;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 1rem;
        }
        .btn-green {
            background: var(--green);
            color: var(--white);
        }
        .btn-green:hover { background: #059669; }
        .btn-blue {
            background: var(--blue);
            color: var(--white);
        }
        .btn-blue:hover { background: #1d4ed8; }
        .btn-danger {
            background: #dc2626;
            color: var(--white);
        }
        .btn-sm { padding: 6px 12px; font-size: 0.9rem; }

        /* Table */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 16px;
            background: var(--white);
            border-radius: 8px;
            overflow: hidden;
            border: 1px solid var(--border);
        }
        th, td {
            padding: 12px 14px;
            text-align: left;
            border-bottom: 1px solid var(--border);
            font-size: 0.9rem;
        }
        th {
            background: var(--blue);
            color: var(--white);
            font-weight: 600;
            text-transform: uppercase;
            font-size: 0.8rem;
        }
        tr:hover {
            background: #f8fafc;
        }
        .status {
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            color: var(--white);
        }
        .status.pending { background: #f59e0b; }
        .status.approved { background: var(--green); }
        .status.delivered { background: var(--blue); }
        .status.rejected { background: #dc2626; }

        /* Compact Dashboard */
        .dashboard-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            flex-wrap: wrap;
            gap: 12px;
        }
        .search-box {
            flex: 1;
            max-width: 400px;
        }
        .search-box input {
            width: 100%;
            padding: 10px 14px;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 0.95rem;
        }
        .stats-mini {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }
        .stat-mini {
            background: var(--light-gray);
            padding: 10px 16px;
            border-radius: 8px;
            font-size: 0.9rem;
            min-width: 100px;
            text-align: center;
        }
        .stat-mini strong {
            display: block;
            font-size: 1.3rem;
            color: var(--blue);
            font-weight: 700;
        }

        /* Login */
        .login-form {
            max-width: 420px;
            margin: 80px auto;
            padding: 40px;
            background: var(--white);
            border: 1px solid var(--border);
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 4px 16px rgba(0,0,0,.1);
        }
        .login-form h2 {
            color: var(--blue);
            margin-bottom: 24px;
            font-weight: 700;
        }

        /* Toast */
        .toast {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: var(--green);
            color: var(--white);
            padding: 14px 24px;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,.15);
            z-index: 2000;
            font-weight: 500;
        }

        .hidden { display: none; }

        @media (max-width: 768px) {
            .nav-tabs { flex-direction: column; }
            .form-grid { grid-template-columns: 1fr; }
            .dashboard-header { flex-direction: column; align-items: stretch; }
            .search-box { max-width: 100%; }
            .stats-mini { justify-content: center; }
        }
    </style>
</head>
<body>

<div class="container">

    <div class="logo">Admire Oil Order Tracker</div>

    <header>
        <ul class="nav-tabs">
            <li><a href="#customer" class="active" data-tab="customer">Customer</a></li>
            <li><a href="#admin" data-tab="admin">Admin HQ</a></li>
            <li><a href="#branch" data-tab="branch">Branch</a></li>
        </ul>
    </header>

    <!-- CUSTOMER -->
    <div id="customer" class="tab-content active">
        <div class="card">
            <div class="card-header">Place Fuel Order</div>
            <div class="card-body">
                <div class="form-grid">
                    <div class="form-group">
                        <label>Company Name</label>
                        <input type="text" id="custCompany" placeholder="e.g. ABC Logistics">
                    </div>
                    <div class="form-group">
                        <label>Destination Branch</label>
                        <select id="custBranch">
                            <option value="">Select Branch</option>
                            <option value="Arusha">Arusha</option>
                            <option value="Dodoma">Dodoma</option>
                            <option value="Mwanza">Mwanza</option>
                            <option value="Mbeya Iganjo">Mbeya Iganjo</option>
                            <option value="Kahama">Kahama</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Truck Plate</label>
                        <input type="text" id="custPlate" placeholder="e.g. T 123 ABC">
                    </div>
                    <div class="form-group">
                        <label>Product</label>
                        <select id="custProduct">
                            <option value="Diesel">Diesel</option>
                            <option value="Petrol">Petrol</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Quantity (Liters)</label>
                        <input type="number" id="custQty" min="1" placeholder="e.g. 5000">
                    </div>
                    <div class="form-group">
                        <button id="submitOrder" class="btn btn-green">Submit Order</button>
                    </div>
                </div>
            </div>
        </div>

        <div id="orderSuccess" class="hidden">
            <div class="card">
                <div class="card-body" style="text-align:center; padding:40px;">
                    <h3 style="color:var(--green); margin-bottom:16px;">Order Submitted!</h3>
                    <p>Your order has been received and is pending approval.</p>
                    <p><strong>Order ID:</strong> <span id="successOrderId"></span></p>
                </div>
            </div>
        </div>
    </div>

    <!-- ADMIN HQ -->
    <div id="admin" class="tab-content">
        <div id="adminLogin" class="login-form">
            <h2>Admin HQ Login</h2>
            <form id="adminLoginForm">
                <div class="form-group"><input type="text" id="adminUser" placeholder="Username"></div>
                <div class="form-group"><input type="password" id="adminPass" placeholder="Password"></div>
                <button type="submit" class="btn btn-blue">Login</button>
            </form>
        </div>
        <div id="adminDashboard" class="hidden">
            <div class="card">
                <div class="card-body">
                    <div class="dashboard-header">
                        <div class="search-box">
                            <input type="text" id="adminSearch" placeholder="Search by ID, Company, Plate, Branch...">
                        </div>
                        <div class="stats-mini">
                            <div class="stat-mini"><strong id="totalOrders">0</strong> Total</div>
                            <div class="stat-mini"><strong id="pendingOrders">0</strong> Pending</div>
                            <div class="stat-mini"><strong id="approvedOrders">0</strong> Approved</div>
                            <div class="stat-mini"><strong id="deliveredOrders">0</strong> Delivered</div>
                        </div>
                    </div>
                    <div id="adminOrdersTable"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- BRANCH -->
    <div id="branch" class="tab-content">
        <div id="branchLogin" class="login-form">
            <h2>Branch Login</h2>
            <form id="branchLoginForm">
                <div class="form-group"><input type="text" id="branchUser" placeholder="Branch Username (e.g. arusha)"></div>
                <div class="form-group"><input type="password" id="branchPass" placeholder="Password"></div>
                <button type="submit" class="btn btn-blue">Login</button>
            </form>
        </div>
        <div id="branchDashboard" class="hidden">
            <div class="card">
                <div class="card-header" id="branchNameHeader"></div>
                <div class="card-body">
                    <div id="branchOrdersTable"></div>
                </div>
            </div>
        </div>
    </div>

</div>

<div id="toastContainer"></div>

<script>
let orders = JSON.parse(localStorage.getItem('admireOrders') || '[]');
const ADMIN = { user: 'admin', pass: 'admin123' };
const BRANCHES = {
    arusha: { pass: 'branch123', name: 'Arusha' },
    dodoma: { pass: 'branch123', name: 'Dodoma' },
    mwanza: { pass: 'branch123', name: 'Mwanza' },
    'mbeya iganjo': { pass: 'branch123', name: 'Mbeya Iganjo' },
    kahama: { pass: 'branch123', name: 'Kahama' }
};

function save() { localStorage.setItem('admireOrders', JSON.stringify(orders)); }
function id() { return 'ORD' + Date.now().toString().slice(-6); }
function toast(msg) {
    const t = document.createElement('div');
    t.className = 'toast';
    t.textContent = msg;
    document.getElementById('toastContainer').appendChild(t);
    setTimeout(() => t.remove(), 3000);
}
function formatDate(date) {
    return new Date(date).toLocaleString('en-US', { dateStyle: 'short', timeStyle: 'short' });
}

document.querySelectorAll('.nav-tabs a').forEach(a => {
    a.addEventListener('click', e => {
        e.preventDefault();
        document.querySelectorAll('.nav-tabs a').forEach(x => x.classList.remove('active'));
        document.querySelectorAll('.tab-content').forEach(x => x.classList.remove('active'));
        a.classList.add('active');
        document.getElementById(a.getAttribute('data-tab')).classList.add('active');
    });
});

document.getElementById('submitOrder').onclick = () => {
    const c = document.getElementById('custCompany').value.trim();
    const b = document.getElementById('custBranch').value;
    const p = document.getElementById('custPlate').value.trim();
    const pr = document.getElementById('custProduct').value;
    const q = document.getElementById('custQty').value;
    if (!c || !b || !p || !q) return alert('Fill all fields');
    const order = {
        id: id(),
        company: c,
        branch: b,
        plate: p,
        product: pr,
        quantity: +q,
        status: 'Pending',
        placedAt: new Date().toISOString(),
        deliveredAt: null
    };
    orders.push(order);
    save();
    toast(`Order ${order.id} submitted to ${b}`);
    document.querySelectorAll('#customer input, #customer select').forEach(x => x.value = '');
    document.getElementById('successOrderId').textContent = order.id;
    document.getElementById('orderSuccess').classList.remove('hidden');
};

document.getElementById('adminLoginForm').onsubmit = e => {
    e.preventDefault();
    const u = document.getElementById('adminUser').value;
    const p = document.getElementById('adminPass').value;
    if (u === ADMIN.user && p === ADMIN.pass) {
        document.getElementById('adminLogin').classList.add('hidden');
        document.getElementById('adminDashboard').classList.remove('hidden');
        renderAdmin();
        document.getElementById('adminSearch').addEventListener('input', renderAdmin);
    } else alert('Wrong credentials');
};

function renderAdmin() {
    const search = document.getElementById('adminSearch').value.toLowerCase();
    const filtered = orders.filter(o =>
        o.id.toLowerCase().includes(search) ||
        o.company.toLowerCase().includes(search) ||
        o.plate.toLowerCase().includes(search) ||
        o.branch.toLowerCase().includes(search)
    );
    const stats = {
        total: orders.length,
        pending: orders.filter(o => o.status === 'Pending').length,
        approved: orders.filter(o => o.status === 'Approved').length,
        delivered: orders.filter(o => o.status === 'Delivered').length
    };
    document.getElementById('totalOrders').textContent = stats.total;
    document.getElementById('pendingOrders').textContent = stats.pending;
    document.getElementById('approvedOrders').textContent = stats.approved;
    document.getElementById('deliveredOrders').textContent = stats.delivered;

    const tbl = document.getElementById('adminOrdersTable');
    tbl.innerHTML = `<table>
        <tr><th>ID</th><th>Company</th><th>Branch</th><th>Plate</th><th>Product</th><th>Qty</th><th>Status</th><th>Placed</th><th>Delivered</th><th>Action</th></tr>
    </table>`;
    const table = tbl.querySelector('table');
    filtered.forEach(o => {
        const r = document.createElement('tr');
        const s = `<span class="status ${o.status.toLowerCase()}">${o.status}</span>`;
        const placed = formatDate(o.placedAt);
        const delivered = o.deliveredAt ? formatDate(o.deliveredAt) : '—';
        let action = '—';
        if (o.status === 'Pending') {
            action = `<button class="btn btn-green btn-sm" onclick="approve('${o.id}')">Approve</button>
                      <button class="btn btn-danger btn-sm" onclick="reject('${o.id}')">Reject</button>`;
        } else if (o.status === 'Delivered') {
            action = `<span style="color:#2563eb; font-weight:600;">Delivered</span>`;
        }
        r.innerHTML = `<td>${o.id}</td><td>${o.company}</td><td>${o.branch}</td><td>${o.plate}</td><td>${o.product}</td><td>${o.quantity}</td><td>${s}</td><td>${placed}</td><td>${delivered}</td><td>${action}</td>`;
        table.appendChild(r);
    });
}

window.approve = id => { const o = orders.find(x => x.id === id); o.status = 'Approved'; save(); toast('Approved'); renderAdmin(); renderBranchIfOpen(); };
window.reject = id => { const o = orders.find(x => x.id === id); o.status = 'Rejected'; save(); toast('Rejected'); renderAdmin(); renderBranchIfOpen(); };

let currentBranch = '';
document.getElementById('branchLoginForm').onsubmit = e => {
    e.preventDefault();
    const u = document.getElementById('branchUser').value.toLowerCase();
    const p = document.getElementById('branchPass').value;
    const b = BRANCHES[u];
    if (b && p === b.pass) {
        currentBranch = u;
        document.getElementById('branchLogin').classList.add('hidden');
        document.getElementById('branchDashboard').classList.remove('hidden');
        document.getElementById('branchNameHeader').textContent = `${b.name} Branch`;
        renderBranch();
    } else alert('Invalid');
};

function renderBranch() {
    const tbl = document.getElementById('branchOrdersTable');
    const list = orders.filter(o => o.branch.toLowerCase() === BRANCHES[currentBranch].name.toLowerCase());
    tbl.innerHTML = `<table>
        <tr><th>ID</th><th>Company</th><th>Plate</th><th>Product</th><th>Qty</th><th>Status</th><th>Placed</th><th>Delivered</th><th>Action</th></tr>
    </table>`;
    const table = tbl.querySelector('table');
    list.forEach(o => {
        const r = document.createElement('tr');
        const s = `<span class="status ${o.status.toLowerCase()}">${o.status}</span>`;
        const placed = formatDate(o.placedAt);
        const delivered = o.deliveredAt ? formatDate(o.deliveredAt) : '—';
        const a = o.status === 'Approved' ? `<button class="btn btn-green btn-sm" onclick="markDelivered('${o.id}')">Mark Delivered</button>` : '—';
        r.innerHTML = `<td>${o.id}</td><td>${o.company}</td><td>${o.plate}</td><td>${o.product}</td><td>${o.quantity}</td><td>${s}</td><td>${placed}</td><td>${delivered}</td><td>${a}</td>`;
        table.appendChild(r);
    });
}
function renderBranchIfOpen() { if (!document.getElementById('branchDashboard').classList.contains('hidden')) renderBranch(); }
window.markDelivered = id => { const o = orders.find(x => x.id === id); o.status = 'Delivered'; o.deliveredAt = new Date().toISOString(); save(); toast('Delivered'); renderAdmin(); renderBranchIfOpen(); };
</script>

</body>
</html>
