import { useState, useEffect } from "react";

const COLORS = {
  yellow: "#F4A623", yellowLight: "#FFF3D6", yellowDark: "#E8960F",
  green: "#2E7D32", greenLight: "#E8F5E9",
  blue: "#2D7BE5", blueLight: "#E3EFFF",
  bg: "#FFFDF5", text: "#1A1A1A", sub: "#888"
};

const FRIENDS = [
  { name: "Priya", avatar: "👩", eaten: 44, streak: 8 },
  { name: "Meera", avatar: "👧", eaten: 31, streak: 5 },
  { name: "Rohit", avatar: "🧑", eaten: 19, streak: 3 },
  { name: "Ananya", avatar: "👱‍♀️", eaten: 12, streak: 1 },
];

const FACTS = [
  "India produces over 40% of the world's mangoes — about 20 million tonnes per year!",
  "There are over 1,000 varieties of mangoes grown worldwide.",
  "Mangoes are related to cashews and pistachios — all in the Anacardiaceae family!",
  "The Alphonso mango from Ratnagiri is known as the 'King of Mangoes.'",
  "A mango tree can live and bear fruit for over 300 years.",
  "Mangoes are rich in Vitamin C — one cup gives you 67% of your daily needs.",
  "Pakistan's Chaunsa mango is named after a town where Sher Shah Suri won a battle.",
];

const DAYS_IN_MONTH = 31;
const TODAY = 16;

function App() {
  const [tab, setTab] = useState("home");
  const [mangoData, setMangoData] = useState(() => {
    const d = {};
    [2,3,4,6,7,8,9,10,11,12,13,14,15].forEach(day => {
      d[day] = Math.floor(Math.random() * 4) + 1;
    });
    d[TODAY] = 4;
    return d;
  });
  const [basket, setBasket] = useState({ bought: 48, eaten: 30 });
  const [selectedDay, setSelectedDay] = useState(TODAY);
  const [lbFilter, setLbFilter] = useState("This Month");
  const [showReport, setShowReport] = useState(false);
  const [addAnim, setAddAnim] = useState(false);
  const [customQty, setCustomQty] = useState("");
  const [showCustom, setShowCustom] = useState(false);
  const [factIdx] = useState(Math.floor(Math.random() * FACTS.length));
  const [toast, setToast] = useState(null);

  const todayCount = mangoData[TODAY] || 0;
  const totalEaten = Object.values(mangoData).reduce((a,b)=>a+b,0);
  const streak = 12;
  const remaining = basket.bought - basket.eaten;

  const showToast = (msg) => {
    setToast(msg);
    setTimeout(() => setToast(null), 2000);
  };

  const addMango = () => {
    setMangoData(prev => ({ ...prev, [TODAY]: (prev[TODAY]||0) + 1 }));
    setBasket(prev => ({ ...prev, eaten: prev.eaten + 1 }));
    setAddAnim(true);
    setTimeout(() => setAddAnim(false), 400);
    showToast("🥭 Mango logged!");
  };

  const addPurchase = (qty) => {
    setBasket(prev => ({ ...prev, bought: prev.bought + qty }));
    showToast(`📦 ${qty} mangoes added to basket!`);
    setShowCustom(false);
    setCustomQty("");
  };

  const logDay = (day, delta) => {
    setMangoData(prev => {
      const cur = prev[day] || 0;
      const next = Math.max(0, cur + delta);
      return { ...prev, [day]: next };
    });
    if (delta > 0) setBasket(prev => ({ ...prev, eaten: prev.eaten + 1 }));
  };

  const me = { name: "Arjun", avatar: "👨", eaten: totalEaten, streak };
  const allPlayers = [me, ...FRIENDS].sort((a,b) => b.eaten - a.eaten);

  // ── SCREENS ──

  const HomeScreen = () => (
    <div style={{ padding: "16px 16px 0" }}>
      <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:14 }}>
        <div>
          <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.05rem" }}>Good Morning, Arjun 👋</div>
          <div style={{ fontSize:".72rem", color:COLORS.sub }}>Day 42 of Mango Season</div>
        </div>
        <div style={{ fontSize:"2rem", transition:"transform .2s", transform: addAnim?"scale(1.4)":"scale(1)" }}>🥭</div>
      </div>

      {/* Weather */}
      <div style={{ background:"linear-gradient(135deg,#2D7BE5,#5BA3F5)", borderRadius:18, padding:"14px 16px", marginBottom:12, color:"#fff", display:"flex", justifyContent:"space-between", alignItems:"center" }}>
        <div>
          <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.8rem" }}>38°C</div>
          <div style={{ fontFamily:"Poppins", fontWeight:600, fontSize:".78rem" }}>Hyderabad ☁️</div>
          <div style={{ fontSize:".7rem", opacity:.9, marginTop:2 }}>Perfect mango weather ☀️</div>
        </div>
        <div style={{ fontSize:"2.8rem" }}>☀️</div>
      </div>

      {/* Stats row */}
      <div style={{ display:"flex", gap:8, marginBottom:12 }}>
        {[
          { val: todayCount, label: "🥭 Today", color: COLORS.yellow },
          { val: remaining, label: "📦 In Basket", color: COLORS.green },
          { val: totalEaten, label: "📊 Season", color: COLORS.blue },
        ].map(s => (
          <div key={s.label} style={{ flex:1, background:"#fff", borderRadius:14, padding:"10px 8px", boxShadow:"0 4px 16px rgba(0,0,0,0.08)", textAlign:"center" }}>
            <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.3rem", color:s.color }}>{s.val}</div>
            <div style={{ fontSize:".6rem", color:COLORS.sub, marginTop:2 }}>{s.label}</div>
          </div>
        ))}
      </div>

      {/* Streak */}
      <div style={{ background:"linear-gradient(135deg,#F4A623,#FFB74D)", borderRadius:18, padding:"12px 16px", marginBottom:12, display:"flex", alignItems:"center", gap:12, color:"#fff" }}>
        <div style={{ fontSize:"2rem" }}>🔥</div>
        <div>
          <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.5rem" }}>{streak} Day Streak!</div>
          <div style={{ fontSize:".7rem", opacity:.9 }}>Keep eating mangoes every day!</div>
        </div>
      </div>

      {/* Buttons */}
      <div style={{ display:"flex", gap:10, marginBottom:12 }}>
        <button onClick={addMango} style={{ flex:1, background:COLORS.yellow, color:"#fff", border:"none", borderRadius:14, padding:"13px 8px", fontFamily:"Poppins", fontWeight:700, fontSize:".85rem", cursor:"pointer", transition:"transform .1s", transform: addAnim?"scale(.95)":"scale(1)" }}>
          🥭 +1 Mango
        </button>
        <button onClick={() => setTab("basket")} style={{ flex:1, background:COLORS.green, color:"#fff", border:"none", borderRadius:14, padding:"13px 8px", fontFamily:"Poppins", fontWeight:700, fontSize:".85rem", cursor:"pointer" }}>
          📦 Add Purchase
        </button>
      </div>

      {/* Fact */}
      <div style={{ background:"linear-gradient(135deg,#E8F5E9,#C8E6C9)", borderRadius:18, padding:"14px 16px", borderLeft:`4px solid ${COLORS.green}` }}>
        <div style={{ fontFamily:"Poppins", fontWeight:700, fontSize:".72rem", color:COLORS.green, marginBottom:4 }}>🌿 MANGO FACT OF THE DAY</div>
        <div style={{ fontSize:".72rem", color:"#333", lineHeight:1.55 }}>{FACTS[factIdx]}</div>
      </div>
    </div>
  );

  const CalendarScreen = () => {
    const dayNames = ["Su","Mo","Tu","We","Th","Fr","Sa"];
    const firstDay = 2; // July 2025 starts on Wednesday
    return (
      <div style={{ padding:"16px 16px 0" }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:14 }}>
          <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.05rem" }}>📅 July 2025</div>
        </div>

        {/* Day names */}
        <div style={{ display:"grid", gridTemplateColumns:"repeat(7,1fr)", gap:3, marginBottom:4 }}>
          {dayNames.map(d => <div key={d} style={{ textAlign:"center", fontSize:".58rem", color:COLORS.sub, fontFamily:"Poppins", fontWeight:700 }}>{d}</div>)}
        </div>

        {/* Days */}
        <div style={{ display:"grid", gridTemplateColumns:"repeat(7,1fr)", gap:3, marginBottom:14 }}>
          {Array.from({length: firstDay}).map((_,i) => <div key={`e${i}`}/>)}
          {Array.from({length: DAYS_IN_MONTH}).map((_,i) => {
            const day = i+1;
            const count = mangoData[day] || 0;
            const isToday = day === TODAY;
            const isSelected = day === selectedDay;
            const hasMango = count > 0;
            return (
              <div key={day} onClick={() => setSelectedDay(day)}
                style={{
                  aspectRatio:"1", display:"flex", flexDirection:"column", alignItems:"center", justifyContent:"center",
                  borderRadius:10, cursor:"pointer", transition:"all .15s",
                  background: isSelected ? COLORS.yellow : isToday ? COLORS.yellowLight : hasMango ? "#FFF8E1" : "#f5f5f5",
                  border: isSelected ? `2px solid ${COLORS.yellowDark}` : "2px solid transparent",
                  color: isSelected ? "#fff" : COLORS.text,
                }}>
                <div style={{ fontSize:".65rem", fontFamily:"Poppins", fontWeight:700 }}>{day}</div>
                {count > 0 && <div style={{ fontSize:".5rem" }}>{"🥭".repeat(Math.min(count,3))}{count>3?"…":""}</div>}
              </div>
            );
          })}
        </div>

        {/* Log panel */}
        <div style={{ background:COLORS.yellowLight, borderRadius:18, padding:"14px 16px" }}>
          <div style={{ fontFamily:"Poppins", fontWeight:700, fontSize:".85rem", marginBottom:12 }}>
            July {selectedDay} — {mangoData[selectedDay]||0} mangoes
          </div>
          <div style={{ display:"flex", alignItems:"center", justifyContent:"center", gap:20 }}>
            <button onClick={() => logDay(selectedDay,-1)} style={{ width:38, height:38, borderRadius:"50%", background:COLORS.yellow, color:"#fff", border:"none", fontSize:"1.4rem", fontWeight:700, cursor:"pointer", display:"flex", alignItems:"center", justifyContent:"center" }}>−</button>
            <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"2rem", color:COLORS.yellow }}>{mangoData[selectedDay]||0} 🥭</div>
            <button onClick={() => logDay(selectedDay,1)} style={{ width:38, height:38, borderRadius:"50%", background:COLORS.yellow, color:"#fff", border:"none", fontSize:"1.4rem", fontWeight:700, cursor:"pointer", display:"flex", alignItems:"center", justifyContent:"center" }}>+</button>
          </div>
        </div>
      </div>
    );
  };

  const BasketScreen = () => {
    const pct = Math.round((basket.eaten / basket.bought) * 100);
    return (
      <div style={{ padding:"16px 16px 0" }}>
        <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.05rem", marginBottom:14 }}>🧺 Mango Basket</div>

        {/* Hero */}
        <div style={{ background:"linear-gradient(135deg,#2E7D32,#43A047)", borderRadius:20, padding:"20px 16px", color:"#fff", textAlign:"center", marginBottom:14 }}>
          <div style={{ fontSize:"3rem", marginBottom:6 }}>🥭</div>
          <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"2.2rem" }}>{remaining}</div>
          <div style={{ fontSize:".72rem", opacity:.9 }}>remaining out of {basket.bought} bought</div>
        </div>

        {/* Progress */}
        <div style={{ display:"flex", justifyContent:"space-between", fontSize:".7rem", color:COLORS.sub, marginBottom:6 }}>
          <span>{basket.eaten} eaten</span><span>{remaining} left ({100-pct}%)</span>
        </div>
        <div style={{ background:"#eee", borderRadius:20, height:10, overflow:"hidden", marginBottom:16 }}>
          <div style={{ height:"100%", background:`linear-gradient(90deg,${COLORS.yellow},#FFB74D)`, borderRadius:20, width:`${pct}%`, transition:"width .5s" }}/>
        </div>

        {/* Presets */}
        <div style={{ fontFamily:"Poppins", fontWeight:700, fontSize:".85rem", marginBottom:10 }}>Add new purchase 📦</div>
        <div style={{ display:"grid", gridTemplateColumns:"repeat(2,1fr)", gap:8, marginBottom:10 }}>
          {[12,24,36].map(qty => (
            <button key={qty} onClick={() => addPurchase(qty)}
              style={{ background:COLORS.yellowLight, border:`2px solid ${COLORS.yellow}`, borderRadius:14, padding:"12px 8px", fontFamily:"Poppins", fontWeight:700, fontSize:".85rem", color:COLORS.yellow, cursor:"pointer" }}>
              🥭 {qty} mangoes
            </button>
          ))}
          <button onClick={() => setShowCustom(v=>!v)}
            style={{ background:COLORS.greenLight, border:`2px solid ${COLORS.green}`, borderRadius:14, padding:"12px 8px", fontFamily:"Poppins", fontWeight:700, fontSize:".85rem", color:COLORS.green, cursor:"pointer" }}>
            ✏️ Custom
          </button>
        </div>
        {showCustom && (
          <div style={{ display:"flex", gap:8, marginBottom:10 }}>
            <input type="number" value={customQty} onChange={e=>setCustomQty(e.target.value)} placeholder="How many?" min="1"
              style={{ flex:1, border:"2px solid #eee", borderRadius:12, padding:"10px 14px", fontFamily:"Inter", fontSize:".8rem", outline:"none" }}/>
            <button onClick={() => customQty > 0 && addPurchase(Number(customQty))}
              style={{ background:COLORS.yellow, color:"#fff", border:"none", borderRadius:12, padding:"10px 16px", fontFamily:"Poppins", fontWeight:700, fontSize:".8rem", cursor:"pointer" }}>
              Add
            </button>
          </div>
        )}

        {/* History */}
        <div style={{ background:COLORS.blueLight, borderRadius:16, padding:"12px 14px" }}>
          <div style={{ fontFamily:"Poppins", fontWeight:700, fontSize:".75rem", color:COLORS.blue, marginBottom:6 }}>📋 Purchase History</div>
          <div style={{ fontSize:".7rem", color:"#555", lineHeight:2 }}>
            Jul 10 — 24 mangoes<br/>
            Jul 3 — 24 mangoes<br/>
            Jun 28 — 12 mangoes (opening stock)
          </div>
        </div>
      </div>
    );
  };

  const LeaderboardScreen = () => {
    const filters = ["This Week","This Month","All Summer"];
    const sorted = [...allPlayers].sort((a,b)=>b.eaten-a.eaten);
    const top3 = sorted.slice(0,3);
    const rest = sorted.slice(3);
    const rankColors = [COLORS.yellow,"#9E9E9E","#8D6E63"];
    const podiumH = [70,50,36];

    return (
      <div style={{ padding:"16px 16px 0" }}>
        <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.05rem", marginBottom:12 }}>🏆 Leaderboard</div>

        {/* Filters */}
        <div style={{ display:"flex", gap:8, marginBottom:14, overflowX:"auto", paddingBottom:2 }}>
          {filters.map(f => (
            <button key={f} onClick={() => setLbFilter(f)}
              style={{ padding:"6px 14px", borderRadius:20, border:`2px solid ${lbFilter===f?COLORS.yellow:"#eee"}`, background:lbFilter===f?COLORS.yellow:"#fff", color:lbFilter===f?"#fff":COLORS.text, fontFamily:"Poppins", fontWeight:600, fontSize:".7rem", cursor:"pointer", whiteSpace:"nowrap" }}>
              {f}
            </button>
          ))}
        </div>

        {/* Podium */}
        <div style={{ background:`linear-gradient(135deg,${COLORS.yellowLight},#fff)`, borderRadius:20, padding:"16px 12px", marginBottom:12, display:"flex", justifyContent:"center", alignItems:"flex-end", gap:8 }}>
          {[top3[1],top3[0],top3[2]].map((p,i) => {
            const rank = i===1?1:i===0?2:3;
            const h = podiumH[rank-1];
            const color = rankColors[rank-1];
            return p ? (
              <div key={p.name} style={{ textAlign:"center" }}>
                <div style={{ fontSize:"1.6rem" }}>{p.avatar}</div>
                <div style={{ background:color, borderRadius:"10px 10px 0 0", height:h, width:64, display:"flex", flexDirection:"column", justifyContent:"center" }}>
                  <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:".65rem", color:"#fff" }}>{p.name}</div>
                  <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:".8rem", color:"#fff" }}>{p.eaten}🥭</div>
                </div>
                <div style={{ background:color, color:"#fff", fontSize:".6rem", fontFamily:"Poppins", fontWeight:700, padding:"2px 4px", borderRadius:"0 0 4px 4px" }}>
                  {rank===1?"👑 1st":rank===2?"2nd":"3rd"}
                </div>
              </div>
            ) : <div key={i} style={{width:64}}/>;
          })}
        </div>

        {/* Full list */}
        {sorted.map((p,i) => {
          const isMe = p.name === "Arjun";
          return (
            <div key={p.name} style={{
              display:"flex", alignItems:"center", gap:10, padding:"11px 12px",
              background: isMe ? COLORS.yellowLight : "#fff",
              borderRadius:16, boxShadow:"0 4px 16px rgba(0,0,0,0.07)", marginBottom:8,
              border: isMe ? `2px solid ${COLORS.yellow}` : "2px solid transparent"
            }}>
              <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:".95rem", width:24, textAlign:"center", color:rankColors[i]||COLORS.sub }}>{i+1}</div>
              <div style={{ fontSize:"1.3rem" }}>{p.avatar}</div>
              <div style={{ flex:1 }}>
                <div style={{ fontFamily:"Poppins", fontWeight:700, fontSize:".82rem" }}>{p.name}{isMe?" (You)":""}</div>
                <div style={{ fontSize:".62rem", color:COLORS.sub }}>🔥 {p.streak} day streak</div>
              </div>
              <div style={{ fontFamily:"Poppins", fontWeight:800, color:COLORS.yellow, fontSize:".9rem" }}>{p.eaten} 🥭</div>
            </div>
          );
        })}
      </div>
    );
  };

  const StatsScreen = () => {
    const weeklyData = [18,22,28,35,29,32];
    const maxW = Math.max(...weeklyData);
    const bestDay = Object.entries(mangoData).sort((a,b)=>b[1]-a[1])[0];

    return (
      <div style={{ padding:"16px 16px 0" }}>
        <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.05rem", marginBottom:14 }}>📊 My Mango Stats</div>

        {/* Grid */}
        <div style={{ display:"grid", gridTemplateColumns:"repeat(2,1fr)", gap:10, marginBottom:14 }}>
          {[
            { val: totalEaten, label:"Total Eaten", emoji:"🥭" },
            { val: basket.bought, label:"Total Bought", emoji:"📦" },
            { val: "87%", label:"Your Share", emoji:"🏠" },
            { val: `${streak}d`, label:"Best Streak", emoji:"🔥" },
          ].map(s => (
            <div key={s.label} style={{ background:"#fff", borderRadius:16, padding:"14px 12px", boxShadow:"0 4px 16px rgba(0,0,0,0.07)", textAlign:"center" }}>
              <div style={{ fontSize:"1.4rem", marginBottom:4 }}>{s.emoji}</div>
              <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.4rem", color:COLORS.yellow }}>{s.val}</div>
              <div style={{ fontSize:".62rem", color:COLORS.sub, marginTop:2 }}>{s.label}</div>
            </div>
          ))}
        </div>

        {/* Chart */}
        <div style={{ background:"#fff", borderRadius:18, padding:"16px 14px", boxShadow:"0 4px 16px rgba(0,0,0,0.07)", marginBottom:12 }}>
          <div style={{ fontFamily:"Poppins", fontWeight:700, fontSize:".85rem", marginBottom:14 }}>Weekly Intake 📈</div>
          <div style={{ display:"flex", alignItems:"flex-end", gap:6, height:90 }}>
            {weeklyData.map((v,i) => (
              <div key={i} style={{ flex:1, display:"flex", flexDirection:"column", alignItems:"center", gap:4 }}>
                <div style={{ fontFamily:"Poppins", fontSize:".55rem", color:COLORS.sub }}>{v}</div>
                <div style={{ width:"100%", background:`linear-gradient(180deg,${COLORS.yellow},#FFB74D)`, borderRadius:"6px 6px 0 0", height:`${(v/maxW)*70}px`, minHeight:8 }}/>
                <div style={{ fontSize:".55rem", color:COLORS.sub, fontFamily:"Poppins", fontWeight:600 }}>W{i+1}</div>
              </div>
            ))}
          </div>
        </div>

        {/* Best day */}
        <div style={{ background:`linear-gradient(135deg,${COLORS.yellowLight},#fff)`, borderRadius:16, padding:"12px 14px", borderLeft:`4px solid ${COLORS.yellow}`, marginBottom:14 }}>
          <div style={{ fontFamily:"Poppins", fontWeight:700, fontSize:".78rem", color:COLORS.yellow }}>🏆 Best Mango Day</div>
          <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1rem", marginTop:4 }}>July {bestDay[0]} — {bestDay[1]} Mangoes {"🥭".repeat(Math.min(bestDay[1],6))}</div>
        </div>

        <button onClick={() => setShowReport(true)}
          style={{ width:"100%", background:`linear-gradient(135deg,${COLORS.yellow},#FFB74D)`, color:"#fff", border:"none", borderRadius:16, padding:"14px", fontFamily:"Poppins", fontWeight:700, fontSize:".95rem", cursor:"pointer" }}>
          🌟 Generate Summer Report
        </button>
      </div>
    );
  };

  const SummerReport = () => (
    <div style={{ position:"fixed", inset:0, background:"rgba(0,0,0,0.6)", zIndex:100, display:"flex", alignItems:"center", justifyContent:"center", padding:20 }}
      onClick={() => setShowReport(false)}>
      <div onClick={e=>e.stopPropagation()}
        style={{ background:"linear-gradient(160deg,#F4A623,#FFB74D 40%,#2D7BE5)", borderRadius:28, padding:"32px 24px", maxWidth:320, width:"100%", color:"#fff", textAlign:"center" }}>
        <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.1rem", marginBottom:4 }}>🥭 Summer Mango Report</div>
        <div style={{ fontSize:".75rem", opacity:.85, marginBottom:24 }}>Season 2025 • Hyderabad</div>
        <div style={{ fontSize:"4rem", marginBottom:8 }}>🥭</div>
        <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.5rem", marginBottom:24 }}>Arjun's<br/>Mango Season</div>
        <div style={{ display:"grid", gridTemplateColumns:"repeat(2,1fr)", gap:10, marginBottom:20 }}>
          {[
            { val:totalEaten, label:"🥭 Eaten" },
            { val:basket.bought, label:"📦 Bought" },
            { val:Object.entries(mangoData).sort((a,b)=>b[1]-a[1])[0][1], label:"🏆 Best Day" },
            { val:`${streak}d`, label:"🔥 Streak" },
          ].map(s => (
            <div key={s.label} style={{ background:"rgba(255,255,255,.2)", borderRadius:14, padding:14, backdropFilter:"blur(10px)" }}>
              <div style={{ fontFamily:"Poppins", fontWeight:800, fontSize:"1.5rem" }}>{s.val}</div>
              <div style={{ fontSize:".65rem", opacity:.9, marginTop:2 }}>{s.label}</div>
            </div>
          ))}
        </div>
        <div style={{ fontSize:".75rem", opacity:.9, marginBottom:20, lineHeight:1.6 }}>
          "You ate more mangoes than 91% of your friends this summer! 🏆"
        </div>
        <button onClick={()=>showToast("📤 Sharing your Mango Report!")}
          style={{ background:"#fff", color:COLORS.yellow, border:"none", borderRadius:14, padding:"12px 28px", fontFamily:"Poppins", fontWeight:700, fontSize:".9rem", cursor:"pointer" }}>
          📤 Share My Report
        </button>
        <div style={{ marginTop:14, fontSize:".7rem", opacity:.7, cursor:"pointer" }} onClick={()=>setShowReport(false)}>Tap outside to close</div>
      </div>
    </div>
  );

  const tabs = [
    { id:"home", icon:"🏠", label:"Home" },
    { id:"calendar", icon:"📅", label:"Calendar" },
    { id:"basket", icon:"🧺", label:"Basket" },
    { id:"leaderboard", icon:"🏆", label:"Board" },
    { id:"stats", icon:"📊", label:"Stats" },
  ];

  return (
    <div style={{ display:"flex", justifyContent:"center", alignItems:"flex-start", minHeight:"100vh", background:"linear-gradient(135deg,#FFF3D6,#E3EFFF)", padding:"20px 0" }}>
      {/* Phone frame */}
      <div style={{ width:360, background:"#1A1A1A", borderRadius:44, overflow:"hidden", boxShadow:"0 30px 80px rgba(0,0,0,0.25)" }}>
        {/* Notch */}
        <div style={{ height:38, background:"#1A1A1A", display:"flex", justifyContent:"center", alignItems:"flex-start", paddingTop:4 }}>
          <div style={{ width:90, height:22, background:"#000", borderRadius:"0 0 16px 16px" }}/>
        </div>

        {/* Screen */}
        <div style={{ background:COLORS.bg, minHeight:600, maxHeight:600, overflowY:"auto", scrollbarWidth:"none", position:"relative" }}>
          <div style={{ paddingBottom:70 }}>
            {tab === "home" && <HomeScreen/>}
            {tab === "calendar" && <CalendarScreen/>}
            {tab === "basket" && <BasketScreen/>}
            {tab === "leaderboard" && <LeaderboardScreen/>}
            {tab === "stats" && <StatsScreen/>}
          </div>

          {/* Bottom nav */}
          <div style={{ position:"sticky", bottom:0, left:0, right:0, background:"#fff", borderTop:"1px solid #f0f0f0", display:"flex", padding:"8px 0 14px", boxShadow:"0 -4px 20px rgba(0,0,0,0.06)", zIndex:10 }}>
            {tabs.map(t => (
              <button key={t.id} onClick={() => setTab(t.id)}
                style={{ flex:1, display:"flex", flexDirection:"column", alignItems:"center", gap:2, background:"none", border:"none", cursor:"pointer", color: tab===t.id ? COLORS.yellow : "#bbb", fontFamily:"Poppins", fontWeight:600, fontSize:".58rem" }}>
                <div style={{ fontSize:"1.2rem" }}>{t.icon}</div>
                {t.label}
              </button>
            ))}
          </div>
        </div>

        {/* Bottom bar */}
        <div style={{ height:10, background:"#1A1A1A" }}/>
      </div>

      {/* Toast */}
      {toast && (
        <div style={{ position:"fixed", bottom:40, left:"50%", transform:"translateX(-50%)", background:"#1A1A1A", color:"#fff", padding:"10px 22px", borderRadius:20, fontFamily:"Poppins", fontWeight:600, fontSize:".85rem", zIndex:200, boxShadow:"0 8px 24px rgba(0,0,0,0.2)" }}>
          {toast}
        </div>
      )}

      {showReport && <SummerReport/>}
    </div>
  );
}

export default App;