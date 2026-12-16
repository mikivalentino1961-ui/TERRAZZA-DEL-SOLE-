// Cloudflare Pages Function: unisce i calendari iCal di Airbnb e Booking e restituisce le notti occupate.
// I link iCal sono privati: stanno nelle variabili d'ambiente di Cloudflare (ICAL_CAMERA_BLU, ICAL_CAMERA_VERDE),
// ognuna può contenere più link separati da virgola o da a capo (es. Airbnb + Booking).

const UNITS = [
  { id: "camera-verde", name: "Camera Verde", env: "ICAL_CAMERA_VERDE" },
  { id: "camera-blu", name: "Camera Blu", env: "ICAL_CAMERA_BLU" },
];

const pad = (n) => String(n).padStart(2, "0");
const iso = (d) => `${d.getUTCFullYear()}-${pad(d.getUTCMonth() + 1)}-${pad(d.getUTCDate())}`;

function parseDate(v) {
  const m = /(\d{4})(\d{2})(\d{2})/.exec(v || "");
  return m ? new Date(Date.UTC(+m[1], +m[2] - 1, +m[3])) : null;
}

// Restituisce le notti occupate (YYYY-MM-DD) di un file iCal. DTEND è escluso.
function nightsFromIcs(text) {
  const lines = text.replace(/\r/g, "").replace(/\n[ \t]/g, "").split("\n");
  const nights = [];
  let ev = null;
  for (const line of lines) {
    if (line === "BEGIN:VEVENT") ev = {};
    else if (line === "END:VEVENT") {
      if (ev && ev.start && ev.end && !/CANCELLED/i.test(ev.status || "")) {
        for (let d = new Date(ev.start); d < ev.end && nights.length < 5000; d = new Date(d.getTime() + 864e5)) nights.push(iso(d));
      }
      ev = null;
    } else if (ev) {
      const i = line.indexOf(":");
      if (i < 0) continue;
      const key = line.slice(0, i).split(";")[0].toUpperCase(), val = line.slice(i + 1);
      if (key === "DTSTART") ev.start = parseDate(val);
      else if (key === "DTEND") ev.end = parseDate(val);
      else if (key === "STATUS") ev.status = val;
    }
  }
  return nights;
}

async function fetchIcs(url) {
  const ctl = new AbortController();
  const t = setTimeout(() => ctl.abort(), 8000);
  try {
    const r = await fetch(url, { signal: ctl.signal, headers: { "User-Agent": "TerrazzaDelSole-Calendar/1.0" } });
    if (!r.ok) throw new Error("HTTP " + r.status);
    const txt = await r.text();
    if (!txt.includes("BEGIN:VCALENDAR")) throw new Error("not ical");
    return txt;
  } finally { clearTimeout(t); }
}

export async function onRequestGet({ env }) {
  const headers = { "Content-Type": "application/json; charset=utf-8", "Cache-Control": "public, max-age=600" };
  try {
    const busy = {};
    let configured = 0;
    for (const u of UNITS) {
      const urls = String(env[u.env] || "").split(/[\s,]+/).filter((x) => /^https:\/\//.test(x));
      if (urls.length) configured++;
      const set = new Set();
      const results = await Promise.all(urls.map(fetchIcs));
      for (const txt of results) for (const n of nightsFromIcs(txt)) set.add(n);
      busy[u.id] = [...set].sort();
    }
    // Se non c'è nessun calendario collegato (o uno dei due manca) il sito resta in modalità "solo richieste".
    if (configured < UNITS.length) return new Response(JSON.stringify({ error: "calendars not configured" }), { status: 503, headers: { "Content-Type": "application/json" } });
    const body = {
      currency: "EUR", depositPercent: 30,
      units: UNITS.map((u) => ({ id: u.id, name: u.name, guests: 2, minNights: 2, cleaning: 0, prices: { bassa: 0, media: 0, alta: 0 } })),
      busy, updated: new Date().toISOString(),
    };
    return new Response(JSON.stringify(body), { headers });
  } catch (e) {
    return new Response(JSON.stringify({ error: "calendar unavailable" }), { status: 503, headers: { "Content-Type": "application/json" } });
  }
}
