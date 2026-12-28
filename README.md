<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mini AI Assistant</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #0f172a;
      color: #f1f5f9;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 16px;
    }
    .app {
      width: 100%;
      max-width: 440px;
      height: 600px;
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 16px;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.45);
    }
    .header {
      padding: 14px 18px;
      background: #0f172a;
      border-bottom: 1px solid #334155;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .header h1 { font-size: 1rem; font-weight: 600; }
    .header span { font-size: 0.75rem; color: #22c55e; }
    .clear-btn {
      background: transparent;
      border: 1px solid #475569;
      color: #cbd5e1;
      padding: 4px 10px;
      border-radius: 8px;
      font-size: 0.75rem;
      cursor: pointer;
    }
    .clear-btn:hover { background: #334155; }
    .chat {
      flex: 1;
      padding: 16px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .msg {
      max-width: 82%;
      padding: 10px 14px;
      border-radius: 14px;
      font-size: 0.9rem;
      line-height: 1.45;
      word-wrap: break-word;
    }
    .bot { background: #334155; align-self: flex-start; border-bottom-left-radius: 4px; }
    .user { background: #3b82f6; align-self: flex-end; border-bottom-right-radius: 4px; }
    .typing { color: #94a3b8; font-style: italic; }
    .chips {
      display: flex;
      gap: 6px;
      padding: 0 14px 10px;
      flex-wrap: wrap;
    }
    .chip {
      background: #0f172a;
      border: 1px solid #334155;
      color: #cbd5e1;
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.75rem;
      cursor: pointer;
    }
    .chip:hover { border-color: #3b82f6; color: #fff; }
    .input-bar {
      display: flex;
      gap: 8px;
      padding: 12px 14px;
      background: #0f172a;
      border-top: 1px solid #334155;
    }
    input {
      flex: 1;
      background: #1e293b;
      border: 1px solid #334155;
      color: #f1f5f9;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.9rem;
      outline: none;
    }
    input:focus { border-color: #3b82f6; }
    .send-btn {
      background: #3b82f6;
      border: none;
      color: #fff;
      padding: 0 16px;
      border-radius: 10px;
      font-weight: 600;
      cursor: pointer;
    }
    .send-btn:hover { background: #2563eb; }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <div>
        <h1>Mini AI Assistant</h1>
        <span>● Online (Offline NLP Engine)</span>
      </div>
      <button type="button" class="clear-btn" onclick="clearChat()">Clear</button>
    </div>

    <div class="chat" id="chat"></div>

    <div class="chips">
      <button type="button" class="chip" onclick="send('Time aur date?')">Time & Date</button>
      <button type="button" class="chip" onclick="send('25 * 4')">25 * 4</button>
      <button type="button" class="chip" onclick="send('Tell a joke')">Joke</button>
      <button type="button" class="chip" onclick="send('What is AI?')">What is AI?</button>
    </div>

    <form class="input-bar" onsubmit="handleSend(event)">
      <input id="msg" type="text" placeholder="Kuch pucho... (e.g. hi, 12+8, joke)" autocomplete="off" />
      <button type="submit" class="send-btn">Send</button>
    </form>
  </div>

  <script>
    const chat = document.getElementById("chat");
    const input = document.getElementById("msg");
    let timers = [];

    const intents = [
      { keys: ["hi", "hello", "hey", "hlo", "namaste"], replies: ["Hello! Kaise ho? Batao kya help karu?", "Hey! Main hoon Mini AI. Time, math, ya joke puch sakte ho."] },
      { keys: ["name", "who are you", "kaun ho", "tum kaun"], replies: ["Main Mini AI Assistant hoon — pure HTML, CSS aur JavaScript se bana hua!"] },
      { keys: ["ai", "artificial intelligence", "machine learning"], replies: ["AI matlab machines ko aise banana ki woh patterns samajh sakein, seekh sakein, aur smart decisions le sakein."] },
      { keys: ["html", "css", "javascript", "coding"], replies: ["HTML structure banata hai, CSS design deta hai, aur JavaScript brain (logic) add karta hai — jaise yeh chatbot!"] },
      { keys: ["joke", "funny", "chutkula", "hasao"], replies: [
        "Programmer ne wife ko kaha: '1 litre milk laana, aur agar ande milein toh 6 le aana.' Woh 6 litre milk le aayi!",
        "HTML aur CSS ki dosti kyun chali? Kyunki CSS ne HTML ko hamesha achha dikhaya!"
      ]},
      { keys: ["study", "padhai", "exam", "tip"], replies: ["Study tip: 25 min focus + 5 min break (Pomodoro). Phone silent rakho aur concepts bol kar revise karo."] },
      { keys: ["sad", "tired", "stressed", "dukhi", "motivate"], replies: ["Chhota step bhi progress hai. Ek deep breath lo aur bas ek easy task khatam karo — momentum apne aap ban jayega!"] },
      { keys: ["happy", "great", "awesome", "khush", "mast"], replies: ["Sunkar badhiya laga! Isi energy ke saath aage badho."] },
      { keys: ["thank", "thanks", "shukriya"], replies: ["You're welcome! Kuch aur puchna ho toh batao."] },
      { keys: ["bye", "goodbye", "alvida"], replies: ["Bye! Phir milte hain."] }
    ];

    function hasWord(text, key) {
      const safe = key.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
      return new RegExp(`\\b${safe}\\b`, "i").test(text);
    }

    function tryMath(text) {
      const m = text.match(/^\s*(?:calc(?:ulate)?\s+)?(-?\d+(?:\.\d+)?)\s*([+\-*/%])\s*(-?\d+(?:\.\d+)?)\s*=?\s*$/i);
      if (!m) return null;
      const a = parseFloat(m[1]), op = m[2], b = parseFloat(m[3]);
      if ((op === "/" || op === "%") && b === 0) return "Zero se divide nahi kar sakte!";
      const ops = { "+": a + b, "-": a - b, "*": a * b, "/": a / b, "%": a % b };
      return `Answer: ${Number(ops[op].toFixed(6))}`;
    }

    function getAIReply(raw) {
      const q = raw.trim();
      const math = tryMath(q);
      if (math) return math;

      const asksTime = hasWord(q, "time") || hasWord(q, "samay") || hasWord(q, "clock");
      const asksDate = hasWord(q, "date") || hasWord(q, "today") || hasWord(q, "aaj");
      const now = new Date();
      if (asksTime && asksDate) {
        return `Aaj ${now.toLocaleDateString("en-IN", { weekday: "long", day: "numeric", month: "long", year: "numeric" })} hai aur time ${now.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })} hai.`;
      }
      if (asksTime) return "Abhi time hai: " + now.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });
      if (asksDate) return "Aaj ki date hai: " + now.toLocaleDateString("en-IN", { weekday: "long", day: "numeric", month: "long", year: "numeric" });

      let best = null, bestScore = 0;
      for (const intent of intents) {
        let score = 0;
        for (const k of intent.keys) if (hasWord(q, k)) score += k.length;
        if (score > bestScore) { bestScore = score; best = intent; }
      }
      if (best) return best.replies[Math.floor(Math.random() * best.replies.length)];
      return `"${q}" ke baare mein abhi mujhe train nahi kiya gaya hai. Try karo: time, date, joke, AI, ya 45 * 3.`;
    }

    function addMsg(text, role, extraClass = "") {
      const div = document.createElement("div");
      div.className = `msg ${role} ${extraClass}`.trim();
      div.textContent = text;
      chat.appendChild(div);
      chat.scrollTop = chat.scrollHeight;
      return div;
    }

    function send(text) {
      const q = text.trim();
      if (!q) return;
      addMsg(q, "user");
      input.value = "";
      const typing = addMsg("Thinking...", "bot", "typing");
      const t = setTimeout(() => {
        typing.remove();
        addMsg(getAIReply(q), "bot");
      }, 400);
      timers.push(t);
    }

    function handleSend(e) {
      e.preventDefault();
      send(input.value);
    }

    function clearChat() {
      timers.forEach(clearTimeout);
      timers = [];
      chat.innerHTML = "";
      addMsg("Namaste! Main tumhara Mini AI hoon. Niche diye buttons ya koi message try karo.", "bot");
    }

    clearChat();
  </script>
</body>
</html>
