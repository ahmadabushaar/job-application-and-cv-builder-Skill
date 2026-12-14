# Live Bewerbung Editor — كود React الكامل

## متى تبنيه؟

بعد جمع البيانات وبناء content.json — ابنِ هذا الـ Artifact مباشرة.
المستخدم يعدّل بيده والـ Preview يتحدث فوراً.

## الكود الكامل

```jsx
import { useState, useCallback } from "react";

// ─── البيانات الأولية من content.json ────────────────────────
const INITIAL_DATA = {
  person: {
    name: "Max Mustermann",
    address: "Musterstraße 1, 12345 Musterstadt",
    phone: "0151 00000000",
    email: "max.mustermann@example.com",
    birth_date: "01.01.1995",
    birth_place: "Musterstadt",
    nationality: "Deutsch",
    license: "Klasse B",
  },
  stelle: {
    title: "Industrieelektriker",
    fachrichtung: "Betriebstechnik",
    company: "[Firmenname]",
    address: "[Adresse]",
    contact_person: "",
    eintrittstermin: "[TT.MM.JJJJ]",
  },
  berufserfahrung: [
    {
      id: 1, von: "05/2023", bis: "heute",
      title: "Elektriker – Betriebstechnik",
      company: "Beispiel Produktion GmbH",
      bullets: [
        "Selbstständige Instandhaltung elektrischer Betriebsmittel",
        "Fehlerdiagnose und Störungsbehebung an Produktionsanlagen",
        "Dokumentation nach DGUV-Vorschriften",
      ],
    },
    {
      id: 2, von: "11/2022", bis: "05/2023",
      title: "Elektriker – Instandhaltung",
      company: "Muster Automation GmbH",
      bullets: [
        "Instandhaltung automatisierter Fertigungsanlagen",
        "Elektrische Prüfungen nach VDE 0105",
      ],
    },
  ],
  ausbildung: [
    {
      id: 1, von: "09/2018", bis: "07/2020",
      title: "Industrieelektriker – Fachrichtung Betriebstechnik",
      institution: "Beispiel Ausbildungsbetrieb GmbH · IHK",
    },
  ],
  sprachen: [
    { id: 1, lang: "Arabisch", level: "Muttersprache" },
    { id: 2, lang: "Deutsch",  level: "Gute Kenntnisse (B2)" },
  ],
  zertifikate: [
    "Höhenrettungsschein (2023)",
    "Erste-Hilfe-Zertifikat (2022)",
    "Hebebühnenzertifikat (2022)",
  ],
  anschreiben: [
    "Seit über fünf Jahren bringe ich elektrische Anlagen zum Laufen – und halte sie am Laufen. Von der Fehlerdiagnose an SPS-gesteuerten Fertigungslinien bis zur selbstständigen Instandhaltung unter Schichtbedingungen: Präzision und Verlässlichkeit sind für mich kein Anspruch, sondern tägliche Praxis.",
    "Nach meiner Ausbildung zum Industrieelektriker mit Fachrichtung Betriebstechnik (IHK-Abschluss 2020) habe ich in Logistik und Maschinenbau fundierte Praxis gesammelt. Meine Stärken liegen in der systematischen Störungsanalyse und der Einhaltung von Sicherheitsvorschriften nach DGUV.",
    "Für Rückfragen stehe ich jederzeit zur Verfügung. Mein frühestmöglicher Eintrittstermin ist der [TT.MM.JJJJ].",
  ],
};

const TEMPLATES = {
  technical: { primary: "#1A1A2E", accent: "#C8961E", label: "Technical / Handwerk" },
  modern:    { primary: "#0F172A", accent: "#3B82F6", label: "Modern / IT" },
  classic:   { primary: "#2C3E50", accent: "#7F8C8D", label: "Classic German" },
  executive: { primary: "#1C1C1C", accent: "#B8860B", label: "Executive" },
};

// ─── Komponenten ─────────────────────────────────────────────

function Field({ label, value, onChange, multiline = false }) {
  return (
    <div style={{ marginBottom: 8 }}>
      <label style={{ display: "block", fontSize: 10, color: "#666", marginBottom: 2 }}>
        {label}
      </label>
      {multiline ? (
        <textarea
          value={value}
          onChange={e => onChange(e.target.value)}
          rows={3}
          style={{ width: "100%", fontSize: 11, padding: 4, border: "1px solid #ddd", borderRadius: 3, resize: "vertical" }}
        />
      ) : (
        <input
          value={value}
          onChange={e => onChange(e.target.value)}
          style={{ width: "100%", fontSize: 11, padding: 4, border: "1px solid #ddd", borderRadius: 3 }}
        />
      )}
    </div>
  );
}

function Section({ title, children, color }) {
  return (
    <div style={{ marginBottom: 16 }}>
      <div style={{
        fontSize: 10, fontWeight: "bold", textTransform: "uppercase",
        letterSpacing: 1, color, borderBottom: `2px solid ${color}`,
        paddingBottom: 3, marginBottom: 8
      }}>
        {title}
      </div>
      {children}
    </div>
  );
}

// ─── Editor Panel ─────────────────────────────────────────────
function EditorPanel({ data, setData, template }) {
  const { primary, accent } = TEMPLATES[template];
  const update = (section, field, val) =>
    setData(d => ({ ...d, [section]: { ...d[section], [field]: val } }));

  return (
    <div style={{ padding: 12, overflowY: "auto", height: "100%", fontSize: 12 }}>

      <Section title="Persönliche Daten" color={primary}>
        <Field label="Name" value={data.person.name} onChange={v => update("person","name",v)} />
        <Field label="Adresse" value={data.person.address} onChange={v => update("person","address",v)} />
        <Field label="Telefon" value={data.person.phone} onChange={v => update("person","phone",v)} />
        <Field label="E-Mail" value={data.person.email} onChange={v => update("person","email",v)} />
        <Field label="Geburtsdatum" value={data.person.birth_date} onChange={v => update("person","birth_date",v)} />
        <Field label="Geburtsort" value={data.person.birth_place} onChange={v => update("person","birth_place",v)} />
      </Section>

      <Section title="Stelle" color={primary}>
        <Field label="Stelle" value={data.stelle.title} onChange={v => update("stelle","title",v)} />
        <Field label="Fachrichtung" value={data.stelle.fachrichtung} onChange={v => update("stelle","fachrichtung",v)} />
        <Field label="Firmenname" value={data.stelle.company} onChange={v => update("stelle","company",v)} />
        <Field label="Eintrittstermin" value={data.stelle.eintrittstermin} onChange={v => update("stelle","eintrittstermin",v)} />
      </Section>

      <Section title="Anschreiben" color={primary}>
        {data.anschreiben.map((abs, i) => (
          <div key={i} style={{ marginBottom: 6 }}>
            <label style={{ fontSize: 10, color: "#666" }}>Absatz {i+1}</label>
            <textarea
              value={abs}
              onChange={e => setData(d => ({
                ...d,
                anschreiben: d.anschreiben.map((a,j) => j===i ? e.target.value : a)
              }))}
              rows={4}
              style={{ width: "100%", fontSize: 10, padding: 4, border: "1px solid #ddd", borderRadius: 3, resize: "vertical" }}
            />
          </div>
        ))}
      </Section>

      <Section title="Berufserfahrung" color={primary}>
        {data.berufserfahrung.map((job, i) => (
          <div key={job.id} style={{ border: "1px solid #eee", borderRadius: 4, padding: 8, marginBottom: 8 }}>
            <div style={{ fontSize: 10, color: accent, fontWeight: "bold", marginBottom: 4 }}>
              Job {i+1}
            </div>
            <Field label="Zeitraum Von" value={job.von}
              onChange={v => setData(d => ({...d, berufserfahrung: d.berufserfahrung.map((j,k)=> k===i?{...j,von:v}:j)}))} />
            <Field label="Zeitraum Bis" value={job.bis}
              onChange={v => setData(d => ({...d, berufserfahrung: d.berufserfahrung.map((j,k)=> k===i?{...j,bis:v}:j)}))} />
            <Field label="Position" value={job.title}
              onChange={v => setData(d => ({...d, berufserfahrung: d.berufserfahrung.map((j,k)=> k===i?{...j,title:v}:j)}))} />
            <Field label="Firma" value={job.company}
              onChange={v => setData(d => ({...d, berufserfahrung: d.berufserfahrung.map((j,k)=> k===i?{...j,company:v}:j)}))} />
          </div>
        ))}
      </Section>

    </div>
  );
}

// ─── Preview Panel ─────────────────────────────────────────────
function PreviewPanel({ data, template }) {
  const { primary, accent } = TEMPLATES[template];

  return (
    <div style={{
      background: "#fff",
      width: "100%",
      height: "100%",
      overflowY: "auto",
      padding: 24,
      fontFamily: "Calibri, Arial, sans-serif",
      fontSize: 10,
      color: "#222",
      boxShadow: "inset 0 0 0 1px #e0e0e0"
    }}>

      {/* ── Deckblatt Preview ── */}
      <div style={{ borderBottom: `3px solid ${primary}`, paddingBottom: 12, marginBottom: 12 }}>
        <div style={{ display: "flex", gap: 12 }}>
          <div style={{
            width: 70, height: 90, background: "#f0f0f0",
            border: `2px solid ${accent}`, borderRadius: 2,
            display: "flex", alignItems: "center", justifyContent: "center",
            fontSize: 9, color: "#999", flexShrink: 0
          }}>Foto</div>
          <div>
            <div style={{ fontSize: 18, fontWeight: "bold", color: primary }}>
              {data.person.name}
            </div>
            <div style={{ fontSize: 9, color: "#888", marginTop: 2, marginBottom: 8 }}>
              Elektriker · Betriebstechnik · Instandhaltung
            </div>
            <div style={{ height: 2, background: `linear-gradient(to right, ${accent}, transparent)`, marginBottom: 8 }} />
            <div style={{ fontSize: 7, color: "#aaa", textTransform: "uppercase", letterSpacing: 1 }}>Bewerbung als</div>
            <div style={{ fontSize: 12, fontWeight: "bold", color: primary }}>
              {data.stelle.title}
            </div>
            <div style={{ fontSize: 9, color: "#666" }}>Fachrichtung {data.stelle.fachrichtung}</div>
            <div style={{ fontSize: 9, color: "#666", marginTop: 4 }}>
              Eintrittstermin: {data.stelle.eintrittstermin}
            </div>
          </div>
        </div>
        <div style={{ fontSize: 8, color: "#aaa", textAlign: "center", marginTop: 10, borderTop: "1px solid #eee", paddingTop: 6 }}>
          Anschreiben · Lebenslauf · Zeugnisse
        </div>
      </div>

      {/* ── Anschreiben Preview ── */}
      <div style={{ marginBottom: 12, borderBottom: `1px solid ${primary}20`, paddingBottom: 12 }}>
        <div style={{ textAlign: "right", fontSize: 9, color: "#555", marginBottom: 8, lineHeight: 1.6 }}>
          <strong style={{ color: primary }}>{data.person.name}</strong><br/>
          {data.person.address}<br/>
          {data.person.phone} · {data.person.email}
        </div>
        <div style={{
          fontWeight: "bold", fontSize: 10, color: primary,
          borderLeft: `3px solid ${accent}`, paddingLeft: 6, marginBottom: 8
        }}>
          Bewerbung als {data.stelle.title} – Fachrichtung {data.stelle.fachrichtung}
        </div>
        <div style={{ fontSize: 9, marginBottom: 6 }}>Sehr geehrte Damen und Herren,</div>
        {data.anschreiben.map((abs, i) => (
          <div key={i} style={{ fontSize: 9, marginBottom: 5, lineHeight: 1.5, textAlign: "justify" }}>
            {abs.substring(0, 120)}...
          </div>
        ))}
        <div style={{ fontSize: 9, marginTop: 8 }}>Mit freundlichen Grüßen</div>
        <div style={{ fontWeight: "bold", fontSize: 9, marginTop: 12 }}>{data.person.name}</div>
      </div>

      {/* ── Lebenslauf Preview ── */}
      <div>
        <div style={{ display: "flex", alignItems: "flex-end", gap: 8, marginBottom: 6 }}>
          <div style={{
            width: 45, height: 60, background: "#f0f0f0",
            border: `1px solid ${accent}`, borderRadius: 2, flexShrink: 0
          }} />
          <div>
            <div style={{ fontSize: 14, fontWeight: "bold", color: primary }}>LEBENSLAUF</div>
            <div style={{ fontSize: 10, color: "#888" }}>{data.person.name}</div>
          </div>
        </div>
        <div style={{ borderTop: `2px solid ${primary}`, marginBottom: 8 }} />

        {/* Persönliche Daten */}
        <div style={{ fontSize: 7, fontWeight: "bold", textTransform: "uppercase", letterSpacing: 1, color: primary, borderBottom: `1px solid ${accent}`, paddingBottom: 2, marginBottom: 4 }}>
          Persönliche Daten
        </div>
        {[
          ["Geburtsdatum", `${data.person.birth_date}, ${data.person.birth_place}`],
          ["Adresse", data.person.address],
          ["Telefon", data.person.phone],
          ["E-Mail", data.person.email],
        ].map(([k,v]) => (
          <div key={k} style={{ display: "flex", fontSize: 8, marginBottom: 2 }}>
            <span style={{ width: 60, color: "#999", flexShrink: 0 }}>{k}</span>
            <span style={{ fontWeight: "bold", color: primary }}>{v}</span>
          </div>
        ))}

        {/* Berufserfahrung */}
        <div style={{ fontSize: 7, fontWeight: "bold", textTransform: "uppercase", letterSpacing: 1, color: primary, borderBottom: `1px solid ${accent}`, paddingBottom: 2, marginBottom: 4, marginTop: 8 }}>
          Berufserfahrung
        </div>
        {data.berufserfahrung.map(job => (
          <div key={job.id} style={{ display: "flex", fontSize: 8, marginBottom: 5 }}>
            <span style={{ width: 60, color: "#999", flexShrink: 0, lineHeight: 1.4 }}>
              {job.von} –<br/>{job.bis}
            </span>
            <div>
              <div style={{ fontWeight: "bold", color: primary }}>{job.title}</div>
              <div style={{ color: "#555" }}>{job.company}</div>
              {job.bullets.slice(0,2).map((b,i) => (
                <div key={i} style={{ color: "#777" }}>▸ {b}</div>
              ))}
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// ─── Pre-Check ────────────────────────────────────────────────
function runPreCheck(data) {
  const errors = [], warnings = [];

  if (!data.person.name)       errors.push("❌ Name fehlt");
  if (!data.person.phone)      errors.push("❌ Telefonnummer fehlt");
  if (!data.person.email)      errors.push("❌ E-Mail fehlt");
  if (!data.person.birth_date) errors.push("❌ Geburtsdatum fehlt");
  if (!data.stelle.company || data.stelle.company.includes("["))
    warnings.push("⚠️ Firmenname nicht ausgefüllt");
  if (!data.stelle.eintrittstermin)
    warnings.push("⚠️ Eintrittstermin fehlt");
  if (!data.berufserfahrung.length)
    errors.push("❌ Keine Berufserfahrung eingetragen");
  if (!data.anschreiben[0] || data.anschreiben[0].startsWith("Ich"))
    warnings.push("⚠️ Anschreiben beginnt mit 'Ich' — bitte ändern");

  const emailOk = /^[^@]+@[^@]+\.[^@]+$/.test(data.person.email);
  if (data.person.email && !emailOk) errors.push("❌ E-Mail Format ungültig");

  return { errors, warnings, pass: errors.length === 0 };
}

// ─── Haupt-App ────────────────────────────────────────────────
export default function BewerbungEditor() {
  const [data, setData]         = useState(INITIAL_DATA);
  const [template, setTemplate] = useState("technical");
  const [checkResult, setCheck] = useState(null);
  const [showCheck, setShowCheck] = useState(false);

  const { primary, accent } = TEMPLATES[template];

  const handleExport = () => {
    const result = runPreCheck(data);
    setCheck(result);
    setShowCheck(true);
    if (!result.pass) return;
    // في الـ Artifact — أرسل للـ Claude ليبني PDF
    sendPrompt(`Export PDF — Daten bereit. Template: ${template}. Bitte PDF generieren.`);
  };

  const handleCheck = () => {
    setCheck(runPreCheck(data));
    setShowCheck(true);
  };

  return (
    <div style={{ height: "100vh", display: "flex", flexDirection: "column", fontFamily: "system-ui, sans-serif" }}>

      {/* ── Toolbar ── */}
      <div style={{
        background: primary, color: "#fff", padding: "8px 12px",
        display: "flex", alignItems: "center", gap: 12, flexShrink: 0
      }}>
        <span style={{ fontWeight: "bold", fontSize: 13 }}>📄 Bewerbung Editor</span>
        <select
          value={template}
          onChange={e => setTemplate(e.target.value)}
          style={{ fontSize: 11, padding: "2px 6px", borderRadius: 3, border: "none" }}
        >
          {Object.entries(TEMPLATES).map(([k, v]) => (
            <option key={k} value={k}>{v.label}</option>
          ))}
        </select>
        <div style={{ marginLeft: "auto", display: "flex", gap: 8 }}>
          <button onClick={handleCheck} style={{
            background: "#ffffff30", color: "#fff", border: "1px solid #ffffff50",
            padding: "4px 10px", borderRadius: 3, cursor: "pointer", fontSize: 11
          }}>✅ Pre-Check</button>
          <button onClick={() => sendPrompt("ATS Version erstellen")} style={{
            background: "#ffffff20", color: "#fff", border: "1px solid #ffffff50",
            padding: "4px 10px", borderRadius: 3, cursor: "pointer", fontSize: 11
          }}>🤖 ATS</button>
          <button onClick={handleExport} style={{
            background: accent, color: "#fff", border: "none",
            padding: "4px 12px", borderRadius: 3, cursor: "pointer", fontSize: 11, fontWeight: "bold"
          }}>📄 Export PDF</button>
        </div>
      </div>

      {/* ── Pre-Check Result ── */}
      {showCheck && checkResult && (
        <div style={{
          background: checkResult.pass ? "#f0fff4" : "#fff5f5",
          border: `1px solid ${checkResult.pass ? "#68d391" : "#fc8181"}`,
          padding: "8px 12px", fontSize: 11
        }}>
          {checkResult.errors.map((e,i) => <div key={i} style={{ color: "#c53030" }}>{e}</div>)}
          {checkResult.warnings.map((w,i) => <div key={i} style={{ color: "#b7791f" }}>{w}</div>)}
          {checkResult.pass && <div style={{ color: "#276749" }}>✅ Alles in Ordnung — bereit für Export</div>}
          <button onClick={() => setShowCheck(false)} style={{
            float: "right", background: "none", border: "none", cursor: "pointer", color: "#666"
          }}>✕</button>
        </div>
      )}

      {/* ── Main Layout ── */}
      <div style={{ flex: 1, display: "grid", gridTemplateColumns: "320px 1fr", overflow: "hidden" }}>

        {/* Editor */}
        <div style={{ borderRight: "1px solid #e0e0e0", overflow: "hidden" }}>
          <EditorPanel data={data} setData={setData} template={template} />
        </div>

        {/* Preview */}
        <div style={{ background: "#f5f5f5", padding: 16, overflow: "auto" }}>
          <div style={{ maxWidth: 500, margin: "0 auto", background: "#fff", boxShadow: "0 2px 8px #0002" }}>
            <PreviewPanel data={data} template={template} />
          </div>
        </div>

      </div>
    </div>
  );
}
```

## كيف تستدعيه

```
١. بعد جمع البيانات وبناء content.json
٢. ابنِ هذا الـ Artifact كـ .jsx
٣. امنح المستخدم الـ Artifact للتعديل
٤. عندما يضغط "Export PDF" — Claude يستقبل الطلب ويبني PDF
```
