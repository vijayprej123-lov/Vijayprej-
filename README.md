# Vijayprej-
Medicine will deliver in 15 mints
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mid Bag — 15-Min Medicine Delivery, Tirupati</title>
  <meta name="description" content="Mid Bag — 15-Min Medicine Delivery in Tirupati. Order via WhatsApp: 8790370632" />

  <!-- Basic styles (blue theme) -->
  <style>
    :root{
      --blue:#0b78ff;
      --dark:#083a66;
      --bg:#f5f8ff;
      --card:#ffffff;
      --muted:#666;
      --maxw:980px;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background:var(--bg);
      color:#111;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }
    .wrap{max-width:var(--maxw);margin:26px auto;padding:18px;}
    header{
      display:flex;gap:16px;align-items:center;padding:14px;border-radius:12px;background:linear-gradient(90deg,var(--blue),#0070e0);color:#fff;
      box-shadow:0 8px 24px rgba(11,120,255,0.18);
    }
    header img{height:60px;width:60px;border-radius:10px;background:#fff;padding:6px;object-fit:contain}
    header .brand{font-weight:800;font-size:20px;line-height:1}
    header .tag{font-weight:500;font-size:13px;opacity:.95}
    .grid{display:grid;grid-template-columns:1fr;gap:16px;margin-top:18px}
    @media(min-width:840px){.grid{grid-template-columns:1fr 380px}}
    .card{background:var(--card);padding:16px;border-radius:12px;box-shadow:0 6px 18px rgba(10,20,40,0.06)}
    h2{margin:0 0 8px 0;font-size:18px;color:var(--dark)}
    p{margin:0 0 12px 0;color:var(--muted)}
    .cta{display:flex;gap:10px;flex-wrap:wrap}
    .btn{
      display:inline-flex;align-items:center;gap:10px;padding:10px 14px;border-radius:10px;border:0;font-weight:700;cursor:pointer;
    }
    .btn-primary{background:var(--dark);color:#fff}
    .btn-ghost{background:transparent;border:2px solid var(--blue);color:var(--blue)}
    .small{font-size:13px;padding:8px 10px}
    .price-table{width:100%;border-collapse:collapse;margin-top:12px}
    .price-table td,.price-table th{padding:8px;border-bottom:1px solid #eee;font-size:14px}
    .form-row{display:flex;gap:8px;flex-direction:column;margin-bottom:8px}
    label{font-size:13px;color:#333;margin-bottom:6px}
    input[type=text], input[type=tel], textarea, select{
      padding:10px;border-radius:8px;border:1px solid #e6eefc;background:#fbfeff;font-size:14px;width:100%;
    }
    textarea{min-height:80px;resize:vertical}
    .muted{font-size:13px;color:#666}
    .map-frame{width:100%;height:220px;border-radius:10px;border:0}
    footer{text-align:center;padding:20px;color:#666;font-size:13px}
    .logo-small{height:32px}
    .center{display:flex;align-items:center;justify-content:center}
    .note{background:#fff8e6;padding:10px;border-radius:8px;border:1px solid #fff0c4;color:#8a5a00;font-size:13px}
  </style>
</head>
<body>
  <div class="wrap">

    <!-- HEADER -->
    <header>
      <img src="logo.png" alt="Mid Bag logo" onerror="this.style.display='none'">
      <div>
        <div class="brand">MID BAG</div>
        <div class="tag">15-Min Medicine Delivery — Tirupati</div>
      </div>
      <div style="margin-left:auto;text-align:right">
        <div style="font-weight:700">Order on WhatsApp</div>
        <a id="whatsAppLink" href="#" class="btn btn-primary small" target="_blank" rel="noopener">
          📲 WhatsApp — 8790370632
        </a>
      </div>
    </header>

    <!-- MAIN GRID -->
    <div class="grid">

      <!-- LEFT: Info + Order form -->
      <div>
        <div class="card">
          <h2>How it works</h2>
          <p class="muted">
            Send prescription or medicine name on WhatsApp. We pick from partner pharmacy & deliver fast within 4 km of Tirupati Bus Stop. Emergency delivery within 15 minutes when available.
          </p>

          <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px">
            <button class="btn btn-primary" onclick="openWhatsAppQuick()">Order Now — WA</button>
            <button class="btn btn-ghost" onclick="showOrderForm()">Order by Form</button>
          </div>
        </div>

        <div id="orderFormCard" class="card" style="margin-top:12px;display:none">
          <h2>Place an order (we'll open WhatsApp)</h2>
          <p class="muted">Fill details & we'll create a message. Ask customers to attach prescriptions on WhatsApp after opening chat.</p>

          <div style="margin-top:6px">
            <div class="form-row">
              <label for="custName">Name</label>
              <input id="custName" type="text" placeholder="Your name">
            </div>

            <div class="form-row" style="flex-direction:row;gap:8px">
              <div style="flex:1">
                <label for="custPhone">Phone</label>
                <input id="custPhone" type="tel" placeholder="Mobile number (with country code optional)">
              </div>
              <div style="width:160px">
                <label for="expectedTime">Delivery time</label>
                <select id="expectedTime">
                  <option>ASAP (15 min when available)</option>
                  <option>Within 30 minutes</option>
                  <option>Later today</option>
                </select>
              </div>
            </div>

            <div class="form-row">
              <label for="custAddr">Delivery Address</label>
              <input id="custAddr" type="text" placeholder="House, street, landmark">
            </div>

            <div class="form-row">
              <label for="items">Medicines / Notes</label>
              <textarea id="items" placeholder="Write medicine names, strength, qty, e.g. Paracetamol 500mg - 10 tablets"></textarea>
            </div>

            <div style="display:flex;gap:8px">
              <button class="btn btn-primary" onclick="submitOrder()">Open WhatsApp & Send</button>
              <button class="btn small" onclick="hideOrderForm()">Cancel</button>
            </div>

            <div style="margin-top:10px" class="muted">
              <strong>Note:</strong> After WhatsApp opens, <em>attach prescription photo</em> (if any) and send. This avoids server-side uploads and keeps things fast.
            </div>
          </div>
        </div>

        <!-- Pricing -->
        <div class="card" style="margin-top:12px">
          <h2>Delivery Charges</h2>
          <table class="price-table">
            <tr><th>Distance</th><th>Delivery Fee</th></tr>
            <tr><td>0–2 km</td><td>₹20</td></tr>
            <tr><td>2–4 km</td><td>₹30–₹40</td></tr>
            <tr><td>Urgent (ASAP)</td><td>+₹10</td></tr>
            <tr><td>Monthly pass</td><td>₹99 (unlimited)</td></tr>
          </table>

          <div style="margin-top:10px" class="note">
            Free delivery for senior citizens & emergency cases (decided case-by-case).
          </div>
        </div>

        <!-- Emergency section -->
        <div class="card" style="margin-top:12px">
          <h2>Emergency Medicine</h2>
          <p class="muted">If it's urgent, call or WhatsApp immediately. If our rider is available, we will attempt 15-minute delivery within the area.</p>
          <div style="display:flex;gap:8px;margin-top:8px">
            <a class="btn btn-primary" target="_blank" id="emergencyLink">📞 Call Now</a>
            <a class="btn btn-ghost" target="_blank" id="emergencyWA">📲 WhatsApp (Emergency)</a>
          </div>
        </div>

      </div>

      <!-- RIGHT: Contact, map, partners -->
      <div>
        <div class="card">
          <h2>Contact & Hours</h2>
          <p class="muted">WhatsApp orders: <strong>8790370632</strong></p>
          <p class="muted">Working Hours: 7:00 AM – 10:30 PM (Every day)</p>

          <div style="margin-top:10px">
            <h3 style="font-size:15px;margin-bottom:6px">Service Area</h3>
            <p class="muted">4 km radius from Tirupati Bus Stop. We prioritize nearby requests and emergencies.</p>
            <!-- MAP: Replace 'YOUR_GOOGLE_MAPS_EMBED_URL' with the embed URL from Google Maps -->
            <iframe id="mapFrame" class="map-frame" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3768.846075343333!2d79.0737949150326!3d13.62876119070811!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3a53657a7f6b7a4f%3A0x48a5b8c1f4a5a8c8!2sTirupati%20Bus%20Station!5e0!3m2!1sen!2sin!4v1698740000000!5m2!1sen!2sin" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
          </div>
        </div>

        <div class="card" style="margin-top:12px">
          <h2>Partner Pharmacies</h2>
          <p class="muted">We partner with local pharmacies to ensure fast pickup. If you own a pharmacy and want to partner, WhatsApp us.</p>
          <div style="display:flex;gap:8px;margin-top:8px;flex-wrap:wrap">
            <div style="padding:8px;border-radius:8px;background:#f2fbff;border:1px solid #e6f5ff">SVIMS (partner)</div>
            <div style="padding:8px;border-radius:8px;background:#f2fbff;border:1px solid #e6f5ff">Sai Clinical Diagnostics</div>
            <div style="padding:8px;border-radius:8px;background:#f2fbff;border:1px solid #e6f5ff">Crystal Diagnostic</div>
          </div>
        </div>

        <div class="card" style="margin-top:12px;text-align:center">
          <h2>Keep it local</h2>
          <p class="muted">Support local businesses — order from Mid Bag for fast home medicine delivery.</p>
          <img src="logo.png" alt="logo" class="logo-small" style="opacity:.95" onerror="this.style.display='none'">
        </div>
      </div>
    </div>

    <footer>
      © <span id="year"></span> Mid Bag — 15-Min Medicine Delivery — Tirupati
    </footer>
  </div>

  <!-- JS: handle WhatsApp pre-fill & form -->
  <script>
    // Replace this with your public phone number (international format works best, without +)
    const PHONE = "8790370632"; // replace if needed
    const PHONE_CALL = "8790370632"; // call link (tel:)

    document.getElementById('year').textContent = new Date().getFullYear();
    const waBase = "https://wa.me/" + PHONE;

    // Set contact links
    document.getElementById('whatsAppLink').href = waBase + "?text=" + encodeURIComponent("Hi Mid Bag, I want to order medicines. ");
    document.getElementById('emergencyLink').href = "tel:" + PHONE_CALL;
    document.getElementById('emergencyWA').href = waBase + "?text=" + encodeURIComponent("Emergency: Please help — I need urgent medicine delivery.");

    function openWhatsAppQuick(){
      // Quick open - user will attach prescription manually
      window.open(waBase + "?text=" + encodeURIComponent("Hi Mid Bag, I need medicine. Please help. My area: near Tirupati Bus Stop."), "_blank");
    }

    function showOrderForm(){
      document.getElementById('orderFormCard').style.display = 'block';
      window.scrollTo({top: document.getElementById('orderFormCard').offsetTop - 20, behavior:'smooth'});
    }
    function hideOrderForm(){
      document.getElementById('orderFormCard').style.display = 'none';
    }

    function submitOrder(){
      const name = document.getElementById('custName').value.trim() || "Customer";
      const phone = document.getElementById('custPhone').value.trim() || "";
      const addr = document.getElementById('custAddr').value.trim() || "";
      const items = document.getElementById('items').value.trim() || "(not specified)";
      const time = document.getElementById('expectedTime').value;

      // Create a clear message
      let msg = `*MID BAG Order*%0AName: ${encodeURIComponent(name)}%0APhone: ${encodeURIComponent(phone)}%0AAddress: ${encodeURIComponent(addr)}%0ATime: ${encodeURIComponent(time)}%0AItems: ${encodeURIComponent(items)}%0A%0APlease confirm total & ETA. I will attach prescription (if any) in the chat.`;

      // WhatsApp link
      const waLink = waBase + "?text=" + msg;
      window.open(waLink, "_blank");
    }

    // If you want analytics or capture form submissions, add code here.
  </script>
</body>
</html>
