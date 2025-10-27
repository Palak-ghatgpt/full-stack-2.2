<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Banking API with JWT Authentication</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      line-height: 1.6;
    }
    h1, h2 {
      color: #333;
    }
    pre.code {
      background-color: #f4f4f4;
      border: 1px solid #ccc;
      padding: 10px;
      overflow-x: auto;
    }
    code {
      font-family: Consolas, monospace;
      background-color: #eef;
      padding: 2px 4px;
      border-radius: 4px;
    }
  </style>
</head>
<body>
  <h1>Secure Banking API with JWT Authentication</h1>
  <p><strong>Objective:</strong> Build an Express.js backend that uses JWT tokens to protect sensitive banking operations (view balance, deposit, withdraw).</p>

  <h2>1. Setup & Dependencies</h2>
  <pre class="code"><code>
// In your project folder
npm init -y
npm install express jsonwebtoken body-parser
  </code></pre>

  <h2>2. server.js (Main file)</h2>
  <pre class="code"><code>
const express = require('express');
const bodyParser = require('body-parser');
const jwt = require('jsonwebtoken');

const app = express();
const PORT = process.env.PORT || 3000;
const SECRET_KEY = 'your_very_secret_key';  // In real apps use env var

app.use(bodyParser.json());

// Hardcoded user and account for demo
const user = {
  username: 'bankClient',
  password: 'bankPass',
  balance: 1000
};

// Login route => issues JWT if credentials valid
app.post('/login', (req, res) => {
  const { username, password } = req.body;

  if (username === user.username && password === user.password) {
    // Create token payload (could include user id, etc)
    const payload = { username: user.username };
    const token = jwt.sign(payload, SECRET_KEY, { expiresIn: '1h' });
    return res.json({ token });
  } else {
    return res.status(401).json({ message: 'Invalid username or password' });
  }
});

// Middleware: verify JWT token
function verifyToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  if (!authHeader) {
    return res.status(401).json({ message: 'Authorization header missing' });
  }

  const parts = authHeader.split(' ');
  if (parts.length !== 2 || parts[0] !== 'Bearer') {
    return res.status(401).json({ message: 'Invalid Authorization header format' });
  }

  const token = parts[1];
  jwt.verify(token, SECRET_KEY, (err, decoded) => {
    if (err) {
      return res.status(401).json({ message: 'Invalid or expired token' });
    }
    req.user = decoded;  // attach decoded payload
    next();
  });
}

// Protected routes
app.get('/balance', verifyToken, (req, res) => {
  res.json({ balance: user.balance });
});

app.post('/deposit', verifyToken, (req, res) => {
  const { amount } = req.body;
  if (typeof amount !== 'number' || amount <= 0) {
    return res.status(400).json({ message: 'Invalid deposit amount' });
  }
  user.balance += amount;
  res.json({ message: 'Deposit successful', balance: user.balance });
});

app.post('/withdraw', verifyToken, (req, res) => {
  const { amount } = req.body;
  if (typeof amount !== 'number' || amount <= 0) {
    return res.status(400).json({ message: 'Invalid withdrawal amount' });
  }
  if (amount > user.balance) {
    return res.status(400).json({ message: 'Insufficient balance' });
  }
  user.balance -= amount;
  res.json({ message: 'Withdrawal successful', balance: user.balance });
});

// Public route (no auth)
app.get('/public', (req, res) => {
  res.json({ message: 'This is a public endpoint – no token required.' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
  </code></pre>

  <h2>3. How to Test</h2>
  <ul>
    <li>Start the server: <code>node server.js</code></li>
    <li>Login to get token:  
      <code>curl -X POST http://localhost:3000/login -H "Content-Type: application/json" -d '{"username":"bankClient","password":"bankPass"}'</code> → receive JSON with token.</li>
    <li>Access public endpoint:  
      <code>curl http://localhost:3000/public</code> → should succeed without token.</li>
    <li>Access protected endpoint without token:  
      <code>curl http://localhost:3000/balance</code> → should get 401 Unauthorized.</li>
    <li>Access protected endpoint with token:  
      <code>curl http://localhost:3000/balance -H "Authorization: Bearer &lt;token&gt;"</code> → should return balance.</li>
    <li>Deposit money:  
      <code>curl -X POST http://localhost:3000/deposit -H "Content-Type: application/json" -H "Authorization: Bearer &lt;token&gt;" -d '{"amount":500}'</code> → success & new balance.</li>
    <li>Withdraw money (valid):  
      <code>curl -X POST http://localhost:3000/withdraw -H "Content-Type: application/json" -H "Authorization: Bearer &lt;token&gt;" -d '{"amount":200}'</code></li>
    <li>Withdraw money (insufficient):  
      <code>curl -X POST http://localhost:3000/withdraw -H "Content-Type: application/json" -H "Authorization: Bearer &lt;token&gt;" -d '{"amount":2000}'</code> → should return error “Insufficient balance”.</li>
  </ul>

  <h2>4. Summary</h2>
  <p>This example shows how to:</p>
  <ol>
    <li>Create a login route that issues a JWT token when credentials are valid.</li>
    <li>Use middleware to verify the JWT token in the Authorization header. :contentReference[oaicite:2]{index=2}</li>
    <li>Protect sensitive banking routes (/balance, /deposit, /withdraw) so that only authenticated users with a valid token can access them.</li>
    <li>Handle common error scenarios: missing token, invalid token, invalid amounts, insufficient balance.</li>
  </ol>
  <p>You can extend this example by storing users and account balances in a database, hashing passwords, adding refresh tokens, logging transactions, etc.</p>

</body>
</html>
