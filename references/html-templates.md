# HTML Templates — الكود الكامل

## shared.css — القواعد المشتركة لكل القوالب

```css
/* ─── A4 Setup ─── */
@page {
  size: A4;
  margin: 2cm 2cm 2cm 3cm;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  width: 21cm;
  min-height: 29.7cm;
  font-size: 11pt;
  line-height: 1.4;
  color: #222222;
  -webkit-print-color-adjust: exact;
  print-color-adjust: exact;
}

/* صورة شخصية */
.photo {
  width: 4cm;
  height: 5.3cm;
  object-fit: cover;
  object-position: top center;
  border-radius: 2px;
  display: block;
}

/* لا تكسر الإدخالات عند الطباعة */
.cv-entry    { page-break-inside: avoid; }
.no-break    { page-break-inside: avoid; }
.page-break  { page-break-after: always; }

/* قسم الـ CV */
.section { margin-bottom: 12pt; }
.section-title {
  font-size: 8.5pt;
  font-weight: bold;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding-bottom: 4pt;
  margin-bottom: 8pt;
  border-bottom: 1.5pt solid currentColor;
}

/* صف CV: تاريخ | محتوى */
.cv-row {
  display: grid;
  grid-template-columns: 4.2cm 1fr;
  gap: 0 0.5cm;
  margin-bottom: 8pt;
}
.cv-date   { font-size: 9pt; padding-top: 1pt; }
.cv-role   { font-weight: bold; font-size: 10.5pt; }
.cv-org    { font-size: 10pt; margin-top: 2pt; }
.cv-bullet { font-size: 9.5pt; margin-top: 2pt; padding-left: 10pt; }
.cv-bullet::before { content: "▸  "; }

/* Anlagen */
.anlagen { margin-top: 8pt; }
.anlagen-title { font-weight: bold; font-size: 10pt; }
.anlage-item   { font-size: 10pt; margin-top: 2pt; }
.anlage-item::before { content: "– "; }
```

---

## technical.html — للحِرف (Elektriker, Mechaniker, Handwerk)

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<style>
/* ─── Variables ─── */
:root {
  --primary: #1A1A2E;
  --accent:  #C8961E;   /* ذهبي */
  --gray:    #555555;
  --lgray:   #888888;
  --font:    'Calibri', 'Arial', sans-serif;
}

/* shared.css هنا */
{{ shared_css }}

body { font-family: var(--font); }

/* ─── DECKBLATT ─── */
.deckblatt {
  min-height: 29.7cm;
  display: flex;
  flex-direction: column;
  padding: 0;
}

.deck-main {
  display: grid;
  grid-template-columns: 5cm 1fr;
  gap: 0 0.8cm;
  margin-bottom: 1cm;
}

.deck-left .photo { border: 2px solid var(--accent); }

.deck-contact {
  margin-top: 0.6cm;
  font-size: 9.5pt;
  color: var(--gray);
  line-height: 1.8;
}
.deck-contact span { color: var(--accent); margin-right: 4pt; }

.deck-right {
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding-top: 0.8cm;
}

.deck-name {
  font-size: 26pt;
  font-weight: bold;
  color: var(--primary);
  margin-bottom: 4pt;
}

.deck-subtitle {
  font-size: 11pt;
  color: var(--lgray);
  margin-bottom: 12pt;
}

.deck-divider {
  height: 2px;
  background: linear-gradient(to right, var(--accent), transparent);
  margin-bottom: 12pt;
}

.deck-label {
  font-size: 8pt;
  color: var(--lgray);
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 4pt;
}

.deck-stelle {
  font-size: 16pt;
  font-weight: bold;
  color: var(--primary);
  margin-bottom: 4pt;
}

.deck-fr { font-size: 11pt; color: var(--gray); margin-bottom: 8pt; }
.deck-eintritt { font-size: 10pt; color: var(--gray); }

.deck-footer {
  margin-top: auto;
  border-top: 1px solid var(--lgray);
  padding-top: 6pt;
  text-align: center;
  font-size: 9.5pt;
  color: var(--lgray);
}

/* ─── ANSCHREIBEN ─── */
.anschreiben { padding-top: 0; }

.absender {
  text-align: right;
  margin-bottom: 0.8cm;
  line-height: 1.6;
}
.absender .name { font-weight: bold; color: var(--primary); font-size: 11pt; }
.absender .info { font-size: 10pt; color: var(--gray); }

.datum { text-align: right; font-size: 10.5pt; margin-bottom: 0.8cm; }

.empfaenger { margin-bottom: 0.6cm; line-height: 1.6; }
.empfaenger .firm { font-weight: bold; }

.betreff {
  font-size: 12pt;
  font-weight: bold;
  color: var(--primary);
  margin: 0.6cm 0;
  border-left: 3pt solid var(--accent);
  padding-left: 8pt;
}

.anrede { margin-bottom: 0.5cm; }

.absatz { margin-bottom: 0.4cm; text-align: justify; line-height: 1.5; }

.gruss { margin: 0.6cm 0 0.8cm; }
.unterschrift { font-weight: bold; margin-bottom: 0.5cm; }

/* ─── LEBENSLAUF ─── */
.lebenslauf-header {
  display: grid;
  grid-template-columns: 3.5cm 1fr;
  gap: 0 0.6cm;
  margin-bottom: 0.5cm;
  align-items: end;
}

.lv-title {
  font-size: 20pt;
  font-weight: bold;
  color: var(--primary);
  letter-spacing: 1px;
}
.lv-name { font-size: 12pt; color: var(--gray); margin-top: 2pt; }

/* Section headers */
.section-title { color: var(--primary); border-color: var(--accent); }
.cv-date  { color: var(--lgray); }
.cv-role  { color: var(--primary); }
.cv-org   { color: var(--gray); }
.cv-bullet{ color: var(--gray); }
</style>
</head>
<body>

<!-- ══ DECKBLATT ══ -->
<div class="deckblatt page-break">
  <div class="deck-main">
    <div class="deck-left">
      {% if person.photo %}
      <img class="photo" src="{{ person.photo }}" alt="Bewerbungsfoto">
      {% endif %}
      <div class="deck-contact">
        <div><span>📍</span>{{ person.address }}</div>
        <div><span>📱</span>{{ person.phone }}</div>
        <div><span>✉</span>{{ person.email }}</div>
        <div><span>🗓</span>{{ person.birth_date }}, {{ person.birth_place }}</div>
      </div>
    </div>
    <div class="deck-right">
      <div class="deck-name">{{ person.name }}</div>
      <div class="deck-subtitle">{{ person.profession_label }}</div>
      <div class="deck-divider"></div>
      <div class="deck-label">Bewerbung als</div>
      <div class="deck-stelle">{{ stelle.title }}</div>
      <div class="deck-fr">Fachrichtung {{ stelle.fachrichtung }}</div>
      <div class="deck-eintritt">Frühestmöglicher Eintrittstermin: {{ stelle.eintrittstermin }}</div>
    </div>
  </div>
  <div class="deck-footer">
    Anschreiben &nbsp;·&nbsp; Lebenslauf &nbsp;·&nbsp; Zeugnisse
    {% if person.gleichstellung %}&nbsp;·&nbsp; Gleichstellungsbescheid{% endif %}
  </div>
</div>

<!-- ══ ANSCHREIBEN ══ -->
<div class="anschreiben page-break">
  <div class="absender">
    <div class="name">{{ person.name }}</div>
    <div class="info">{{ person.address }}</div>
    <div class="info">{{ person.phone }} &nbsp;·&nbsp; {{ person.email }}</div>
  </div>

  <div class="datum">{{ ort }}, {{ datum }}</div>

  <div class="empfaenger">
    <div class="firm">{{ stelle.company }}</div>
    <div>{{ stelle.address }}</div>
    {% if stelle.contact_person %}<div>z. Hd. {{ stelle.contact_person }}</div>{% endif %}
  </div>

  <div class="betreff">Bewerbung als {{ stelle.title }}{% if stelle.fachrichtung %} – Fachrichtung {{ stelle.fachrichtung }}{% endif %}</div>

  <div class="anrede">{% if stelle.contact_person %}Sehr geehrte/r {{ stelle.contact_person }},{% else %}Sehr geehrte Damen und Herren,{% endif %}</div>

  {% for absatz in anschreiben_absaetze %}
  <div class="absatz">{{ absatz }}</div>
  {% endfor %}

  <div class="gruss">Mit freundlichen Grüßen</div>
  <br><br>
  <div class="unterschrift">{{ person.name }}</div>

  <div class="anlagen">
    <div class="anlagen-title">Anlagen:</div>
    {% for anlage in anlagen %}
    <div class="anlage-item">{{ anlage }}</div>
    {% endfor %}
  </div>
</div>

<!-- ══ LEBENSLAUF ══ -->
<div class="lebenslauf">
  <div class="lebenslauf-header">
    {% if person.photo %}
    <img class="photo" src="{{ person.photo }}" alt="" style="width:3cm;height:4cm">
    {% endif %}
    <div>
      <div class="lv-title">LEBENSLAUF</div>
      <div class="lv-name">{{ person.name }}</div>
    </div>
  </div>
  <hr style="border:none;border-top:2px solid #1A1A2E;margin-bottom:12pt">

  <!-- Persönliche Daten -->
  <div class="section no-break">
    <div class="section-title">Persönliche Daten</div>
    {% for key, val in persoenliche_daten.items() %}
    <div class="cv-row">
      <div class="cv-date">{{ key }}</div>
      <div class="cv-role">{{ val }}</div>
    </div>
    {% endfor %}
  </div>

  <!-- Berufserfahrung -->
  <div class="section">
    <div class="section-title">Berufserfahrung</div>
    {% for job in berufserfahrung %}
    <div class="cv-entry cv-row">
      <div class="cv-date">{{ job.von }} – {{ job.bis }}</div>
      <div>
        <div class="cv-role">{{ job.title }}</div>
        {% if job.company %}<div class="cv-org">{{ job.company }}</div>{% endif %}
        {% for b in job.bullets %}<div class="cv-bullet">{{ b }}</div>{% endfor %}
      </div>
    </div>
    {% endfor %}
  </div>

  <!-- Ausbildung -->
  <div class="section">
    <div class="section-title">Ausbildung &amp; Schulbildung</div>
    {% for edu in ausbildung %}
    <div class="cv-entry cv-row">
      <div class="cv-date">{{ edu.von }} – {{ edu.bis }}</div>
      <div>
        <div class="cv-role">{{ edu.title }}</div>
        {% if edu.institution %}<div class="cv-org">{{ edu.institution }}</div>{% endif %}
      </div>
    </div>
    {% endfor %}
  </div>

  <!-- Zertifikate -->
  {% if zertifikate %}
  <div class="section no-break">
    <div class="section-title">Zertifikate &amp; Zusatzqualifikationen</div>
    {% for z in zertifikate %}
    <div class="cv-row">
      <div class="cv-date"></div>
      <div class="cv-bullet">{{ z }}</div>
    </div>
    {% endfor %}
  </div>
  {% endif %}

  <!-- Sprachen -->
  <div class="section no-break">
    <div class="section-title">Sprachkenntnisse</div>
    {% for s in sprachen %}
    <div class="cv-row">
      <div class="cv-date">{{ s.lang }}</div>
      <div class="cv-role" style="font-weight:normal">{{ s.level }}</div>
    </div>
    {% endfor %}
  </div>

  <!-- Unterschrift -->
  <div style="margin-top:1.5cm">
    <div style="font-size:10.5pt">{{ ort }}, {{ datum }}</div>
    <br><br>
    <div style="font-weight:bold">{{ person.name }}</div>
  </div>
</div>

</body>
</html>
```

---

## Python Builder — كيف تملأ القالب

```python
from jinja2 import Template
from weasyprint import HTML
import json, base64

def build_bewerbung(content_json_path, template_name, photo_path=None):
    # قراءة البيانات
    with open(content_json_path) as f:
        data = json.load(f)

    # قراءة القالب
    with open(f'templates/{template_name}.html') as f:
        tpl = Template(f.read())

    # الصورة كـ base64 (لتضمينها في HTML بدون ملف خارجي)
    photo_b64 = None
    if photo_path:
        with open(photo_path, 'rb') as f:
            photo_b64 = 'data:image/jpeg;base64,' + base64.b64encode(f.read()).decode()

    # ملء القالب
    html = tpl.render(
        person      = {**data['person'], 'photo': photo_b64},
        stelle      = data['stelle'],
        berufserfahrung = data['berufserfahrung'],
        ausbildung  = data['ausbildung'],
        sprachen    = data['sprachen'],
        zertifikate = data['zertifikate'],
        anschreiben_absaetze = data['anschreiben_absaetze'],
        anlagen     = data.get('anlagen', ['Lebenslauf', 'Zeugnisse']),
        persoenliche_daten = {
            'Geburtsdatum': f"{data['person']['birth_date']}, {data['person']['birth_place']}",
            'Adresse':       data['person']['address'],
            'Telefon':       data['person']['phone'],
            'E-Mail':        data['person']['email'],
            'Nationalität':  data['person'].get('nationality',''),
            'Führerschein':  data['person'].get('license',''),
        },
        ort   = 'Musterstadt',
        datum = 'Juni 2026',
    )

    return html

def export_pdf(html, output_path):
    HTML(string=html).write_pdf(output_path)
    print(f'✓ PDF: {output_path}')
```

---

## ATS Minimal Template

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<style>
/* ATS: بدون ألوان، بدون صور، بدون جداول */
body { font-family: Arial, sans-serif; font-size: 11pt; color: #000; margin: 2cm; }
h1 { font-size: 14pt; border-bottom: 1px solid #000; padding-bottom: 4pt; }
h2 { font-size: 11pt; margin-top: 12pt; text-transform: uppercase; }
.row { margin: 4pt 0; }
.date { display: inline-block; width: 4cm; vertical-align: top; }
.content { display: inline-block; width: calc(100% - 4.5cm); vertical-align: top; }
</style>
</head>
<body>
<h1>{{ person.name }}</h1>
<p>{{ person.address }} | {{ person.phone }} | {{ person.email }}</p>
<p>Geburtsdatum: {{ person.birth_date }}, {{ person.birth_place }}</p>
<!-- باقي المحتوى بدون تصميم -->
</body>
</html>
```
