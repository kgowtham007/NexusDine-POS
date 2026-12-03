# NEXUS POS — Offline-First White-Label Restaurant Billing & 80mm Thermal POS

> Zero-dependency, 100% offline-first touch POS built to replace expensive recurring-subscription billing software for high-volume South Indian darshinis and quick-service restaurants.

---

## 🚀 Overview & Problem Solved

Traditional POS systems lock restaurants into expensive monthly subscriptions ($50–$200/month), require constant internet connectivity, and often fail during peak hours. **NEXUS POS** eliminates these pain points with a fully offline, browser-based solution that runs on commodity hardware with zero recurring costs.

Built specifically for high-volume quick-service environments, NEXUS POS handles hundreds of daily transactions with sub-second performance, silent thermal printing, and intelligent business logic tailored to South Indian restaurant operations.

---

## 🏗️ Key Engineering & Product Features

### 1. **Sub-Second Silent 80mm Thermal Printing**
- **CSS Print Media Queries:** Precision `@page { size: 80mm auto; margin: 0mm; }` layout for ESC/POS thermal printers
- **Chromium Kiosk Architecture:** Isolated browser profile with `--kiosk-printing` flag for silent, zero-click print execution
- **Print Optimization:** Automatic paper-saving layout, condensed fonts, and smart line breaks for 80mm format

### 2. **Dynamic 3-Tier Channel Pricing**
- **Real-Time Channel Switching:** Instant one-tap toggling between **Dine-In**, **Parcel**, and **Zomato** pricing tiers
- **Live Cart Repricing:** Automatic recalculation of all line items when switching channels mid-transaction
- **Smart Channel Reset:** Auto-revert to Dine-In pricing after settlement to prevent pricing errors on next order
- **Independent Tier Management:** Each channel maintains separate price points (e.g., Idli: ₹35 Dine-In / ₹40 Parcel / ₹45 Zomato)

### 3. **Automated Daily Token Management**
- **Sequential Token Generation:** Automatic token numbering starting from #101 at business opening
- **Midnight Auto-Reset:** Date-based token counter rollover with zero manual intervention
- **PIN-Protected Token Voiding:** Manager-only 4-digit PIN authentication for bill cancellations
- **Sequence Integrity:** Voided tokens maintain sequence continuity without breaking counter logic

### 4. **Role-Based Access Control & Cash Management**
- **Dual-Role Authentication:** Cashier (4-digit PIN) vs. Manager (4-digit PIN) with granular permission control
- **Opening Float Tracking:** Mandatory cash drawer starting balance entry at shift start
- **Live Cash Tally:** Real-time display of expected cash drawer balance vs. physical count
- **Shift Closing Z-Slip:** End-of-day summary report with transaction totals, payment breakdowns, and variance alerts

### 5. **White-Label Admin Engine**
- **Live Menu Editing:** In-app CRUD operations for 126+ menu items across 9 categories (Breakfast, South Indian, North Indian, Beverages, etc.)
- **Bulk Pricing Tools:** One-click percentage-based price adjustments across entire categories or channels
- **Custom Branding:** Restaurant name, logo, GSTIN, address, and footer message customization
- **Data Export:** Daily/weekly/monthly transaction logs exported to CSV for Excel analysis
- **LocalStorage Persistence:** All configurations and transaction history saved browser-side with zero server dependency

---

## 🛠️ Tech Stack & Architecture

**Frontend:**  
- Pure HTML5, CSS3 (Print Media Queries for thermal receipts)  
- Vanilla JavaScript (ES6+ modules, no frameworks)

**Data Persistence:**  
- Browser `localStorage` API (100% offline, no database server required)

**Deployment Runtime:**  
- Windows Edge Chromium / Google Chrome  
- Kiosk Mode: `--kiosk-printing --profile-directory="POSProfile"`

**Hardware Compatibility:**  
- Any Windows PC/tablet with touch support  
- 80mm ESC/POS thermal printer (USB or network-connected)  
- Standard USB barcode scanner (optional)

**Architecture Highlights:**  
- **Zero Network Dependency:** All logic, data, and assets run client-side  
- **Stateful UI Management:** Dynamic DOM manipulation with vanilla JS  
- **Print-First Design:** Receipt layout optimized for thermal printer constraints  
- **Progressive Enhancement:** Touch-optimized UI with keyboard fallback support

---

## 📊 Live Production Impact

**Currently Deployed At:**  
**Sri Sagara Bhavan** — Budigere Cross, Bengaluru, Karnataka

**Daily Operations:**  
- Handles counter billing for 300–500+ daily transactions  
- Zero downtime from internet outages or server failures  
- Sub-3-second checkout time from item selection to printed receipt  
- Used by cashier staff with minimal training requirements

**Business Results:**  
- Eliminated $150/month recurring POS subscription costs  
- Reduced checkout friction with instant thermal printing  
- Zero data loss risk (all transactions persisted locally with daily CSV backups)  
- Customizable for future multi-location deployments

---

## 🎥 Demo & Screenshots

> All screenshots and video below are captured from **live counter operations** at Sri Sagara Bhavan, Bengaluru — real customers, real transactions, real time.

### POS Dashboard
![POS Dashboard](./assets/dashboard.jpg)

### Billing View — Live Cart with Item Selection
![Billing View](./assets/billing-view.jpg)

### Menu Categories Panel
![Menu Categories](./assets/menu-categories.jpg)

### Cart & Checkout Screen
![Cart Checkout](./assets/cart-checkout.jpg)

### 80mm Thermal Receipt Output
![Receipt Sample](./assets/receipt-sample.jpg)

### Live Counter in Action — Real Customers
![Live Counter](./assets/live-counter.jpg)

### 🎬 Live Demo Video — Real-Time POS Workflow
> Full end-to-end demonstration: item selection → 3-tier pricing switch → checkout → silent 80mm thermal print

[▶ Watch Demo: `demo-live.mp4`](./assets/demo-live.mp4)

---

## 📜 Commercial Licensing & Contact

**NEXUS POS** is **proprietary software** with source code maintained in a private repository. The full implementation is **not publicly available** to protect intellectual property and commercial deployment rights.

### Interested in NEXUS POS for Your Restaurant?

If you're a:
- **Restaurant Owner** looking to eliminate POS subscription costs  
- **F&B Chain** seeking white-label billing solutions for multi-location deployment  
- **Hardware Vendor** interested in bundling NEXUS POS with POS terminals

**Get in Touch:**  
📧 Contact: **kgowtham007** via [GitHub Profile](https://github.com/kgowtham007)  
💼 Technical Consultation, Installation, and Custom Feature Development Available

---

## 🧑‍💻 Developer & Maintainer

**Built & Deployed By:** [kgowtham007](https://github.com/kgowtham007)  
**Primary Tech Focus:** Offline-first web applications, browser-based hardware integration, white-label SaaS tools  
**GitHub:** [github.com/kgowtham007](https://github.com/kgowtham007)

---

## ⚖️ License

**Proprietary / All Rights Reserved**  
Source code is not licensed for public use, modification, or redistribution. This repository serves as a **product showcase** for portfolio and business inquiries only.

---

*Last Updated: December 2026*
