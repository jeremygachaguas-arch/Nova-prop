<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NovaProp Kenya • Funded Trading</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
    body { font-family: 'Inter', system-ui, sans-serif; }
    .card-hover { transition: all 0.3s ease; }
    .card-hover:hover { transform: translateY(-8px); box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.2); }
    .price { font-feature-settings: "tnum"; }
  </style>
</head>
<body class="bg-zinc-950 text-white min-h-screen">

  <!-- Top Nav -->
  <nav class="border-b border-zinc-800 bg-zinc-900 sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-6 py-5 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-blue-600 rounded-2xl flex items-center justify-center text-2xl font-bold">N</div>
        <div>
          <span class="font-bold text-3xl tracking-tighter">NovaProp</span>
          <span class="text-xs block -mt-1 text-blue-400">KENYA</span>
        </div>
      </div>
      <div class="flex items-center gap-8 text-sm">
        <button onclick="switchTab(0)" id="nav-0" class="tab-btn active">Home</button>
        <button onclick="switchTab(1)" id="nav-1" class="tab-btn">Dashboard</button>
        <button onclick="switchTab(2)" id="nav-2" class="tab-btn">Trade</button>
        <button onclick="switchTab(3)" id="nav-3" class="tab-btn">Admin</button>
        <button onclick="toggleLogin()" class="bg-blue-600 hover:bg-blue-700 px-6 py-2.5 rounded-2xl text-sm font-medium transition" id="auth-btn">Logout</button>
      </div>
    </div>
  </nav>

  <!-- Tab Contents -->
  <div id="tab-0" class="tab-content">
    <!-- Landing Page -->
    <div class="max-w-7xl mx-auto px-6 pt-20 pb-16 text-center">
      <div class="inline-flex items-center gap-2 bg-zinc-900 border border-zinc-700 rounded-full px-5 py-1.5 text-sm mb-6">
        🇰🇪 Nairobi • East Africa's Leading Prop Firm
      </div>
      <h1 class="text-6xl md:text-7xl font-bold tracking-tighter leading-tight mb-6">
        Trade Big.<br>Keep <span class="text-blue-500">80%</span> of Profits.
      </h1>
      <p class="max-w-2xl mx-auto text-xl text-zinc-400">Pass the challenge. Get funded up to KES 13 Million. Withdraw via M-Pesa instantly.</p>
      <div class="flex gap-4 justify-center mt-12">
        <button onclick="switchTab(1)" class="bg-blue-600 hover:bg-blue-700 px-10 py-4 rounded-2xl text-lg font-semibold">Get Funded Now</button>
        <button onclick="alert('Demo video would play here')" class="border border-zinc-700 hover:bg-zinc-900 px-10 py-4 rounded-2xl text-lg font-semibold">Watch 90-sec Demo</button>
      </div>
    </div>

    <!-- How it Works -->
    <div class="max-w-7xl mx-auto px-6 py-20 border-t border-zinc-800">
      <h2 class="text-4xl font-semibold text-center mb-12">Simple 3-Step Process</h2>
      <div class="grid md:grid-cols-3 gap-8">
        <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-10 text-center card-hover">
          <div class="w-16 h-16 mx-auto mb-6 bg-blue-600/10 rounded-2xl flex items-center justify-center text-4xl">💰</div>
          <h3 class="text-2xl font-semibold mb-3">1. Buy Challenge</h3>
          <p class="text-zinc-400">Pay once via M-Pesa and start trading a demo account.</p>
        </div>
        <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-10 text-center card-hover">
          <div class="w-16 h-16 mx-auto mb-6 bg-blue-600/10 rounded-2xl flex items-center justify-center text-4xl">📈</div>
          <h3 class="text-2xl font-semibold mb-3">2. Pass Challenge</h3>
          <p class="text-zinc-400">Hit 10% profit without breaking drawdown rules.</p>
        </div>
        <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-10 text-center card-hover">
          <div class="w-16 h-16 mx-auto mb-6 bg-blue-600/10 rounded-2xl flex items-center justify-center text-4xl">🏦</div>
          <h3 class="text-2xl font-semibold mb-3">3. Get Funded</h3>
          <p class="text-zinc-400">Trade our capital and keep up to 80% of profits.</p>
        </div>
      </div>
    </div>

    <!-- Challenges -->
    <div class="max-w-7xl mx-auto px-6 py-20 bg-zinc-900">
      <h2 class="text-4xl font-semibold text-center mb-4">Challenge Tiers</h2>
      <p class="text-center text-zinc-400 mb-12">One-time fee • Unlimited time • 80/20 profit split</p>
      
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6" id="challenge-list">
        <!-- Populated by JS -->
      </div>
    </div>
  </div>

  <!-- Dashboard Tab -->
  <div id="tab-1" class="tab-content hidden max-w-7xl mx-auto px-6 py-12">
    <div class="flex justify-between items-end mb-10">
      <div>
        <div class="text-sm text-zinc-500">Welcome back</div>
        <div class="text-4xl font-semibold" id="user-name">Melcie Kamau</div>
      </div>
      <div class="text-right">
        <div class="text-sm text-zinc-500">Funded Balance</div>
        <div class="text-4xl font-mono font-bold text-emerald-400" id="funded-balance">KES 50,000</div>
      </div>
    </div>

    <div class="grid md:grid-cols-12 gap-6">
      <div class="md:col-span-5 bg-zinc-900 border border-zinc-700 rounded-3xl p-10">
        <div class="text-zinc-400 text-sm">ACCOUNT BALANCE</div>
        <div class="text-6xl font-mono font-bold mt-4" id="balance">KES 12,450</div>
        <div class="mt-6 text-green-400 flex items-center gap-2">
          <i class="fas fa-arrow-trend-up"></i> 
          Today: +KES 320 (+2.6%)
        </div>
      </div>
      <div class="md:col-span-7 grid grid-cols-2 gap-6">
        <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-8">
          <div class="text-zinc-400">Current Drawdown</div>
          <div class="text-6xl font-bold text-orange-400 mt-6" id="drawdown">2.8%</div>
          <div class="text-xs text-zinc-500">Max: 10%</div>
        </div>
        <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-8">
          <div class="text-zinc-400">Profit Target</div>
          <div class="mt-6 h-4 bg-zinc-800 rounded-full overflow-hidden">
            <div class="h-full bg-green-500 w-[85%]"></div>
          </div>
          <div class="text-5xl font-bold mt-4">85%</div>
          <div class="text-green-400 text-sm">Funded Phase</div>
        </div>
      </div>
    </div>

    <div class="mt-12 bg-zinc-900 border border-zinc-700 rounded-3xl p-10">
      <h3 class="font-semibold mb-6 flex items-center gap-2"><i class="fas fa-bell"></i> Notifications</h3>
      <div class="space-y-4">
        <div class="bg-zinc-800/70 p-5 rounded-2xl flex gap-4">
          <span class="text-2xl">🎉</span>
          <div>Congratulations! You passed Phase 1. Moving to Verification.</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Trading Tab -->
  <div id="tab-2" class="tab-content hidden max-w-5xl mx-auto px-6 py-12">
    <div class="text-center mb-12">
      <div class="text-emerald-400 text-sm font-medium">DEMO TRADING TERMINAL</div>
      <div class="text-5xl font-bold tracking-tighter">EUR/USD Simulator</div>
    </div>

    <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-12">
      <div class="flex justify-between items-center mb-12">
        <div>
          <div class="text-zinc-400 text-sm">LIVE PRICE</div>
          <div id="live-price" class="text-7xl font-mono font-bold text-emerald-400">145.67</div>
        </div>
        <div class="text-right">
          <div class="text-zinc-400 text-sm">TODAY'S P/L</div>
          <div id="trade-pnl" class="text-5xl font-bold text-green-400">+KES 1,240</div>
        </div>
      </div>

      <div class="flex gap-6 justify-center">
        <button onclick="executeTrade('buy')" class="flex-1 max-w-md bg-green-600 hover:bg-green-700 py-10 rounded-3xl text-3xl font-bold transition active:scale-95">BUY (LONG)</button>
        <button onclick="executeTrade('sell')" class="flex-1 max-w-md bg-red-600 hover:bg-red-700 py-10 rounded-3xl text-3xl font-bold transition active:scale-95">SELL (SHORT)</button>
      </div>

      <div class="mt-12 text-center text-xs text-zinc-500">
        Simulated prices • No real market connection • For demo only
      </div>
    </div>
  </div>

  <!-- Admin Tab -->
  <div id="tab-3" class="tab-content hidden max-w-7xl mx-auto px-6 py-12">
    <h1 class="text-4xl font-bold mb-10">Admin Demo Panel</h1>
    <div class="grid grid-cols-3 gap-6 mb-12">
      <div class="bg-zinc-900 p-8 rounded-3xl border border-zinc-700">
        <div class="text-zinc-400">Total Traders</div>
        <div class="text-6xl font-bold mt-4">1,284</div>
      </div>
      <div class="bg-zinc-900 p-8 rounded-3xl border border-zinc-700">
        <div class="text-zinc-400">Total Funded</div>
        <div class="text-6xl font-bold mt-4 text-green-400">KES 87.4M</div>
      </div>
      <div class="bg-zinc-900 p-8 rounded-3xl border border-zinc-700">
        <div class="text-zinc-400">Payouts Today</div>
        <div class="text-6xl font-bold mt-4">18</div>
      </div>
    </div>

    <div class="bg-zinc-900 border border-zinc-700 rounded-3xl p-10">
      <h3 class="font-semibold mb-6">Pending Withdrawals</h3>
      <table class="w-full">
        <thead>
          <tr class="border-b border-zinc-800 text-left text-sm">
            <th class="py-4">Trader</th>
            <th class="py-4">Amount</th>
            <th class="py-4">Status</th>
            <th class="py-4 text-right">Action</th>
          </tr>
        </thead>
        <tbody id="payout-table">
          <!-- JS populated -->
        </tbody>
      </table>
    </div>
  </div>

  <!-- M-Pesa Modal -->
  <div id="mpesa-modal" class="hidden fixed inset-0 bg-black/90 flex items-center justify-center z-50">
    <div class="bg-zinc-900 rounded-3xl max-w-md w-full mx-4 p-8 border border-zinc-700">
      <h3 class="text-2xl font-semibold mb-2">M-Pesa Payment</h3>
      <p id="modal-challenge" class="text-zinc-400 mb-8"></p>
      
      <div class="bg-zinc-800 rounded-2xl p-8 text-center mb-8">
        <div class="text-sm text-zinc-500">Send to Business Number</div>
        <div class="font-mono text-4xl font-bold text-green-400 mt-2">123456</div>
        <div class="mt-6 text-xs text-zinc-500">Account: NovaProp Kenya</div>
      </div>

      <button onclick="simulateMpesaPayment()" class="w-full bg-green-600 hover:bg-green-700 py-5 rounded-2xl font-semibold text-lg flex items-center justify-center gap-3">
        <i class="fas fa-mobile-alt"></i> Confirm STK Push
      </button>
      <button onclick="closeModal()" class="mt-4 text-zinc-400 hover:text-white w-full text-sm">Cancel</button>
    </div>
  </div>

  <div class="max-w-7xl mx-auto px-6 py-12 text-center text-xs text-zinc-500 border-t border-zinc-800 mt-20">
    <strong>DEMO ONLY</strong> — This is a prototype for presentation purposes. No real trading, payments, or funding occurs.
    Built as an MVP for NovaProp Kenya investor demo.
  </div>

  <script>
    // Tailwind script already loaded via CDN
    function initTailwind() {
      // No extra needed
    }

    let currentUser = {
      name: "Melcie Kamau",
      balance: 12450,
      funded: 50000,
      drawdown: 2.8,
      pnl: 1240
    };

    let currentPrice = 145.67;
    let tradePnl = 1240;

    const challenges = [
      {name: "Starter", size: "10,000", price: 8500, target: "10%"},
      {name: "Growth", size: "25,000", price: 18500, target: "10%"},
      {name: "Pro", size: "50,000", price: 32500, target: "10%"},
      {name: "Elite", size: "100,000", price: 55000, target: "10%"}
    ];

    // Populate Challenges
    function populateChallenges() {
      const container = document.getElementById('challenge-list');
      container.innerHTML = '';
      challenges.forEach(ch => {
        const div = document.createElement('div');
        div.className = 'bg-zinc-900 border border-zinc-700 rounded-3xl p-8 card-hover';
        div.innerHTML = `
          <div class="text-blue-400 text-xs tracking-widest mb-1">ACCOUNT SIZE</div>
          <div class="text-5xl font-bold price">KES ${ch.size}</div>
          <div class="text-2xl text-zinc-400 mt-1 mb-8">Fee: KES ${ch.price.toLocaleString()}</div>
          <div class="space-y-3 text-sm mb-10">
            <div class="flex justify-between"><span class="text-zinc-400">Profit Target</span><span>${ch.target}</span></div>
            <div class="flex justify-between"><span class="text-zinc-400">Max Drawdown</span><span>10%</span></div>
            <div class="flex justify-between"><span class="text-zinc-400">Split</span><span class="text-green-400">80/20</span></div>
          </div>
          <button onclick="buyChallenge('${ch.name}', ${ch.price})" 
            class="w-full bg-white text-black py-4 rounded-2xl font-semibold hover:bg-zinc-100">
            Pay with M-Pesa
          </button>
        `;
        container.appendChild(div);
      });
    }

    // Tab Switching
    function switchTab(n) {
      document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
      document.getElementById(`tab-${n}`).classList.remove('hidden');
      
      document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active', 'text-blue-400'));
      document.getElementById(`nav-${n}`).classList.add('active', 'text-blue-400');
    }

    function toggleLogin() {
      const btn = document.getElementById('auth-btn');
      if (btn.textContent === 'Logout') {
        btn.textContent = 'Login';
        alert("Logged out (demo). Refresh to log back in.");
      } else {
        btn.textContent = 'Logout';
      }
    }

    // Buy Challenge
    let selectedChallenge = {};
    function buyChallenge(name, price) {
      selectedChallenge = {name, price};
      document.getElementById('modal-challenge').innerHTML = `
        <strong>${name} Challenge</strong><br>
        Amount: KES ${price.toLocaleString()}
      `;
      document.getElementById('mpesa-modal').classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('mpesa-modal').classList.add('hidden');
    }

    function simulateMpesaPayment() {
      const modal = document.getElementById('mpesa-modal');
      modal.innerHTML = `
        <div class="bg-zinc-900 rounded-3xl max-w-md w-full mx-4 p-12 text-center border border-green-600">
          <div class="text-6xl mb-6">✅</div>
          <div class="text-2xl font-semibold mb-2">Payment Successful!</div>
          <p class="text-green-400">KES ${selectedChallenge.price.toLocaleString()} received via M-Pesa</p>
          <p class="mt-8 text-zinc-400">Your ${selectedChallenge.name} Challenge is now active.</p>
          <button onclick="location.reload()" class="mt-10 bg-green-600 hover:bg-green-700 px-10 py-4 rounded-2xl">Go to Dashboard</button>
        </div>
      `;
      setTimeout(() => {
        switchTab(1);
      }, 1800);
    }

    // Trading Simulation
    function executeTrade(type) {
      const change = (Math.random() * 1.2 - 0.5).toFixed(2);
      currentPrice = Math.max(140, currentPrice + parseFloat(change));
      document.getElementById('live-price').textContent = currentPrice.toFixed(2);

      const pnlChange = type === 'buy' ? Math.floor(Math.random() * 450) + 80 : -Math.floor(Math.random() * 320);
      tradePnl += pnlChange;
      document.getElementById('trade-pnl').textContent = (tradePnl >= 0 ? '+' : '') + 'KES ' + tradePnl;
      document.getElementById('trade-pnl').className = `text-5xl font-bold ${tradePnl >= 0 ? 'text-green-400' : 'text-red-400'}`;

      if (Math.random() > 0.7) {
        alert(`Trade executed!\nType: ${type.toUpperCase()}\nPrice: ${currentPrice.toFixed(2)}\nP/L: KES ${pnlChange}`);
      }
    }

    // Populate Admin Payouts
    function populateAdmin() {
      const tbody = document.getElementById('payout-table');
      tbody.innerHTML = `
        <tr class="border-b border-zinc-800">
          <td class="py-6">John Mwangi</td>
          <td class="py-6 font-medium">KES 24,500</td>
          <td class="py-6"><span class="bg-yellow-500/20 text-yellow-400 px-5 py-1 rounded-full text-xs">Pending</span></td>
          <td class="py-6 text-right">
            <button onclick="approvePayout(this)" class="bg-green-600 hover:bg-green-700 px-8 py-2 rounded-2xl text-sm">Approve & Pay M-Pesa</button>
          </td>
        </tr>
        <tr>
          <td class="py-6">Aisha Otieno</td>
          <td class="py-6 font-medium">KES 18,700</td>
          <td class="py-6"><span class="bg-yellow-500/20 text-yellow-400 px-5 py-1 rounded-full text-xs">Pending</span></td>
          <td class="py-6 text-right">
            <button onclick="approvePayout(this)" class="bg-green-600 hover:bg-green-700 px-8 py-2 rounded-2xl text-sm">Approve & Pay M-Pesa</button>
          </td>
        </tr>
      `;
    }

    function approvePayout(btn) {
      btn.textContent = "✅ Sent via M-Pesa";
      btn.disabled = true;
      btn.classList.add('bg-emerald-600', 'text-white');
      setTimeout(() => alert("Payout processed successfully (demo)"), 300);
    }

    // Initialize everything
    window.onload = function() {
      populateChallenges();
      populateAdmin();
      switchTab(0); // Start on landing
      
      // Update live price every 3 seconds
      setInterval(() => {
        if (!document.getElementById('tab-2').classList.contains('hidden')) {
          const change = (Math.random() * 0.8 - 0.4).toFixed(2);
          currentPrice = Math.max(140, currentPrice + parseFloat(change));
          document.getElementById('live-price').textContent = currentPrice.toFixed(2);
        }
      }, 3000);

      // Keyboard shortcut hint
      console.log('%cNovaProp Kenya Demo ready! Use tabs to navigate. Enjoy the presentation.', 'color: #3b82f6; font-size: 13px');
    };
  </script>
</body>
</html>
