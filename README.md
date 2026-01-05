# CoolStuff
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>CoolStuff</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { margin:0; font-family: Arial, sans-serif; background:#f5f5f5; }
    header { background:#0f172a; color:white; padding:20px; text-align:center; }
    nav { display:flex; justify-content:center; gap:10px; background:#1e293b; padding:10px; flex-wrap:wrap; }
    nav button { background:#334155; color:white; border:none; padding:10px 15px; cursor:pointer; border-radius:6px; }
    nav button:hover { background:#475569; }
    .container { padding:20px; max-width:1200px; margin:auto; }
    .products { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:20px; }
    .card { background:white; border-radius:12px; box-shadow:0 10px 20px rgba(0,0,0,.1); padding:15px; }
    .card img { width:100%; border-radius:10px; height:200px; object-fit:cover; }
    .card h4 { margin:10px 0 5px; }
    .card p { margin:0 0 10px; }
    .account, .admin { background:white; padding:20px; border-radius:12px; margin-top:30px; box-shadow:0 10px 20px rgba(0,0,0,.1); }
    input, select { width:100%; padding:10px; margin:6px 0; border-radius:6px; border:1px solid #ccc; }
    .btn { background:#0f172a; color:white; padding:10px; border:none; width:100%; cursor:pointer; border-radius:6px; }
    .delete { background:#dc2626; margin-top:5px; }
    footer { text-align:center; padding:20px; color:#64748b; }
    .hidden { display:none; }
    .admin-link { font-size:12px; text-decoration:underline; cursor:pointer; color:#0f172a; margin-top:10px; display:block; text-align:center; }
  </style>
</head>
<body>

<header>
  <h1>CoolStuff</h1>
  <p>The CoolStuff Experience</p>
</header>

<nav>
  <button onclick="showCategory('Boy')">Boy</button>
  <button onclick="showCategory('Girl')">Girl</button>
  <button onclick="showCategory('Baby')">Baby</button>
  <button onclick="showCategory('CoolStuff')">Cool Stuff</button>
</nav>

<div class="container">
  <h2 id="categoryTitle">Cool Stuff</h2>
  <div class="products" id="productList"></div>

  <div class="account" id="accountBox">
    <h3>User Account</h3>
    <input id="username" placeholder="Username">
    <input id="password" type="password" placeholder="Password">
    <input id="card" placeholder="Optional: Card / Apple Pay / PayPal">
    <button class="btn" onclick="createAccount()">Create Account</button>
    <button class="btn" onclick="loginUser()">Login</button>
    <p id="accountMsg"></p>
  </div>

  <div class="admin hidden" id="adminPanel">
    <h3>Admin Panel</h3>
    <input id="name" placeholder="Product Name">
    <input id="price" placeholder="Price">
    <input id="image" placeholder="Image URL">
    <input id="link" placeholder="Optional: Product Link">
    <select id="categorySelect">
      <option>Boy</option>
      <option>Girl</option>
      <option>Baby</option>
      <option>CoolStuff</option>
    </select>
    <button class="btn" onclick="addProduct()">Add Product</button>
  </div>

  <span class="admin-link" onclick="toggleAdminLogin()">Optional: Admin Login</span>
  <div class="admin hidden" id="loginBox">
    <input id="adminPass" type="password" placeholder="Enter Admin Password">
    <button class="btn" onclick="loginAdmin()">Login</button>
  </div>
</div>

<footer>
  <p>© 2026 CoolStuff • Powered by You</p>
</footer>

<script src="https://www.paypal.com/sdk/js?client-id=YOUR_PAYPAL_CLIENT_ID&currency=USD"></script>
<script>
const ADMIN_PASSWORD = "Hockey08@";
let products = JSON.parse(localStorage.getItem('products')) || [];
let users = JSON.parse(localStorage.getItem('users')) || [];
let currentCategory = 'CoolStuff';
let currentUser = null;

function save(){
  localStorage.setItem('products', JSON.stringify(products));
  localStorage.setItem('users', JSON.stringify(users));
}

function showCategory(cat){
  currentCategory = cat;
  document.getElementById('categoryTitle').innerText = cat;
  render();
}

function render(){
  const list = document.getElementById('productList');
  list.innerHTML = '';
  products.filter(p=>p.category===currentCategory).forEach((p,i)=>{
    list.innerHTML += `<div class="card">
        <img src="${p.image}">
        <h4>${p.name}</h4>
        <p>$${p.price}</p>
        <div id="paypal-button-container-${i}"></div>
        ${document.getElementById('adminPanel').classList.contains('hidden') ? '' : `<button class="btn delete" onclick="deleteProduct(${i})">Delete</button>`}
      </div>`;
    if(currentUser){
      paypal.Buttons({
        style: { layout: 'vertical', color: 'gold', shape: 'rect', label: 'paypal', fundingicons: true },
        createOrder: (data, actions) => actions.order.create({ purchase_units: [{ amount: { value: p.price } }] }),
        onApprove: (data, actions) => actions.order.capture().then(details => alert('Transaction completed by ' + details.payer.name.given_name))
      }).render(`#paypal-button-container-${i}`);
    }
  });
}

function addProduct(){
  const cat = document.getElementById('categorySelect').value;
  products.push({ name:name.value, price:price.value, image:image.value, link:link.value, category:cat });
  save(); render();
}

function deleteProduct(i){ products.splice(i,1); save(); render(); }

function createAccount(){
  const user = username.value.trim();
  const pass = password.value;
  const cardInfo = card.value.trim();
  if(!user || !pass){ accountMsg.innerText = 'Enter username and password'; return; }
  if(users.find(u=>u.username===user)){ accountMsg.innerText='Username already exists'; return; }
  users.push({username:user,password:pass,payment:cardInfo});
  save();
  accountMsg.innerText='Account created! You can now login.';
}

function loginUser(){
  const user = username.value.trim();
  const pass = password.value;
  const found = users.find(u=>u.username===user && u.password===pass);
  if(found){ currentUser = user; accountMsg.innerText=`Welcome, ${user}!`; document.getElementById('accountBox').classList.add('hidden'); render(); }
  else accountMsg.innerText='Invalid username or password';
}

function loginAdmin(){
  if(adminPass.value === ADMIN_PASSWORD){ document.getElementById('adminPanel').classList.remove('hidden'); document.getElementById('loginBox').classList.add('hidden'); render(); }
  else alert('Wrong password');
}

function toggleAdminLogin(){ document.getElementById('loginBox').classList.toggle('hidden'); }

render();
</script>

</body>
</html>
