<!DOCTYPE html>
<html lang="gu">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Zonmex Supari</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Gujarati:wght@400;600;700&family=Poppins:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#4a0a1c;--card:#6e1f35;--gold:#e8d08a;--ink:#2b0511;--text:#f6ead0;--input:#3d0716}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:'Noto Sans Gujarati','Poppins',sans-serif;line-height:1.5}
header{position:sticky;top:0;z-index:5;background:var(--bg);border-bottom:1px solid var(--gold);display:flex;justify-content:space-between;align-items:center;padding:14px 20px}
.logo{font-family:'Poppins',sans-serif;font-weight:700;color:var(--gold);font-size:18px}
#badge{background:var(--gold);color:var(--ink);border:0;border-radius:20px;padding:8px 14px;font-weight:700;font-family:inherit;cursor:pointer}
main{max-width:900px;margin:0 auto;padding:0 20px 40px}
.hero{display:flex;gap:20px;align-items:center;flex-wrap:wrap;padding:32px 0}
.hero div.t{flex:1 1 280px}
h1{font-family:'Poppins','Noto Sans Gujarati',sans-serif;color:var(--gold);margin:0 0 10px;font-size:32px;line-height:1.2}
h2{color:var(--gold);font-size:22px;margin:36px 0 14px}
.btn{display:inline-block;background:var(--gold);color:var(--ink);border:0;border-radius:30px;padding:14px 26px;font-weight:700;font-family:inherit;font-size:16px;cursor:pointer;text-decoration:none}
.btn:disabled{opacity:.6}
.pic{flex:0 0 220px;height:220px;border:2px solid var(--gold);border-radius:24px;background:radial-gradient(circle,#7a2640,#4a0a1c);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;color:var(--gold);font-size:14px}
.pic b{font-family:'Poppins',sans-serif;font-size:22px}
.pic .emoji{font-size:64px}
.why{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.box{background:var(--card);border:1px solid var(--gold);border-radius:16px;padding:14px 16px}
.box b{color:var(--gold)}
.box p{margin:4px 0 0;font-size:14px}
.items{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.item{background:var(--card);border:1px solid var(--gold);border-radius:16px;padding:14px 16px}
.item .top{display:flex;justify-content:space-between;align-items:flex-start}
.item .name{font-family:'Poppins',sans-serif;font-weight:700;font-size:17px}
.item small{opacity:.85}
.price{font-family:'Poppins',sans-serif;font-weight:700;font-size:22px;color:var(--gold)}
.qty{display:flex;align-items:center;gap:14px;margin-top:12px}
.qty button{width:40px;height:40px;border-radius:50%;border:2px solid var(--gold);background:transparent;color:var(--gold);font-size:22px;line-height:1;cursor:pointer}
.qty button:active{background:var(--gold);color:var(--ink)}
.qty span{min-width:20px;text-align:center;font-weight:700;font-size:18px}
form{background:var(--card);border:1px solid var(--gold);border-radius:20px;padding:18px}
#summary{font-size:15px;margin-bottom:6px}
#total{font-size:26px;font-weight:700;color:var(--gold);font-family:'Poppins',sans-serif;margin:10px 0 14px}
label{display:block;font-size:14px;margin:12px 0 5px}
input,textarea{width:100%;background:var(--input);color:var(--text);border:1px solid var(--gold);border-radius:12px;padding:13px 14px;font:inherit;font-size:16px}
input.err,textarea.err{border-color:#ff8a80;box-shadow:0 0 0 2px #ff8a8055}
#msg{margin:12px 0 0;font-size:14px;min-height:20px}
#msg.bad{color:#ffb4ab}
.note{font-size:13px;opacity:.9;margin-top:12px}
footer{border-top:1px solid #7a2640;text-align:center;padding:28px 20px;font-size:14px}
footer b{color:var(--gold)}
@media(max-width:520px){.item .price{font-size:19px}.pic{flex-basis:100%}}
</style>
</head>
<body>
<header>
  <div class="logo">Zonmex</div>
  <button id="badge" type="button" aria-label="Cart">🛒 <span id="bc">0</span> • ₹<span id="bt">0</span></button>
</header>

<main>
  <section class="hero">
    <div class="t">
      <h1>સ્વાદનો રાજા<br>Zonmex Supari</h1>
      <p>ખાસ કટાઈ, અસલ સ્વાદ, દરેક બાઈટમાં શાન. દાહોદ, ગુજરાતથી સીધી તમારા ઘર સુધી.</p>
      <a class="btn" href="#order">હમણાં ઓર્ડર કરો</a>
    </div>
    <div class="pic"><b>ZONMEX</b><span class="emoji">🌰</span>PREMIUM SUPARI<br>દાહોદ, ગુજરાત</div>
  </section>

  <h2>શા માટે Zonmex?</h2>
  <section class="why">
    <div class="box"><b>✂️ ખાસ કટાઈ</b><p>એકસરખી, પાતળી કટાઈ – દરેક દાણો સરખો અને મજેદાર.</p></div>
    <div class="box"><b>🌿 અસલ સ્વાદ</b><p>પસંદગીની સુપારી, શુદ્ધ અને તાજી – સ્વાદમાં કોઈ સમાધાન નહીં.</p></div>
    <div class="box"><b>🚚 ઘર સુધી ડિલિવરી</b><p>દાહોદથી સીધી તમારા ઘરે – ઓર્ડર કરો અને નિરાંત રાખો.</p></div>
  </section>

  <h2>અમારી સુપારી</h2>
  <section class="items" id="items"></section>

  <h2 id="order">ઓર્ડર આપો</h2>
  <form id="f" novalidate>
    <div id="summary"></div>
    <div id="total">કુલ: ₹0</div>

    <label for="name">તમારું નામ *</label>
    <input id="name" name="name" autocomplete="name">
    <label for="phone">મોબાઇલ નંબર *</label>
    <input id="phone" name="phone" type="tel" inputmode="tel" autocomplete="tel">
    <label for="addr">સરનામું *</label>
    <textarea id="addr" name="address" rows="3" autocomplete="street-address"></textarea>
    <label for="note">નોંધ (વૈકલ્પિક)</label>
    <input id="note" name="note">

    <p id="msg" role="alert"></p>
    <button class="btn" id="send" type="submit" style="width:100%;margin-top:8px">ઓર્ડર મોકલો</button>
    <p class="note">ઓર્ડર WhatsApp પર ખુલશે – ત્યાં "Send" દબાવો. ઓર્ડર મળ્યા પછી અમે તમને ફોન કરીને ડિલિવરી અને ચુકવણીની પુષ્ટિ કરીશું.</p>
  </form>
</main>

<footer>
  <b>Zonmex Premium Supari</b><br>દાહોદ, ગુજરાત<br><br>© 2026 Zonmex. સર્વ હક્ક સ્વાધીન.
</footer>

<script>
// ====== અહીં બદલો: તમારો WhatsApp નંબર (દેશ કોડ સાથે, + વગર) ======
const SELLER_WHATSAPP = "919099320486";
// ===================================================================

const PRODUCTS = [
  {id:"100", label:"100 ગ્રામ", price:80},
  {id:"250", label:"250 ગ્રામ", price:160},
  {id:"500", label:"500 ગ્રામ", price:320},
  {id:"1000", label:"1 કિલો", price:640}
];
const qty = {};
PRODUCTS.forEach(p => qty[p.id] = 0);

const $ = id => document.getElementById(id);
const itemsEl = $("items");

PRODUCTS.forEach(p => {
  const d = document.createElement("div");
  d.className = "item";
  d.innerHTML = `
    <div class="top"><div><div class="name">Zonmex Supari</div><small>${p.label}</small></div>
    <div class="price">₹${p.price}</div></div>
    <div class="qty">
      <button type="button" data-id="${p.id}" data-d="-1" aria-label="ઓછું">−</button>
      <span id="q${p.id}">0</span>
      <button type="button" data-id="${p.id}" data-d="1" aria-label="વધારે">+</button>
    </div>`;
  itemsEl.appendChild(d);
});

itemsEl.addEventListener("click", e => {
  const b = e.target.closest("button[data-id]");
  if (!b) return;
  const id = b.dataset.id;
  qty[id] = Math.max(0, qty[id] + Number(b.dataset.d));
  render();
});

function lines(){
  return PRODUCTS.filter(p => qty[p.id] > 0)
    .map(p => ({text:`Zonmex Supari ${p.label} × ${qty[p.id]} = ₹${p.price*qty[p.id]}`}));
}
function totals(){
  let c = 0, t = 0;
  PRODUCTS.forEach(p => { c += qty[p.id]; t += qty[p.id]*p.price; });
  return {c, t};
}
function render(){
  PRODUCTS.forEach(p => $("q"+p.id).textContent = qty[p.id]);
  const {c, t} = totals();
  $("bc").textContent = c;
  $("bt").textContent = t;
  $("total").textContent = "કુલ: ₹" + t;
  const l = lines();
  $("summary").innerHTML = l.length ? l.map(x => x.text).join("<br>") : "હજી કંઈ પસંદ કર્યું નથી. ઉપરથી + દબાવો.";
}
$("badge").addEventListener("click", () => $("order").scrollIntoView({behavior:"smooth"}));

function setMsg(t, bad){ const m = $("msg"); m.textContent = t; m.className = bad ? "bad" : ""; }

$("f").addEventListener("submit", e => {
  e.preventDefault();
  ["name","phone","addr"].forEach(id => $(id).classList.remove("err"));
  const {c, t} = totals();
  if (!c) { setMsg("કૃપા કરીને ઓછામાં ઓછી એક સુપારી પસંદ કરો.", true); return; }
  const name = $("name").value.trim(), phone = $("phone").value.trim(), addr = $("addr").value.trim();
  let bad = false;
  if (!name) { $("name").classList.add("err"); bad = true; }
  if (phone.replace(/\D/g,"").length < 10) { $("phone").classList.add("err"); bad = true; }
  if (!addr) { $("addr").classList.add("err"); bad = true; }
  if (bad) { setMsg("કૃપા કરીને નામ, સાચો મોબાઇલ નંબર અને સરનામું ભરો.", true); return; }

  const note = $("note").value.trim();
  const text = [
    "નવો ઓર્ડર – Zonmex Supari",
    "",
    ...lines().map(x => x.text),
    "",
    "કુલ: ₹" + t,
    "",
    "નામ: " + name,
    "મોબાઇલ: " + phone,
    "સરનામું: " + addr,
    note ? "નોંધ: " + note : ""
  ].filter((x,i,a) => !(x === "" && a[i-1] === "")).join("\n");

  const url = "https://wa.me/" + SELLER_WHATSAPP + "?text=" + encodeURIComponent(text);
  setMsg("WhatsApp ખુલી રહ્યું છે… ત્યાં Send દબાવો.", false);
  window.location.href = url;
});

render();
</script>
</body>
</html>
