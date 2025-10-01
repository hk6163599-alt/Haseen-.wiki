Welcome to the Haseen- wiki!
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Mini PhonePe (Demo)</title>
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <style>
    body { font-family: system-ui, sans-serif; background:#f2f2f2; margin:0; }
    .app { max-width:400px; margin:auto; padding:20px; }
    h2 { text-align:center; color:#4b0082; }
    .card { background:#fff; padding:16px; border-radius:12px; margin:12px 0; box-shadow:0 3px 8px rgba(0,0,0,0.1);}
    input, button { width:100%; padding:12px; margin-top:8px; border-radius:8px; border:1px solid #ccc; font-size:16px; }
    button { background:#4b0082; color:#fff; border:none; font-weight:600; }
    .txn { background:#fff; padding:10px; border-radius:8px; margin:8px 0; }
  </style>
</head>
<body>
  <div class="app">
    <h2>Mini PhonePe</h2>
    <div class="card">
      <label>Mobile No. (Pay To):</label>
      <input type="text" id="mobile" placeholder="e.g. 9876543210">
      <label>Amount (₹):</label>
      <input type="number" id="amount" placeholder="e.g. 100">
      <button onclick="sendMoney()">Send Money</button>
    </div>

    <div class="card">
      <h3>Transactions</h3>
      <div id="txns"></div>
    </div>
  </div>

  <script>
    const key="demo_txns";
    function loadTxns(){
      const list=JSON.parse(localStorage.getItem(key)||"[]");
      const box=document.getElementById("txns");
      box.innerHTML="";
      list.forEach(t=>{
        const div=document.createElement("div");
        div.className="txn";
        div.textContent=`${t.date} → Sent ₹${t.amount} to ${t.mobile}`;
        box.appendChild(div);
      });
    }

    function sendMoney(){
      const m=document.getElementById("mobile").value;
      const a=document.getElementById("amount").value;
      if(!m || !a){ alert("Please enter mobile & amount"); return; }
      const txns=JSON.parse(localStorage.getItem(key)||"[]");
      const entry={mobile:m, amount:a, date:new Date().toLocaleString()};
      txns.unshift(entry);
      localStorage.setItem(key,JSON.stringify(txns));
      alert("₹"+a+" sent to "+m+" (Demo Only)");
      loadTxns();
    }
    loadTxns();
  </script>
</body>
</html>