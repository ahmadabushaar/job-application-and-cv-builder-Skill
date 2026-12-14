# Pre-Export Checker — المنطق الكامل

## متى يُشغَّل؟

تلقائياً قبل كل تصدير PDF — لا استثناء.
كذلك عند طلب المستخدم مراجعة يدوية.

## Python Implementation

```python
import re
from datetime import datetime

def pre_export_check(data):
    errors   = []
    warnings = []
    info     = []

    p = data.get('person', {})
    s = data.get('stelle', {})
    jobs = data.get('berufserfahrung', [])
    anschreiben = ' '.join(data.get('anschreiben_absaetze', []))

    # ── بيانات شخصية إلزامية ──
    for field, label in [
        ('name',       'Name'),
        ('address',    'Adresse'),
        ('phone',      'Telefonnummer'),
        ('email',      'E-Mail'),
        ('birth_date', 'Geburtsdatum'),
    ]:
        if not p.get(field, '').strip():
            errors.append(f"❌ {label} fehlt")

    # ── تنسيق الإيميل ──
    email = p.get('email', '')
    if email and not re.match(r'^[^@\s]+@[^@\s]+\.[^@\s]+$', email):
        errors.append(f"❌ E-Mail Format ungültig: {email}")

    # ── تنسيق تاريخ الميلاد ──
    bd = p.get('birth_date', '')
    if bd and not re.match(r'^\d{2}\.\d{2}\.\d{4}$', bd):
        errors.append(f"❌ Geburtsdatum Format falsch ({bd}) — erwartet: TT.MM.JJJJ")

    # ── بيانات الشركة ──
    if not s.get('company') or '[' in s.get('company', ''):
        warnings.append("⚠️ Firmenname noch nicht ausgefüllt")
    if not s.get('title'):
        errors.append("❌ Stellenbezeichnung fehlt")
    if not s.get('eintrittstermin'):
        warnings.append("⚠️ Eintrittstermin nicht angegeben")

    # ── الأنشرايبن ──
    if not anschreiben.strip():
        errors.append("❌ Anschreiben ist leer")
    elif anschreiben.strip().startswith("Ich"):
        warnings.append("⚠️ Anschreiben beginnt mit 'Ich' — gegen deutsche Bewerbungsregeln")

    # ── كليشيهات محظورة ──
    verboten = [
        ("hiermit bewerbe ich mich", "❌ Verbotene Phrase: 'Hiermit bewerbe ich mich'"),
        ("ich bin ein teamplayer",   "⚠️ Klischee: 'Teamplayer' — zu generisch"),
        ("ich bin belastbar",        "⚠️ Klischee: 'belastbar' ohne Beweis"),
        ("hochmotiviert",            "⚠️ Klischee: 'hochmotiviert'"),
    ]
    for phrase, msg in verboten:
        if phrase in anschreiben.lower():
            warnings.append(msg)

    # ── تناقض التواريخ ──
    def parse_date(s):
        s = s.strip()
        if s.lower() == 'heute':
            return datetime.now()
        try:
            if '/' in s:
                m, y = s.split('/')
                return datetime(int(y), int(m), 1)
        except:
            return None

    for i in range(len(jobs) - 1):
        bis_curr = parse_date(jobs[i].get('bis', ''))
        von_next = parse_date(jobs[i+1].get('von', ''))
        if bis_curr and von_next and bis_curr < von_next:
            warnings.append(
                f"⚠️ Zeitlücke zwischen Job {i+1} und {i+2} — "
                f"erklären oder anpassen"
            )

    # ── خبرة ناقصة ──
    if not jobs:
        errors.append("❌ Keine Berufserfahrung eingetragen")
    else:
        for i, job in enumerate(jobs):
            if not job.get('bullets'):
                warnings.append(f"⚠️ Job {i+1} ({job.get('title','')}) hat keine Aufgaben/Erfolge")

    # ── ATS Keywords ──
    stelle_title = s.get('title', '').lower()
    stelle_words = stelle_title.split()
    missing_kw = [w for w in stelle_words if w not in anschreiben.lower() and len(w) > 4]
    if missing_kw:
        warnings.append(f"⚠️ ATS: Schlüsselwörter fehlen im Anschreiben: {', '.join(missing_kw)}")

    # ── Sprachen ──
    if not data.get('sprachen'):
        warnings.append("⚠️ Sprachkenntnisse nicht eingetragen")

    # ── Ergebnis ──
    return {
        'errors':   errors,
        'warnings': warnings,
        'info':     info,
        'pass':     len(errors) == 0,
        'score':    max(0, 100 - len(errors)*20 - len(warnings)*5)
    }


def format_check_result(result):
    lines = []
    if result['pass']:
        lines.append(f"✅ Pre-Check bestanden — Score: {result['score']}/100")
    else:
        lines.append(f"❌ Pre-Check fehlgeschlagen — Score: {result['score']}/100")
        lines.append("Bitte folgende Fehler beheben:")

    for e in result['errors']:
        lines.append(f"  {e}")
    if result['warnings']:
        lines.append("\nHinweise:")
        for w in result['warnings']:
            lines.append(f"  {w}")

    return '\n'.join(lines)
```

## قاعدة الاستخدام

```python
# قبل كل export
result = pre_export_check(content_data)
print(format_check_result(result))

if not result['pass']:
    print("\n⛔ Export abgebrochen — bitte Fehler beheben")
else:
    export_pdf(html_content, output_path)
```
