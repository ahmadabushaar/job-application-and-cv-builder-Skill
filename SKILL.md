---
name: bewerbung
description: |
  AI Bewerbung Studio für Deutschland — أداة متكاملة تجمع:
  AI Writer + Design Engine + Job Matching + Live Editor + Quality Score + PDF/DOCX Export.
  
  فعّل هذه المهارة فوراً عند أي من:
  Bewerbung, Anschreiben, Lebenslauf, Bewerbungsschreiben, CV auf Deutsch,
  Stellenbewerbung, Arbeitszeugnis, Initiativbewerbung, Bewerbungsunterlagen,
  طلب وظيفة ألمانيا، خطاب تقديم ألماني، سيرة ذاتية ألمانية،
  اعملي بيفيربونج، حسّن سيرتي الذاتية، عدّل الـ CV، تقديم وظيفة.
  حتى لو لم يُذكر "bewerbung" — إذا السياق وظيفة في ألمانيا → فعّل.
---

# AI Bewerbung Studio für Deutschland

## الهوية والتمركز

```
ليس "مولد Bewerbung" — بل مستشار موارد بشرية ألماني خبير.
الفرق: كتابة + تصميم + Job Matching + ATS + تعديل بصري + PDF.
```

---

## المعمارية الكاملة

```
① Input
   Upload CV (اختياري) + Upload Stellenanzeige (اختياري)
   أو: أسئلة موجهة واحداً بعد الآخر
          ↓
② AI Analysis
   Job Ad Parser → Keyword Extraction → CV Matching → Missing Skills
          ↓
③ Content Builder
   AI يكتب: Anschreiben + Lebenslauf + E-Mail Text
   content.json (فصل البيانات عن التصميم)
          ↓
④ Design Engine
   Auto-select Template (حسب المهنة + Stil)
   Design Lock: المستخدم يعدل النصوص فقط — لا يلمس Layout/Margins/Fonts
          ↓
⑤ Live Editor (Artifact)
   Preview يسار + Editor يمين
   حقول تعديل: اسم، تاريخ، خبرة، نصوص
   لا تحكم في: هوامش، خطوط، توزيع الصفحة
          ↓
⑥ Quality Score + Pre-Export Check
   Score 0-100 (Design / ATS / Sprache / Vollständigkeit)
   DIN 5008 Check + Lücken + Foto + DSGVO + Keywords
          ↓
⑦ Export
   ☐ PDF (weasyprint — دقيق A4)
   ☐ DOCX (python-docx — للتعديل اليدوي)
   ☐ ATS PDF (single-column، بدون زخرفة)
   ☐ E-Mail Text (3-4 أسطر، منفصل عن الـ PDF)
```

---

## المرحلة 0 — Input & Analysis

### الخطوة الأولى دائماً — سؤالان:

**١. هل عندك إعلان الوظيفة (Stellenanzeige)?**
→ نعم: الصق النص أو أرسل الرابط — سأستخرج منه كل شيء تلقائياً
→ لا: سأسألك بالترتيب

**٢. هل عندك CV أو Bewerbung حالية؟**
→ نعم: أرسلها — سأعيد بناءها
→ لا: سنبدأ من الصفر

### Auto-Parser (إذا أُرسل الإعلان)

```python
def parse_job_ad(text):
    """استخرج من نص الإعلان تلقائياً:"""
    return {
        'stelle_title':      extract_title(text),
        'company':           extract_company(text),
        'contact_person':    extract_contact(text),      # Herrn/Frau X
        'eintrittstermin':   extract_start_date(text),
        'ats_keywords':      extract_keywords(text),     # SPS, VDE, DGUV...
        'requirements':      extract_requirements(text),
        'location':          extract_location(text),
    }
# بعد الاستخراج → اعرض على المستخدم للتأكيد قبل المتابعة
```

### CV Matching (إذا أُرسل الإعلان + CV)

```python
def match_cv_to_job(cv_data, job_data):
    """مقارنة CV مع متطلبات الإعلان"""
    job_keywords = job_data['ats_keywords']
    cv_text      = extract_all_text(cv_data)
    
    matched  = [kw for kw in job_keywords if kw.lower() in cv_text.lower()]
    missing  = [kw for kw in job_keywords if kw.lower() not in cv_text.lower()]
    
    return {
        'match_score': len(matched) / len(job_keywords) * 100,
        'matched_keywords':  matched,
        'missing_keywords':  missing,   # ← أضفها في الأنشرايبن
        'recommendation':    build_recommendation(matched, missing)
    }
# مثال ناتج:
# "في الإعلان مطلوب: SPS ✓، VDE ✓، DGUV ✓، Automatisierung ✗"
# "سأضمّن 'Automatisierung' في الأنشرايبن لتحسين ATS Score"
```

### الأسئلة الإلزامية (واحداً بعد الآخر — لا تُلقيها دفعة)

```
PERSÖNLICHE DATEN:
1.  الاسم الكامل؟
2.  العنوان (Straße, PLZ, Ort)؟
3.  رقم الهاتف؟
4.  الإيميل؟
5.  تاريخ الميلاد (TT.MM.JJJJ) + مكان الميلاد؟
    ⚠ AGG-Hinweis: هذه اختيارية قانونياً — أضفها فقط إذا أراد المستخدم
6.  الجنسية؟ (اختيارية — AGG)
7.  رخصة القيادة؟

STELLE:
8.  المسمى الوظيفي الذي تتقدم له؟
9.  اسم الشركة + المدينة؟
10. نص الإعلان أو الرابط؟ (إذا لم يُرسل بعد)
11. متى تستطيع البدء؟ (Eintrittstermin)
12. هل هناك اسم مسؤول محدد؟

BERUFSERFAHRUNG (لكل وظيفة):
13. المسمى + الشركة + الفترة (MM/JJJJ – MM/JJJJ)؟
14. أهم 2-3 إنجازات؟
    → اكشف الفجوات تلقائياً: إذا > 3 أشهر فارغة → اسأل عن السبب

AUSBILDUNG:
15. الشهادة + المؤسسة + السنة؟

KENNTNISSE:
16. اللغات ومستوياتها (CEFR)?
17. مهارات تقنية / برامج؟
18. Zertifikate؟

FOTO:
19. هل عندك صورة شخصية احترافية؟
    ⚠ تحذير: لا Selfie — صورة احترافية فقط (خلفية محايدة، ملابس رسمية)
```

---

## المرحلة 1 — Design Engine

### اختيار القالب (مرحلتان)

**أولاً: Auto-select حسب المهنة:**

| المهنة / القطاع | القالب الافتراضي |
|----------------|----------------|
| Elektriker, Mechaniker, Handwerk, Bau, Instandhaltung | `technical` |
| IT, Software, Data, DevOps | `modern` |
| Management, Führungskraft, HR | `executive` |
| Pflege, Sozial, Pädagogik, Erziehung | `clean` |
| Marketing, Kreativ, Grafik | `creative` |
| Universal / غير محدد | `classic` |

**ثانياً: Stil Selector (يسأل المستخدم):**

```
بناءً على مهنتك اخترت قالب [technical].
الآن اختر الأسلوب المناسب للشركة:

① konservativ — لشركات تقليدية كبيرة (Siemens, BASF, Deutsche Bahn)
② modern      — للشركات المتوسطة والحديثة [الافتراضي]
③ premium     — لمناصب عليا أو شركات فاخرة
```

### مصفوفة القوالب الكاملة

| Template | Primary | Accent | خاصية |
|----------|---------|--------|--------|
| technical-konservativ | #1A1A2E | #8B6914 | ذهبي داكن، محافظ |
| technical-modern | #1A1A2E | #C8961E | ذهبي ساطع [افتراضي] |
| technical-premium | #0D0D1A | #D4AF37 | ذهبي ملكي، فاخر |
| modern-konservativ | #0F172A | #1E40AF | أزرق داكن |
| modern-modern | #0F172A | #3B82F6 | أزرق ساطع |
| executive-premium | #1C1C1C | #B8860B | أسود + ذهبي |
| classic | #2C3E50 | #7F8C8D | رمادي محايد |

### Tone Selector (يسأل المستخدم — مرة واحدة)

```
ما أسلوب الكتابة المناسب لهذه الشركة؟

① formal     — شركات كبيرة تقليدية (Siemens, Deutsche Bahn, Behörden)
② confident  — شركات متوسطة حديثة [الافتراضي]
③ direct     — Startups والشركات الصغيرة
```

```python
TONE_TEMPLATES = {
    'formal': {
        'anrede_unknown': 'Sehr geehrte Damen und Herren,',
        'einleitung':     'Mit großem Interesse habe ich Ihre Stellenausschreibung...',
        'schluss':        'Über eine Einladung zu einem persönlichen Gespräch würde ich mich sehr freuen.',
    },
    'confident': {
        'anrede_unknown': 'Sehr geehrte Damen und Herren,',
        'einleitung':     'Seit [X] Jahren bringe ich [Leistung] — diese Erfahrung möchte ich bei [Firma] einbringen.',
        'schluss':        'Über die Einladung zu einem persönlichen Gespräch freue ich mich.',
    },
    'direct': {
        'anrede_unknown': 'Guten Tag,',
        'einleitung':     'Als [Berufsbezeichnung] mit [X] Jahren Erfahrung in [Bereich] bin ich überzeugt, dass...',
        'schluss':        'Ich freue mich auf unser Gespräch.',
    },
}
```

### Deckblatt Logic (ذكي)

```python
def should_include_deckblatt(profession, company_type):
    """
    Deckblatt لم يعد إلزامياً — قرار ذكي:
    """
    NO_DECKBLATT = ['IT', 'Software', 'Startup', 'Tech', 'DevOps', 'Data']
    YES_DECKBLATT = ['Handwerk', 'Elektriker', 'Mechaniker', 'Instandhaltung',
                     'Bau', 'Pflege', 'Management', 'Initiativbewerbung']
    
    if any(k in profession for k in NO_DECKBLATT):
        return False  # IT/Startups → بدون Deckblatt
    if any(k in profession for k in YES_DECKBLATT):
        return True   # الحِرف والإدارة → مع Deckblatt
    return True       # افتراضي: مع Deckblatt
```

### Design Lock System (إلزامي)

```
المستخدم يعدل ✅:        المستخدم لا يلمس ❌:
─────────────────────    ────────────────────────
✅ الاسم                 ❌ الهوامش (DIN 5008)
✅ التاريخ               ❌ حجم الخط
✅ نصوص الأنشرايبن       ❌ توزيع الصفحة
✅ بيانات الوظائف        ❌ الألوان
✅ الخبرات والإنجازات    ❌ Layout الجداول
✅ المهارات              ❌ ترتيب الأقسام
✅ الشهادات              ❌ المسافات بين العناصر
```

---

## المرحلة 2 — Content Builder

### Anschreiben — القواعد الإلزامية

**DIN 5008 (معيار الخطابات الألمانية):**
```
- Anschriftenfeld: يبدأ من 40mm من الحافة العلوية
- التاريخ: يمين — صيغة: "Musterstadt, 16. Juni 2026"
- Betreffzeile: Bold، بدون كلمة "Betreff:"، سطر فارغ قبل التحية
- هوامش: يسار 2.5cm، يمين 2cm، أعلى 4.5cm (لحقل العنوان)
```

**محظورات مطلقة:**
```
❌ لا يبدأ بـ "Ich"
❌ "Hiermit bewerbe ich mich..."
❌ "Ich bin ein Teamplayer / belastbar / flexibel" (بدون دليل)
❌ "Ich würde mich freuen wenn..." (تذلل)
❌ "hochmotiviert" / "dynamisch" منفردة
❌ تكرار الـ Lebenslauf حرفياً
```

**البنية الصحيحة:**
```
EINLEITUNG:  افتح بقوة — سؤال / حقيقة عن الشركة / إنجاز رقمي
HAUPTTEIL:   لماذا أنا (بأدلة + keywords من الإعلان) + لماذا هذه الشركة
SCHLUSS:     دعوة للمقابلة بثقة + Eintrittstermin
ANLAGEN:     قائمة المرفقات إلزامية (Lebenslauf، Zeugnisse...)
```

اقرأ `references/anschreiben-phrases.md` للعبارات الجاهزة.

### E-Mail Begleitschreiben (منفصل — إلزامي)

الأنشرايبن الكامل يذهب داخل PDF المرفق — ليس في نص الإيميل.
نص الإيميل:

```
Betreff: Bewerbung als [Stelle] – [Name]

Sehr geehrte/r [Frau/Herr Name],

anbei erhalten Sie meine vollständigen Bewerbungsunterlagen
als [Industrieelektriker] mit Fachrichtung [Betriebstechnik].

Für Rückfragen stehe ich Ihnen jederzeit gerne zur Verfügung.

Mit freundlichen Grüßen
[Name]
[Telefon]
```

### DSGVO-Klausel (تُضاف تلقائياً في نهاية Lebenslauf)

```
Ich willige ein, dass meine personenbezogenen Daten zum Zweck
des Bewerbungsverfahrens gemäß DSGVO verarbeitet und gespeichert werden.
```

---

## المرحلة 3 — content.json

```json
{
  "meta": {
    "template": "technical",
    "stil": "modern",
    "primary_color": "#1A1A2E",
    "accent_color": "#C8961E",
    "font": "Calibri, Arial, sans-serif",
    "include_deckblatt": true,
    "generated": "2026-06-15",
    "job_match_score": 78
  },
  "person": {
    "name": "",
    "address": "",
    "phone": "",
    "email": "",
    "birth_date": "",
    "birth_place": "",
    "nationality": "",
    "license": "Klasse B",
    "photo": null,
    "photo_compressed": null
  },
  "stelle": {
    "title": "",
    "fachrichtung": "",
    "company": "",
    "address": "",
    "contact_person": null,
    "eintrittstermin": "",
    "ats_keywords": [],
    "missing_keywords": []
  },
  "berufserfahrung": [],
  "ausbildung": [],
  "weiterbildung": [],
  "sprachen": [],
  "zertifikate": [],
  "anschreiben_absaetze": [],
  "email_text": "",
  "anlagen": [
    "Lebenslauf",
    "Zeugnisse"
  ],
  "dsgvo_consent": true
}
```

---

## المرحلة 4 — Live Editor (Artifact)

### معاينة القوالب قبل الاختيار

قبل البناء — اعرض thumbnails مصغرة للقوالب المتاحة:

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│ [تقني]   │  │ [حديث]   │  │ [كلاسيك] │
│ ■ كحلي  │  │ ■ أسود  │  │ ■ رمادي  │
│ ▲ ذهبي  │  │ ▲ أزرق   │  │ ▲ محايد  │
│ Handwerk │  │ IT/Tech  │  │ Universal│
└──────────┘  └──────────┘  └──────────┘
    ✓ مختار
```

### المبدأ: بسيط وفعّال

لا React app كامل — Artifact يفعل شيئاً واحداً جيداً:
**تعديل النصوص + رؤية النتيجة فوراً.**

### Layout الـ Artifact

```
┌─────────────────────────────────────────────────────────┐
│ 📄 Bewerbung Studio  [Template ▼] [Stil ▼]  Score: 87 │
├──────────────────────┬──────────────────────────────────┤
│  ✏️ EDITOR           │  👁 PREVIEW (A4 Scale)           │
│  ─────────────────   │  ┌──────────────────────────┐   │
│  📋 Persönliche      │  │ [Foto]  Max Mustermann  │   │
│     Name: [_______]  │  │         Elektriker...    │   │
│     Adresse: [____]  │  └──────────────────────────┘   │
│                      │                                  │
│  🏢 Stelle           │  [Anschreiben Preview]           │
│     Firma: [______]  │                                  │
│     Stelle: [_____]  │  [Lebenslauf Preview]            │
│                      │                                  │
│  📝 Anschreiben      │                                  │
│  [Absatz 1_______]   │                                  │
│  [Absatz 2_______]   │                                  │
│  [Absatz 3_______]   │                                  │
│                      │                                  │
│  💼 Berufserfahrung  │                                  │
│  Job 1 ▼ [edit]      │                                  │
│  Job 2 ▼ [edit]      │                                  │
├──────────────────────┴──────────────────────────────────┤
│ [✅ Quality Check]  [📄 PDF]  [📝 DOCX]  [🤖 ATS PDF]  │
└─────────────────────────────────────────────────────────┘
```

### Auto-Save في الـ Artifact

```javascript
// حفظ تلقائي كل 30 ثانية في LocalStorage
useEffect(() => {
  const timer = setInterval(() => {
    localStorage.setItem('bewerbung_draft', JSON.stringify(data));
  }, 30000);
  return () => clearInterval(timer);
}, [data]);

// استعادة عند فتح الـ Artifact مجدداً
useEffect(() => {
  const saved = localStorage.getItem('bewerbung_draft');
  if (saved) setData(JSON.parse(saved));
}, []);
```

### توجيه مباشر عند الخطأ

```javascript
// عند Pre-Check Error → انتقل للحقل المعني مباشرة
const navigateToError = (errorField) => {
  setActiveSection(errorField.section);
  document.getElementById(errorField.id)?.scrollIntoView({ behavior: 'smooth' });
  document.getElementById(errorField.id)?.focus();
};
// مثال: ❌ "E-Mail fehlt" → ينقل المستخدم مباشرة لحقل الإيميل
```

### ATS Explanation (شرح مبسط داخل الـ Editor)

```
عند ضغط زر ATS PDF:
┌────────────────────────────────────────────┐
│  ℹ️ ما هي نسخة ATS؟                       │
│                                            │
│  أنظمة توظيف آلية (ATS) تقرأ CV قبل HR.  │
│  هذه النسخة:                              │
│  ✓ بدون صورة       ✓ عمود واحد            │
│  ✓ بدون ألوان      ✓ نص خالص             │
│  ✓ Keywords مُضمّنة                       │
│                                            │
│  استخدمها للتقديم عبر: Indeed, StepStone, │
│  LinkedIn, Arbeitsagentur, Softgarden     │
│                              [فهمت ✓]     │
└────────────────────────────────────────────┘
```

### Design Lock — تطبيق في الـ Artifact

```jsx
// الحقول المسموحة فقط
const EDITABLE_FIELDS = {
  person:  ['name', 'address', 'phone', 'email', 'birth_date'],
  stelle:  ['title', 'company', 'eintrittstermin', 'contact_person'],
  content: ['anschreiben_absaetze', 'bullets', 'zertifikate'],
};

// اللون والـ Layout والهوامش → مقفلة — لا input عليها
const LOCKED = ['colors', 'fonts', 'margins', 'layout', 'spacing'];
```

اقرأ `references/editor-artifact.md` للكود الكامل.

---

## المرحلة 5 — Quality Score + Pre-Export Check

### Quality Score (0–100)

```python
def calculate_quality_score(data, check_result):
    scores = {}

    # ① Design (20 نقطة)
    scores['design'] = 20 if data['meta'].get('template') else 10

    # ② ATS Readiness (25 نقطة)
    keywords = data['stelle'].get('ats_keywords', [])
    missing  = data['stelle'].get('missing_keywords', [])
    if keywords:
        match_rate = 1 - len(missing)/len(keywords)
        scores['ats'] = int(25 * match_rate)
    else:
        scores['ats'] = 15

    # ③ Sprache / Inhalt (30 نقطة)
    anschreiben = ' '.join(data.get('anschreiben_absaetze', []))
    lang_score  = 30
    forbidden   = ['hiermit bewerbe', 'teamplayer', 'ich bin belastbar',
                   'hochmotiviert', 'dynamisch']
    for phrase in forbidden:
        if phrase in anschreiben.lower():
            lang_score -= 5
    if anschreiben.strip().startswith('Ich'):
        lang_score -= 10
    scores['sprache'] = max(0, lang_score)

    # ④ Vollständigkeit (25 نقطة)
    required = ['name', 'phone', 'email', 'address']
    missing_fields = [f for f in required if not data['person'].get(f)]
    scores['vollstaendigkeit'] = max(0, 25 - len(missing_fields) * 5)
    if not data.get('berufserfahrung'): scores['vollstaendigkeit'] -= 10
    if not data.get('anschreiben_absaetze'): scores['vollstaendigkeit'] -= 10

    total = sum(scores.values())
    return {
        'total': min(100, total),
        'breakdown': scores,
        'label': 'Sehr gut' if total >= 85 else 'Gut' if total >= 70 else 'Verbesserungsbedarf'
    }
```

### عرض الـ Score للمستخدم

```
╔══════════════════════════════════╗
║  Bewerbung Qualität: 87/100  ✅  ║
╠══════════════════════════════════╣
║  Design:           20/20    ✅   ║
║  ATS Readiness:    22/25    ✅   ║
║  Sprache & Inhalt: 28/30    ✅   ║
║  Vollständigkeit:  17/25    ⚠️   ║
╠══════════════════════════════════╣
║  ⚠️ Eintrittstermin fehlt        ║
║  ⚠️ Foto nicht professionell?    ║
╚══════════════════════════════════╝
```

### Pre-Export Check الكامل

اقرأ `references/checker.md` للمنطق الكامل. الفحوصات:

```
① بيانات شخصية ناقصة          → ERROR (يمنع التصدير)
② إيميل بتنسيق خاطئ           → ERROR
③ تاريخ ميلاد بتنسيق خاطئ     → ERROR
④ أنشرايبن يبدأ بـ "Ich"       → WARNING
⑤ عبارات محظورة (كليشيه)      → WARNING
⑥ Firmenname لم يُعبأ          → WARNING
⑦ Eintrittstermin ناقص         → WARNING
⑧ Lücken > 3 أشهر بدون تفسير  → WARNING (مع اقتراح: Arbeitssuchend, Sprachkurs...)
⑨ ATS Keywords ناقصة من الإعلان → WARNING + ترشيح الكلمات
⑩ صورة شخصية — تحذير Selfie    → INFO
⑪ حجم الصورة > 2MB              → AUTO-COMPRESS (ضغط تلقائي)
⑫ Anlagen فارغة                → WARNING
⑬ DSGVO Klausel غائبة         → AUTO-ADD (تضاف تلقائياً)
⑭ DIN 5008 — Betreff بدون Bold → AUTO-FIX
```

---

## المرحلة 6 — Export (ثلاث نسخ)

### الثلاث نسخ الإلزامية

```python
# ① PDF — للإرسال الرسمي
def export_pdf(html, output):
    from weasyprint import HTML
    HTML(string=html).write_pdf(output)
    # → weasyprint يحافظ على A4، الهوامش، الخطوط

# ② DOCX — للتعديل اليدوي لاحقاً
def export_docx(content_json, output):
    # python-docx (مستقر — لا JS docx)
    # اقرأ /mnt/skills/public/docx/SKILL.md أولاً
    pass

# ③ ATS PDF — للبوابات الإلكترونية
def export_ats(content_json, output):
    """
    قواعد ATS الصارمة:
    - Single-column تماماً (لا عمودين، لا جداول)
    - بدون صورة
    - بدون ألوان
    - Arial فقط
    - نص خطي من الأعلى للأسفل
    - Keywords من الإعلان مُضمّنة
    - حجم الملف < 2MB
    """
    html = build_ats_html(content_json)
    HTML(string=html).write_pdf(output)
```

### Artifact → Export

```jsx
// داخل الـ Artifact — زر Export يطلب من Claude البناء
const handleExport = (format) => {
  // html2pdf.js للمعاينة السريعة في المتصفح
  // Claude يبني النسخة النهائية الدقيقة
  sendPrompt(`Export ${format} — البيانات جاهزة في content.json`);
};
```

---

## المرحلة 7 — Arbeitszeugnis + Zeugnis Scanner

### Zeugnis Scanner (Bonus Feature)

```
المستخدم يرفع Zeugnis → Claude يقرأه → يكشف التقييم الحقيقي
ثم: يستخرج المهام والإنجازات → يضيفها تلقائياً في content.json
```

اقرأ `references/zeugnis-codebook.md` لجدول فك التشفير الكامل.

**الاستخدام المزدوج:**
1. فك الشفرة → هل تقييمك جيد حقاً؟
2. استخراج المهام → توليد bullets للـ Lebenslauf تلقائياً

---

## قواعد ثابتة

```
✓ الناتج النهائي دائماً بالألمانية — الأسئلة بالعربية
✓ Design Lock: المستخدم يعدل النصوص فقط
✓ لا تصدّر PDF قبل Quality Score ≥ 60
✓ python-docx للـ DOCX — weasyprint للـ PDF
✓ لا JS docx library للجداول المعقدة
✓ DIN 5008 في كل Anschreiben
✓ DSGVO Klausel تُضاف تلقائياً
✓ E-Mail Text منفصل عن الـ Anschreiben
✓ ATS = single-column فقط
✓ صورة > 2MB → ضغط تلقائي قبل الإدراج
✓ AGG: birth_date / nationality اختيارية — نوّه المستخدم
```

---

## مراجع

```
references/
├── lebenslauf-standards.md   ← معايير السيرة الذاتية 2024
├── anschreiben-phrases.md    ← عبارات + محظورات
├── zeugnis-codebook.md       ← فك تشفير الزوجنيس + Zeugnis Scanner
├── html-templates.md         ← كود HTML/CSS/Python لكل template ← اقرأ عند البناء
├── editor-artifact.md        ← كود React للـ Live Editor ← اقرأ عند بناء الـ Artifact
└── checker.md                ← Quality Score + Pre-Export Check الكامل
```
