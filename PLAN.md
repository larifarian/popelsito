# Implementierungsplan: Popelsito & Martha Guevara E-Commerce Website

## 📌 Projekt-Übersicht

**Projekt:** E-Commerce-Website für handgemalte Aquarell-Drucke
**Künstlerin:** Martha Guevara
**Marken:**
- **Popelsito** - Kinderprodukte (Aquarell-Drucke)
- **Martha Guevara** - Kunst für Erwachsene (Phase 2)

**Ziel:** Funktionsfähiger Online-Shop in 4-6 Wochen

---

## 🎯 MVP-Strategie (Phase 1)

### Was ist enthalten:
✅ Produktkatalog mit Bildern und Beschreibungen
✅ Produkt-Detailseiten mit Stories (Storytelling!)
✅ Warenkorb-Funktionalität
✅ Zahlungsabwicklung (Stripe + PayPal)
✅ Nur Deutsch
✅ Nur Popelsito-Marke
✅ Responsives Design
✅ Basis-SEO

### Was kommt später:
⏳ Martha Guevara Marke (Phase 2)
⏳ Spanische Übersetzung (Phase 3)
⏳ Peru/Yape-Zahlungen (Phase 4)
⏳ Erweiterte Features (Kundenkonto, Newsletter, etc.)

---

## 🛠️ Tech-Stack

| Komponente | Technologie | Kosten |
|------------|-------------|--------|
| **Framework** | Next.js 14 (App Router) + TypeScript | Kostenlos |
| **CMS** | Payload CMS | Kostenlos |
| **Datenbank** | SQLite (MVP) → PostgreSQL (später) | €0 → €5/Monat |
| **Zahlungen** | Stripe + PayPal | Nur Transaktionsgebühren |
| **Hosting** | Vercel Free Tier | Kostenlos |
| **Bilder** | Vercel Blob / Supabase Storage | Kostenlos (Free Tier) |
| **E-Mail** | Resend | Kostenlos (3000/Monat) |
| **Domain** | .com / .de | ~€12/Jahr |

### Architektur:
```
Next.js 14 (Vercel)
├── Frontend (Public)
│   ├── Homepage
│   ├── Produktkatalog
│   ├── Produktdetails + Stories
│   ├── Warenkorb
│   └── Checkout
├── Payload CMS (/admin)
│   ├── Produkt-Management
│   ├── Bestellungs-Verwaltung
│   └── Medien-Upload
└── API Routes
    ├── /api/checkout (Stripe/PayPal)
    └── /api/webhooks (Payment confirm)
```

---

## 💰 Kosten-Übersicht

### MVP (Monat 1-3)
| Service | Kosten |
|---------|--------|
| Hosting (Vercel) | €0 |
| Datenbank (SQLite) | €0 |
| Domain (.com) | €1/Monat |
| E-Mail (Resend) | €0 |
| Stripe | €0 fix |
| PayPal | €0 fix |
| **TOTAL** | **~€1/Monat** |

### Transaktionsgebühren (variabel)
- **Stripe:** 1,4% + €0,25 pro Transaktion
- **PayPal:** 2,49% + €0,35 pro Transaktion

**Beispiel:** 10 Bestellungen à €30 = €300 Umsatz
- Stripe-Gebühren: €6,70
- Netto: €293,30
- **Kosten-Ratio: ~2,2%**

### Bei Wachstum (>10.000 Besucher/Monat)
- Vercel Pro: €20/Monat
- PostgreSQL (Supabase): €0-25/Monat
- **Total: €21-46/Monat**

---

## 📅 6-Wochen-Implementierungsplan

### **Woche 1: Projekt-Setup & Grundgerüst**

**Ziel:** Funktionierende Basis-Infrastruktur

**Tag 1-2: Initialisierung**
- [ ] Next.js 14 Projekt erstellen mit TypeScript
- [ ] Payload CMS installieren und konfigurieren
- [ ] SQLite Datenbank einrichten
- [ ] Git Repository initialisieren
- [ ] Basis-Ordnerstruktur erstellen
- [ ] Tailwind CSS konfigurieren
- [ ] Vercel Projekt verbinden

**Tag 3-5: Payload CMS Setup**
- [ ] Products Collection erstellen
  - Felder: title, slug, description, story, price, images, sku, stock
- [ ] Media Collection konfigurieren (Bildupload)
- [ ] Orders Collection erstellen
  - Felder: orderNumber, customer info, items, total, status, paymentProvider
- [ ] Admin-Zugang einrichten
- [ ] Test-Daten hinzufügen (3-5 Beispielprodukte)

**✅ Deliverable:**
- Projekt läuft lokal auf `localhost:3000`
- Payload Admin erreichbar unter `/admin`
- Beispielprodukte im CMS vorhanden

---

### **Woche 2: Frontend - Produktseiten**

**Ziel:** Alle Produktseiten funktional

**Tag 1-2: Design System**
- [ ] Farb-Schema (aus Mockup übernehmen)
  - Pink, Blue, Yellow, Green, Purple
- [ ] Typografie (Quicksand, Caveat)
- [ ] Basis-Komponenten: Button, Card, Container, Heading
- [ ] Layout: Header, Footer, Navigation

**Tag 3-5: Produktseiten**
- [ ] Homepage erstellen
  - Hero-Bereich
  - Featured Products
  - Über Popelsito Sektion
- [ ] Produktliste (`/products`)
  - ProductCard Komponente
  - Grid-Layout
  - Daten von Payload CMS fetchen
- [ ] Produktdetail (`/products/[slug]`)
  - Bildgalerie
  - Beschreibung
  - **Story-Bereich** (Key Feature!)
  - "In den Warenkorb"-Button
  - Preis und Verfügbarkeit
- [ ] Next.js Image Optimization verwenden

**✅ Deliverable:**
- Alle Produktseiten funktional
- Responsive Design (Mobile + Desktop)
- Produktdaten aus CMS geladen

---

### **Woche 3: Warenkorb & Checkout UI**

**Ziel:** Checkout-Flow ohne Zahlungen

**Tag 1-2: Warenkorb**
- [ ] Zustand State Management (Zustand oder React Context)
- [ ] "In den Warenkorb"-Funktionalität
- [ ] Warenkorb-Seite (`/cart`)
  - Liste der Artikel
  - Menge ändern/entfernen
  - Zwischensumme berechnen
  - "Zur Kasse"-Button
- [ ] Warenkorb-Badge im Header
- [ ] LocalStorage für Persistenz

**Tag 3-5: Checkout-Seite**
- [ ] Checkout-Formular
  - Versandadresse
  - E-Mail, Telefon
  - Versandart
- [ ] Formular-Validierung (react-hook-form + zod)
- [ ] Bestellübersicht
- [ ] Versandkosten-Logik (kostenlos ab €50)

**✅ Deliverable:**
- Warenkorb voll funktionsfähig
- Checkout-Formular validiert Eingaben
- Noch keine Zahlungs-Integration

---

### **Woche 4: Zahlungsintegration**

**Ziel:** Funktionierende Zahlungen

**Tag 1-2: Stripe Checkout**
- [ ] Stripe Account erstellen (Test Mode)
- [ ] Stripe SDK installieren
- [ ] API Route: `/api/checkout/stripe`
  - Checkout Session erstellen
  - Weiterleitung zu Stripe Checkout
- [ ] Success/Cancel Pages
- [ ] Bestellung in Payload erstellen

**Tag 3: PayPal Integration**
- [ ] PayPal Developer Account
- [ ] PayPal SDK einbinden
- [ ] PayPal Button auf Checkout-Seite
- [ ] API Route: `/api/checkout/paypal`

**Tag 4-5: Webhooks & Bestätigung**
- [ ] Stripe Webhook (`/api/webhooks/stripe`)
  - Event: `checkout.session.completed`
  - Bestellstatus auf "paid" setzen
  - E-Mail-Versand vorbereiten
- [ ] PayPal Webhook
- [ ] Bestellbestätigungs-Seite (`/order/[orderNumber]`)
- [ ] Testen mit Stripe Test Cards

**✅ Deliverable:**
- Funktionierender Checkout mit Stripe
- PayPal als Alternative
- Bestellungen in Payload gespeichert
- Test-Zahlungen erfolgreich

---

### **Woche 5: Content & Polish**

**Ziel:** Produktions-reife Website

**Tag 1-2: Echte Inhalte**
- [ ] Popelsito Logo einbinden
- [ ] 10-20 echte Produkte hinzufügen
  - Produktbilder hochladen
  - Beschreibungen schreiben
  - Stories verfassen
  - Preise festlegen
- [ ] Über-Uns-Seite
- [ ] Impressum & Datenschutz (wichtig für DE!)

**Tag 3-4: UX-Verbesserungen**
- [ ] Loading States (Skeleton Screens)
- [ ] Error States (404, Fehlerseiten)
- [ ] Toast Notifications ("Zum Warenkorb hinzugefügt")
- [ ] Breadcrumbs Navigation
- [ ] SEO Meta Tags (title, description, OG tags)
- [ ] Sitemap generieren

**Tag 5: Testing**
- [ ] Kompletter Durchlauf: Produkt → Warenkorb → Checkout → Zahlung
- [ ] Mobile Testing
- [ ] Browser Testing (Chrome, Firefox, Safari)
- [ ] Performance Check (Lighthouse)
- [ ] Accessibility Basics

**✅ Deliverable:**
- Website mit echten Produkten
- Professionelles Design
- Getestet und funktionsfähig

---

### **Woche 6: Deployment & Launch**

**Ziel:** Website LIVE! 🚀

**Tag 1-2: Deployment-Vorbereitung**
- [ ] Domain kaufen und DNS konfigurieren
- [ ] Umgebungsvariablen für Production
  - Stripe Live Keys
  - PayPal Live Keys
  - Payload Secret
- [ ] E-Mail-Service einrichten (Resend)
  - Bestellbestätigungs-E-Mail Template
- [ ] Datenbank-Backup-Strategie

**Tag 3: Production Deployment**
- [ ] Vercel Deployment durchführen
- [ ] Custom Domain verbinden
- [ ] SSL/HTTPS verifizieren
- [ ] Stripe Webhooks auf Production-URL
- [ ] PayPal Webhooks auf Production-URL

**Tag 4-5: Launch & Monitoring**
- [ ] Finale Test-Bestellung in Production
- [ ] Error Tracking einrichten (Sentry optional)
- [ ] Analytics einrichten (Vercel Analytics)
- [ ] Dokumentation für Martha
  - Wie man Produkte hinzufügt
  - Wie man Bestellungen verwaltet
- [ ] Soft Launch (Familie/Freunde)
- [ ] Offizieller Launch 🚀

**✅ Deliverable:**
- Website live unter eigener Domain
- Zahlungen funktionieren (echtes Geld)
- Monitoring aktiv
- Bereit für echte Kunden!

---

## 🚀 Post-MVP: Zukünftige Erweiterungen

### Phase 2: Martha Guevara Marke (2-3 Wochen)
- Brands Collection in Payload
- URL-Struktur: `/popelsito/...` und `/martha-guevara/...`
- Brand-spezifisches Styling
- Separate Landing Pages

### Phase 3: Spanische Übersetzung (2-3 Wochen)
- `next-intl` installieren
- Locale-Routing: `/de/*` und `/es/*`
- Payload Localization aktivieren
- UI-Übersetzungen in JSON
- Sprach-Switcher

### Phase 4: Peru-Features (1-2 Wochen)
- `availableInCountries` Feld
- Währungsumrechnung EUR → PEN
- Manueller Yape-Zahlungsflow
- Peru-spezifische Versandoptionen

### Phase 5+: Weitere Features
- Kundenkonto-System
- Produkt-Bewertungen
- Newsletter-Integration
- Rabattcodes
- Blog für Storytelling
- Instagram-Integration
- Automatisierte Yape-Integration

---

## 🧪 Testing & Verifizierung

### Manuelle Tests

**Produkt-Flow:**
1. Payload Admin öffnen (`/admin`)
2. Neues Produkt hinzufügen
3. Produkt erscheint auf `/products`
4. Produktdetail-Seite korrekt

**Checkout-Flow:**
1. Produkt in Warenkorb legen
2. Warenkorb-Badge aktualisiert
3. Checkout-Formular ausfüllen
4. Stripe Checkout öffnet sich
5. Test-Zahlung (Karte: `4242 4242 4242 4242`)
6. Weiterleitung zur Success-Page
7. Bestellung in Payload mit Status "paid"
8. Bestätigungs-E-Mail erhalten

### Lighthouse-Ziele
- Performance: >80 (MVP), >90 (später)
- Accessibility: >90
- Best Practices: >90
- SEO: 100

### Stripe Test Cards
- **Success:** `4242 4242 4242 4242`
- **3D Secure:** `4000 0027 6000 3184`
- **Decline:** `4000 0000 0000 0002`
- **SEPA:** `DE89370400440532013000`

---

## 📂 Projekt-Struktur

```
popelsito/
├── src/
│   ├── app/
│   │   ├── (frontend)/
│   │   │   ├── page.tsx              # Homepage
│   │   │   ├── products/
│   │   │   │   ├── page.tsx          # Produktliste
│   │   │   │   └── [slug]/page.tsx   # Produktdetail
│   │   │   ├── cart/page.tsx         # Warenkorb
│   │   │   └── checkout/page.tsx     # Checkout
│   │   ├── (payload)/
│   │   │   └── admin/[[...segments]]/page.tsx
│   │   └── api/
│   │       ├── checkout/route.ts
│   │       └── webhooks/
│   │           ├── stripe/route.ts
│   │           └── paypal/route.ts
│   ├── components/
│   ├── payload/
│   │   ├── collections/
│   │   │   ├── Products.ts
│   │   │   ├── Orders.ts
│   │   │   └── Media.ts
│   │   └── payload.config.ts
│   └── lib/
├── public/
├── mockup/                           # Design-Mockups
├── .env.local                        # Environment Variables
├── package.json
├── PLAN.md                           # Dieser Plan
└── README.md                         # Projekt-Übersicht
```

---

## 🔐 Environment Variables

```bash
# Payload
PAYLOAD_SECRET=your-secret-key-here
DATABASE_URL=file:./database.db

# Stripe
NEXT_PUBLIC_STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# PayPal
NEXT_PUBLIC_PAYPAL_CLIENT_ID=...
PAYPAL_SECRET=...

# Email
RESEND_API_KEY=re_...

# Site URL
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

---

## ⚠️ Wichtige Entscheidungen

### Warum Next.js?
- ✅ SEO-kritisch für E-Commerce
- ✅ Image Optimization eingebaut
- ✅ TypeScript-Support
- ✅ Vercel Integration (einfachstes Deployment)

### Warum Payload CMS?
- ✅ Kostenlos und Open Source
- ✅ TypeScript-native
- ✅ Gutes Admin-Interface
- ✅ Lokalisierung eingebaut

### Warum Stripe Checkout?
- ✅ Schnellste Integration
- ✅ PCI-Compliance automatisch
- ✅ Alle Zahlungsarten enthalten
- ✅ Mobile-optimiert

### Warum SQLite für MVP?
- ✅ Null Setup
- ✅ Perfekt für <10.000 Besucher/Monat
- ✅ Kostenlos
- ✅ Einfache Migration zu PostgreSQL

---

## ✅ Pre-Launch Checklist

- [ ] Alle Test-Daten gelöscht
- [ ] Echte Produkte vorhanden
- [ ] Impressum & Datenschutz vollständig
- [ ] Stripe auf Live Mode
- [ ] PayPal auf Live Mode
- [ ] Webhooks auf Production-URL
- [ ] E-Mail-Versand funktioniert
- [ ] Domain korrekt verbunden
- [ ] SSL/HTTPS funktioniert
- [ ] Meta Tags für Social Media
- [ ] Favicon vorhanden
- [ ] 404 Seite gestylt
- [ ] Performance optimiert
- [ ] Test-Bestellung in Production

---

## 📊 Success Metrics

### Technisch (Woche 1 nach Launch)
- Uptime >99%
- Lighthouse Performance >80
- Keine kritischen Fehler
- Checkout-Conversion-Rate messbar

### Business (Monat 1 nach Launch)
- X Bestellungen durchgeführt
- Checkout ohne Abbrüche
- Positive Kunden-Feedbacks
- Martha kann selbständig Produkte hinzufügen

---

## 🎯 Zusammenfassung

**Was wir bauen:**
Ein schlanker E-Commerce-Shop für Popelsito-Kinderprodukte mit Storytelling-Fokus.

**Technologie:**
Next.js 14 + Payload CMS + Stripe/PayPal auf Vercel (kostenlos)

**Timeline:**
4-6 Wochen bis zum Launch

**Kosten:**
~€1/Monat + ~2% Transaktionsgebühren

**Erweiterbar:**
Modulare Architektur für schrittweise Erweiterung

---

**Nächster Schritt: Woche 1 starten - Projekt-Setup! 🚀**
