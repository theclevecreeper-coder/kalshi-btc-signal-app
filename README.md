
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101827">
<title>BTC 15-Minute Signal Dashboard</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1220;color:#e8eef8;font-family:Arial,sans-serif;padding:20px}
main{max-width:950px;margin:auto}
h1{font-size:25px;margin-bottom:5px}
.sub{color:#9aa9bf;margin-bottom:22px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}
.card{background:#151f30;border:1px solid #29364b;border-radius:14px;padding:17px}
.wide{grid-column:1/-1}
.label{font-size:12px;color:#9aa9bf;text-transform:uppercase;letter-spacing:1px}
.value{font-size:27px;font-weight:bold;margin-top:9px}
.small{font-size:13px;color:#aab8ca;margin-top:8px}
.signal{text-align:center;padding:25px}
.signal .value{font-size:32px}
.green{color:#43d69b}.red{color:#ff7777}.yellow{color:#ffd166}
button{background:#2c78e8;color:white;border:0;padding:12px 16px;border-radius:9px;font-weight:bold;cursor:pointer}
button:disabled{opacity:.5}
input{background:#0b1220;color:white;border:1px solid #39465a;padding:10px;border-radius:8px;width:100%;margin:8px 0}
table{width:100%;border-collapse:collapse;margin-top:12px}
td,th{text-align:left;padding:9px;border-bottom:1px solid #29364b;font-size:13px}
.status{font-size:12px;color:#aab8ca;margin-top:12px}
@media(max-width:600px){body{padding:12px}.grid{grid-template-columns:1fr}.wide{grid-column:auto}.value{font-size:24px}}
</style>
</head>
<body>
<main>
<h1>₿ BTC 15-Minute Signal</h1>
<div class="sub">Kalshi market monitor · Paper trading only</div>

<div class="grid">
 <section class="card">
  <div class="label">Bitcoin spot price · Coinbase</div>
  <div class="value" id="btc">Loading...</div>
  <div class="small" id="change">Waiting for price data</div>
 </section>
 <section class="card">
  <div class="label">Kalshi market</div>
  <div class="value" id="market" style="font-size:17px">Searching...</div>
  <div class="small" id="ticker">Looking for an open BTC 15-minute market</div>
 </section>
 <section class="card">
  <div class="label">YES bid</div>
  <div class="value" id="yes">--</div>
  <div class="small">Best available YES bid</div>
 </section>
 <section class="card">
  <div class="label">NO bid</div>
  <div class="value" id="no">--</div>
  <div class="small">Best available NO bid</div>
 </section>
 <section class="card wide signal">
  <div class="label">Current signal · Experimental</div>
  <div class="value yellow" id="signal">WAITING FOR DATA</div>
  <div class="small" id="reason">Collecting price and market information.</div>
  <div class="small" id="confidence"></div>
 </section>
 <section class="card">
  <div class="label">Paper balance</div>
  <div class="value" id="balance">$50.00</div>
  <div class="small">Starting balance: $50 · No real orders</div>
 </section>
 <section class="card">
  <div class="label">Market countdown</div>
  <div class="value" id="countdown">--</div>
  <div class="small">Based on market close time when available</div>
 </section>
 <section class="card wide">
  <div class="label">Paper trade journal</div>
  <p class="small">Record a hypothetical trade. This does not place an order or automatically settle a position.</p>
  <label class="small">Amount in dollars</label>
  <input id="amount" type="number" min="1" max="50" value="5">
  <div style="display:flex;gap:10px;flex-wrap:wrap">
   <button onclick="paperTrade('YES')">Record YES</button>
   <button onclick="paperTrade('NO')">Record NO</button>
   <button onclick="refreshAll()" style="background:#42516a">Refresh data</button>
  </div>
  <div id="journal"></div>
 </section>
</div>
<div class="status" id="status">Starting dashboard...</div>
<div class="status">Data can be delayed or unavailable. Coinbase spot is not necessarily Kalshi's official settlement index. Signals are uncalibrated and are not financial advice.</div>
</main>
<script>
const $=id=>document.getElementById(id);
let btcHistory=[],marketData=null,closeAt=null;
let balance=50,journal=[];
const money=n=>Number.isFinite(n)?n.toLocaleString("en-US",{style:"currency",currency:"USD"}):"--";
const cents=n=>Number.isFinite(n)?(n*100).toFixed(0)+"¢":"--";

async function getJSON(url){
 const r=await fetch(url,{cache:"no-store"});
 if(!r.ok)throw Error("HTTP "+r.status);
 return r.json();
}

async function loadBTC(){
 const d=await getJSON("https://api.exchange.coinbase.com/products/BTC-USD/ticker");
 const price=Number(d.price);
 if(!price)throw Error("Invalid Coinbase price");
 btcHistory.push({price,time:Date.now()});
 btcHistory=btcHistory.filter(x=>Date.now()-x.time<20*60*1000).slice(-80);
 $("btc").textContent=money(price);
 if(btcHistory.length>1){
  const old=btcHistory[0].price;
  const pct=(price-old)/old*100;
  $("change").textContent=(pct>=0?"+":"")+pct.toFixed(3)+"% since this session began";
  $("change").className="small "+(pct>=0?"green":"red");
 }
 return price;
}

async function loadMarket(){
 const data=await getJSON("https://api.elections.kalshi.com/trade-api/v2/markets?series_ticker=KXBTC15M&status=open&limit=50");
 const markets=data.markets||[];
 if(!markets.length)throw Error("No open KXBTC15M markets returned");
 const now=Date.now();
 const valid=markets.filter(m=>m.close_time&&Date.parse(m.close_time)>now);
 const m=(valid.length?valid:markets).sort((a,b)=>Date.parse(a.close_time||"2999")-Date.parse(b.close_time||"2999"))[0];
 marketData=m;
 closeAt=m.close_time?Date.parse(m.close_time):null;
 $("market").textContent=m.title||m.subtitle||"BTC 15-minute market";
 $("ticker").textContent=m.ticker||"";
 let y=Number(m.yes_bid_dollars);
 let n=Number(m.no_bid_dollars);
 if(!Number.isFinite(y)||y<=0||!Number.isFinite(n)||n<=0){
  const ob=await getJSON("https://api.elections.kalshi.com/trade-api/v2/markets/"+encodeURIComponent(m.ticker)+"/orderbook");
  const book=ob.orderbook||{};
  const yes=book.yes||[],no=book.no||[];
  if(yes.length)y=Number(yes[0][0])/100;
  if(no.length)n=Number(no[0][0])/100;
 }
 $("yes").textContent=cents(y);
 $("no").textContent=cents(n);
 return {yes:y,no:n};
}

function updateSignal(price,quotes){
 if(!marketData||btcHistory.length<3){
  $("signal").textContent="WAIT";
  $("reason").textContent="Waiting for more price observations.";
  return;
 }
 const first=btcHistory[0].price,last=btcHistory[btcHistory.length-1].price;
 const move=(last-first)/first*100;
 const yes=quotes.yes,no=quotes.no;
 let label="NO TRADE",reason="No clear directional signal.";
 let cls="yellow",conf="";
 if(move>0.035&&yes>0&&yes<0.75){
  label="POSSIBLE YES";
  reason="BTC has risen during this session. Confirm market rules and price before considering a paper trade.";
  cls="green";conf="Experimental upward momentum: "+move.toFixed(3)+"%";
 }else if(move< -0.035&&no>0&&no<0.75){
  label="POSSIBLE NO";
  reason="BTC has fallen during this session. Confirm market rules and price before considering a paper trade.";
  cls="red";conf="Experimental downward momentum: "+move.toFixed(3)+"%";
 }
 $("signal").textContent=label;
 $("signal").className="value "+cls;
 $("reason").textContent=reason;
 $("confidence").textContent=conf;
}

async function refreshAll(){
 $("status").textContent="Refreshing live data...";
 try{
  const price=await loadBTC();
  const quotes=await loadMarket();
  updateSignal(price,quotes);
  $("status").textContent="Last updated: "+new Date().toLocaleTimeString()+" · Refreshes about every 15 seconds.";
 }catch(e){
  $("status").textContent="Data unavailable: "+e.message+". Try Refresh data. Your browser may block the data connection.";
  $("signal").textContent="DATA UNAVAILABLE";
  $("signal").className="value yellow";
  $("reason").textContent="No signal generated without reliable live data.";
 }
}

function paperTrade(side){
 const amount=Number($("amount").value);
 if(!Number.isFinite(amount)||amount<=0||amount>balance){
  alert("Enter an amount greater than $0 and no more than your paper balance.");
  return;
 }
 balance-=amount;
 journal.unshift({side,amount,time:new Date().toLocaleString(),ticker:marketData?.ticker||"No market"});
 $("balance").textContent=money(balance);
 renderJournal();
}
function renderJournal(){
 $("journal").innerHTML="<table><thead><tr><th>Side</th><th>Amount</th><th>Time</th></tr></thead><tbody>"+
 journal.map(t=>"<tr><td>"+t.side+"</td><td>"+money(t.amount)+"</td><td>"+t.time+"</td></tr>").join("")+
 "</tbody></table>";
}
function updateCountdown(){
 if(!closeAt){$("countdown").textContent="--";return}
 const s=Math.max(0,Math.floor((closeAt-Date.now())/1000));
 $("countdown").textContent=Math.floor(s/60)+":"+String(s%60).padStart(2,"0");
}
$("balance").textContent=money(balance);
refreshAll();
setInterval(refreshAll,15000);
setInterval(updateCountdown,1000);
</script>
</body>
</html>
