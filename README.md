# 🎙️ बोलBazaar (BolBazaar) — 100% Voice-Operated Kirana OS
### *Empowering India’s 12 Million+ Kirana Store Owners to Run Their Entire Shop by Speaking*

> **Built for the Scaler x Wispr Flow Hackathon**  
> **Theme:** *Everyday Access For All*  
> **Core Philosophy:** *Zero Typing. Zero Paper Notebooks. 100% Real Voice Commands in English, Hindi & Hinglish.*

---

## 📖 Table of Contents
1. [Executive Summary](#-executive-summary)
2. [Why Traditional Software Fails Kirana Stores](#-why-traditional-software-fails-kirana-stores)
3. [The 15 Real Kirana Problems & How BolBazaar Solves Every Single One by Voice](#-the-15-real-kirana-problems--how-bolbazaar-solves-every-single-one-by-voice)
   - [Category 1: Money & Credit (Udhaar)](#category-1-money--credit-udhaar)
   - [Category 2: Stock, Expiry & Suppliers](#category-2-stock-expiry--suppliers)
   - [Category 3: Customers, Rush & Competition](#category-3-customers-rush--competition)
   - [Category 4: Daily Workload, Labor & Operations](#category-4-daily-workload-labor--operations)
4. [Complete Technical Architecture & Voice Pipeline](#-complete-technical-architecture--voice-pipeline)
5. [Deep-Dive: How Every Feature in the App Works](#-deep-dive-how-every-feature-in-the-app-works)
6. [Complete Voice Command Cheat Sheet (English, Hindi & Hinglish)](#-complete-voice-command-cheat-sheet-english-hindi--hinglish)
7. [Installation & Setup Guide](#-installation--setup-guide)
8. [Step-by-Step Live Judge Demo Script](#-step-by-step-live-judge-demo-script)

---

## 🌟 Executive Summary

Across India, over **12 million neighborhood Kirana stores** form the backbone of everyday retail. Yet the typical Kirana owner stands for **12 to 15 hours a day, 7 days a week**, juggling customer rush, heavy grain sacks, supplier negotiations, and paper ledgers (*Bahi-Khata*).

Existing digital billing and accounting apps have failed to penetrate Kirana stores for one simple reason: **A shopkeeper whose hands are covered in flour, weighing vegetables, or packing groceries during peak morning rush CANNOT stop to type on a smartphone screen.**

**BolBazaar (बोलBazaar)** solves this by turning any smartphone into a **100% Voice-Operated Kirana Operating System** powered by **Whisper Large V3 (Wispr Flow architecture)** and **Multilingual Text-to-Speech (`en-IN` & `hi-IN`)**. 

The shopkeeper simply **speaks naturally in English, Hindi, or Hinglish**, and BolBazaar automatically:
- Records & settles customer credit (*Udhaar*) and sends WhatsApp payment reminders.
- Generates instant itemized bills during peak-hour rush and calculates real-time net profit margins.
- Tracks low stock, warns about expiring dairy/snacks, and dispatches WhatsApp purchase orders to wholesale distributors.
- Verifies incoming UPI payments aloud like a smart soundbox.
- Tallies the entire day's closing *Hisab* (Cash, UPI, Udhaar, Net Profit) hands-free.

---

## ❌ Why Traditional Software Fails Kirana Stores

| Traditional POS / Khata Apps | BolBazaar Voice OS |
| :--- | :--- |
| Requires searching customer names & typing numbers manually. | **100% Hands-Free:** Speak *"Add 350 credit for David"* or *"Ramesh ko 350 udhaar likho"*. |
| Forces the shopkeeper to look at the screen during rush hour. | **Eyes-Free Audio Feedback:** The app speaks back the bill total and balance in Hindi or English. |
| Only supports rigid English menus or complex forms. | **Auto-Language Detection:** Understands English, Hindi, and Hinglish naturally without switching settings. |
| Requires expensive barcode scanners & desktop hardware. | **Zero Hardware Cost:** Runs on the shopkeeper's existing mobile phone with a Floating Soundbox mode. |

---

## 🛠️ The 15 Real Kirana Problems & How BolBazaar Solves Every Single One by Voice

Below is the complete breakdown of every real-world problem faced by Kirana owners and the exact voice-first solution engineered inside **BolBazaar**.

---

### Category 1: Money & Credit (Udhaar)

#### 1. Unpaid Customer Credit (*Udhaar*)
* **The Problem:** Regular neighbors buy daily essentials on credit (*udhaar*) and delay payments for weeks, leaving the shopkeeper short of working capital to pay wholesale suppliers.
* **How BolBazaar Solves It by Voice:**
  * The moment a neighbor takes goods on credit, the owner speaks:  
    🗣️ *"Add 450 credit for Rahul"* or *"Rahul ko 450 rupaye udhaar likho"*.
  * BolBazaar dynamically extracts the **real customer name (`Rahul`)** and **real amount (`₹450`)**, creates or updates their digital ledger entry, and speaks back:  
    🔊 *"Recorded ₹450 credit for Rahul. Total balance due: ₹450."*
  * **1-Tap / Voice WhatsApp Recovery:** Directly from the Udhaar tab, the owner dispatches an automated, polite WhatsApp payment reminder with the exact pending balance so cash comes back faster without awkward face-to-face arguments.

#### 2. Thin Profit Margins
* **The Problem:** Everyday staples like rice, wheat flour (*atta*), cooking oil, and sugar yield very thin margins (5%–15%). Even minor wastage, unrecorded credit, or bad pricing wipes out the entire day's earnings.
* **How BolBazaar Solves It by Voice:**
  * Every item in BolBazaar's inventory tracks both **Cost Price (`costPrice`)** and **Selling Price (`sellingPrice`)**.
  * Whenever a voice bill is generated (e.g., 🗣️ *"Bill 2 milk and 1 oil"*), BolBazaar doesn't just calculate the customer total—it automatically computes the **exact Net Margin Profit** on that bill and adds it to the day's profit counter.
  * At any time, the owner can ask: 🗣️ *"What is my profit today?"* or *"Aaj ka hisab batao"* and hear their exact net earnings after cost.

#### 3. Manual Accounting Mistakes
* **The Problem:** Writing sales and credit dues hurriedly in paper notebooks (*Bahi-Khata*) during busy hours leads to missed entries, illegible handwriting, addition errors, and forgotten payments.
* **How BolBazaar Solves It by Voice:**
  * Eliminates paper notebooks completely. Every credit given (`credit`) and payment received (`payment`) is timestamped and calculated automatically by the app's math engine.
  * When a customer pays back part of their debt, the owner simply says:  
    🗣️ *"Sharma paid 500 rupees"* or *"Sharma ji ne 500 rupaye jama kiye"*.
  * BolBazaar subtracts ₹500 from Sharma Ji's balance, adds ₹500 to the cash drawer total, logs the transaction history, and announces the exact remaining balance aloud.

#### 4. UPI & Small Change Friction
* **The Problem:** Handling constant small ₹10–₹50 UPI transactions, verifying fake payment screenshots during rush hour, or lacking physical coins/small notes slows down billing and causes losses.
* **How BolBazaar Solves It by Voice:**
  * **Built-in Voice Soundbox Verifier:** The shopkeeper can speak:  
    🗣️ *"Verify UPI 450"* or *"UPI check karo 450 aaya kya"*.
  * BolBazaar acts as an instant digital Soundbox, logging the verified UPI sale into the daily UPI register and announcing aloud in a clear voice:  
    🔊 *"BolBazaar Soundbox: ₹450 received successfully! Verified payment."*
  * For small change shortages, the owner can immediately add the ₹5 or ₹10 difference to the customer's voice Khata in 2 seconds instead of losing the change.

---

### Category 2: Stock, Expiry & Suppliers

#### 5. Sudden Stockouts of Fast-Moving Items
* **The Problem:** Fast-moving daily essentials like milk, bread, eggs, or popular biscuits run out mid-day without warning, causing customers to walk away to a competitor's shop.
* **How BolBazaar Solves It by Voice:**
  * Every inventory item has a built-in `lowStockThreshold`.
  * The shopkeeper simply speaks: 🗣️ *"Check stock"* or *"Stock check karo"*.
  * BolBazaar scans the entire inventory and immediately reads out all items running low:  
    🔊 *"2 items are running low on stock: Milk 500ml, Wheat Flour 5kg."*

#### 6. Expiry & Spoilage Losses
* **The Problem:** Packaged snacks, bread, dairy products, and grains expire on the shelf or get ruined by moisture and pests, resulting in a 100% direct financial loss for the owner.
* **How BolBazaar Solves It by Voice:**
  * BolBazaar tracks `expiryDays` for perishable and packaged goods.
  * When the shopkeeper says: 🗣️ *"Check expiry"* or *"Expiring item dikhao"*, the app highlights items expiring within 48 hours in red and announces aloud:  
    🔊 *"Warning: Milk 500ml, Bread will expire within 2 days. Move them to front shelf."*
  * This allows the owner to sell near-expiry stock at a quick discount before it becomes a total loss.

#### 7. Unreliable Distributor Deliveries
* **The Problem:** Wholesale salesmen miss scheduled visits or deliver incomplete orders, forcing the owner to shut the shop mid-day and travel to the wholesale *mandi* to buy stock.
* **How BolBazaar Solves It by Voice:**
  * The shopkeeper never has to leave the shop or write manual purchase lists. They simply speak:  
    🗣️ *"Order from distributor"* or *"Distributor ko order bhejo"*.
  * BolBazaar automatically gathers all low-stock items, formats a professional itemized purchase order with quantities, and opens **WhatsApp ready to send directly to the wholesale distributor**.

#### 8. Lack of Storage Space & Buried Goods
* **The Problem:** Cramped Kirana shops make it hard to organize goods, causing older stock to get buried behind new cartons and forgotten until it expires.
* **How BolBazaar Solves It by Voice:**
  * Instead of physically digging through cramped storage racks to check what is left or what is expiring first, the owner queries BolBazaar by voice (`"Check stock"` / `"Check expiry"`), turning a chaotic physical godown into a searchable voice database.

---

### Category 3: Customers, Rush & Competition

#### 9. Quick Commerce (10-Minute Apps) & Supermarket Losses
* **The Problem:** Younger and urban shoppers increasingly order on 10-minute delivery apps or buy monthly groceries at discounted supermarkets.
* **How BolBazaar Solves It by Voice:**
  * Gives the neighborhood Kirana store instant digital superpowers. Customers can send their lists on WhatsApp, and the shopkeeper can bill, pack, and dispatch orders with zero delay while still offering what Quick Commerce never can: **trusted neighborhood credit (*Udhaar*)** managed seamlessly via voice.

#### 10. Price Bargaining & Returns
* **The Problem:** Customers frequently demand arbitrary discounts, free carry bags, or ask to return opened items, eating into the shop's thin profit margins.
* **How BolBazaar Solves It by Voice:**
  * Because BolBazaar displays and announces the **exact Cost Price vs. Selling Price margin** on every item (`Cost: ₹210 • Sell: ₹235 • Margin: ₹25`) and speaks the official bill total aloud like a supermarket terminal (🔊 *"Total bill is ₹235"*), customers treat the price as fixed and official rather than negotiable.

#### 11. Peak-Hour Rush & Long Queues
* **The Problem:** Morning (7–10 AM) and evening (6–9 PM) rushes create crowded counters, long queues, billing calculation mistakes, and frustrated customers walking out.
* **How BolBazaar Solves It by Voice:**
  * **3-Second Rush-Hour Voice Billing:** While packing items into a carry bag with both hands, the owner simply speaks the items aloud:  
    🗣️ *"Bill 2 milk, 1 oil and 2 bread"* or *"2 doodh, 1 tel aur 1 atta bill banao"*.
  * BolBazaar parses every item and quantity in real time, multiplies unit prices, displays the itemized invoice on screen, and announces the total aloud to the customer in under a second.

---

### Category 4: Daily Workload, Labor & Operations

#### 12. Exhausting 12–15 Hour Workdays
* **The Problem:** Kirana owners stand for 12 to 15 hours a day, 7 days a week, with almost no rest breaks—and then spend another hour at night tallying paper accounts.
* **How BolBazaar Solves It by Voice:**
  * Eliminates late-night manual accounting completely. At 10 PM, the owner simply says:  
    🗣️ *"Today summary"* or *"Aaj ka hisab batao"*, and their entire day's accounting is already done.

#### 13. Heavy Physical Labor While Managing the Shop
* **The Problem:** Unloading 50kg grain sacks, lifting oil cartons, and restocking high shelves causes severe physical fatigue and makes holding a phone or pen impossible.
* **How BolBazaar Solves It by Voice:**
  * **Floating Soundbox Mode:** BolBazaar includes a dedicated compact overlay mode so the owner can tap and speak commands from across the counter while unloading sacks or restocking shelves without navigating complex screens.

#### 14. Helper Shortages & Untrained Staff
* **The Problem:** Finding trustworthy, affordable shop helpers is difficult, and staff often leave without notice, leaving the owner to manage billing, packing, and stock alone.
* **How BolBazaar Solves It by Voice:**
  * Acts as a **24/7 AI Shop Assistant** that never takes leave. Even if a temporary helper cannot read English or do fast math, they can speak in Hindi/Hinglish to generate accurate bills and check prices.

#### 15. Billing, Closing & Tax Stress
* **The Problem:** Managing daily sales registers, separating Cash vs. UPI collections, and preparing figures for GST/inspections adds heavy paperwork stress on top of shop duties.
* **How BolBazaar Solves It by Voice:**
  * Automatically separates **Cash Sales**, **Verified UPI Sales**, **New Udhaar Given**, **Udhaar Collected Back**, **Total Bills Count**, and **Net Margin Profit** in real time, ready for inspection or tax filing at a single voice command.

---
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. HARDWARE AUDIO CAPTURE (expo-av) │
│ • Captures high-quality .m4a voice audio from device microphone │
│ • Includes Native Keyboard Voice Dictation fallback for zero-API use │
└───────────────────────────────────┬─────────────────────────────────────┘
▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 2. REAL SPEECH-TO-TEXT ENGINE (Groq Whisper Large V3 API) │
│ • Sends recorded audio to whisper-large-v3 │
│ • No hardcoded language flag -> Auto-transcribes English & Hindi │
└───────────────────────────────────┬─────────────────────────────────────┘
▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 3. AUTOMATIC LANGUAGE DETECTOR (detectSpokenLanguage) │
│ • Analyzes transcribed tokens for Hindi/Hinglish linguistic markers │
│ • Dynamically switches engine state between en (English) & hi │
└───────────────────────────────────┬─────────────────────────────────────┘
▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 4. DYNAMIC NLP INTENT & ENTITY PARSER (processRealVoiceCommand) │
│ • Extracts REAL customer names, REAL rupee amounts & REAL quantities │
│ • Classifies into 5 core intents: │
│ [UDHAAR_CREDIT] | [VOICE_BILL] | [STOCK_EXPIRY] | [UPI] | [HISAB] │
└───────────────────────────────────┬─────────────────────────────────────┘
▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 5. OFFLINE-FIRST PERSISTENCE (@react-native-async-storage) │
│ • Updates Khata Ledger, Inventory Stock, and Daily Summary locally │
│ • Ensures zero data loss even when shop internet fluctuates │
└───────────────────────────────────┬─────────────────────────────────────┘
▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 6. MULTILINGUAL VOICE RESPONSE (expo-speech) & WHATSAPP DISPATCH │
│ • Replies in en-IN (if user spoke English) or hi-IN (if Hindi) │
│ • Triggers automated WhatsApp deep-links for Customers & Suppliers │
└─────────────────────────────────────────────────────────────────────────┘

---

## 🔍 Deep-Dive: How Every Feature in the App Works

### 1. Real Hardware Microphone + Whisper Large V3 Integration
- When you tap the pulsing orange **Mic button**, `startRealRecording()` requests hardware audio permissions via `expo-av` and records your speech in high-quality `.m4a` format.
- When you stop recording, `stopRealRecordingAndTranscribe()` packages the audio into `FormData` and sends it to `https://api.groq.com/openai/v1/audio/transcriptions` using the `whisper-large-v3` model.
- Because we do not force a static language parameter, Whisper automatically recognizes whether you spoke in **English**, **Hindi**, or **Hinglish**.

### 2. Zero-Config Native Keyboard Microphone (Instant Fallback)
- Right below the main microphone button is the **Direct Phone Mic Input Box**.
- If a judge or user hasn't entered a Groq API key yet, they can tap this box, press the **Microphone icon on their Android/iOS keyboard** (Google Voice Typing / Apple Dictation), speak any command in English or Hindi, and tap **Send**. It runs through the exact same real NLP engine!

### 3. Dynamic Customer Name & Amount Extraction (No Hardcoded Names)
- Unlike prototype demos that hardcode `"Ramesh"`, BolBazaar's `handleRealUdhaarCommand()` strips out command keywords (`add`, `credit`, `udhaar`, `likho`, `paid`, `jama`, etc.) and dynamically extracts **whatever real customer name and rupee amount you actually spoke**.
- If you say *"Add 650 credit for Michael"*, it creates a new ledger account for **Michael** with **₹650** due.
- If you then say *"Michael paid 250"*, it finds **Michael**, deducts **₹250**, updates his balance to **₹400**, and adds **₹250** to your daily cash drawer.

### 4. Dynamic Quantity & Item Billing Parser
- In `handleRealBillingCommand()`, regex matchers scan your spoken sentence for item names (`milk`/`doodh`, `flour`/`atta`, `oil`/`tel`, `bread`/`pav`, `sugar`/`cheeni`) alongside their spoken quantities (e.g., `"3 milk"`, `"2 kilo atta"`).
- It multiplies the spoken quantity by the store's unit price, calculates the 15% net margin profit, displays the interactive bill card, and speaks the total aloud.

### 5. Bilingual Voice Synthesis (`en-IN` & `hi-IN`)
- `detectSpokenLanguage()` checks the transcript for Hindi/Hinglish markers (`ko`, `ne`, `rupaye`, `udhaar`, `jama`, `banao`, `hisab`, etc.).
- If you speak in English, `speakResponse()` replies in **Indian English (`en-IN`)**.
- If you speak in Hindi or Hinglish, `speakResponse()` replies in **Hindi (`hi-IN`)**.

---

## 🗣️ Complete Voice Command Cheat Sheet (English, Hindi & Hinglish)

You can speak any of these commands (with **any customer name** or **any amount**):

| Task / Problem Solved | Speak in English 🇬🇧 | Speak in Hindi / Hinglish 🇮🇳 |
| :--- | :--- | :--- |
| **Add Udhaar (Credit)** | *"Add 450 credit for David"* | *"David ko 450 rupaye udhaar likho"* |
| **Settle Udhaar (Payment)** | *"David paid 200 rupees"* | *"David ne 200 rupaye jama kiye"* |
| **Rush-Hour Itemized Bill** | *"Bill 2 milk, 1 oil and 2 bread"* | *"2 doodh, 1 tel aur 2 bread bill banao"* |
| **Custom Quick Bill** | *"Make a bill for 350"* | *"350 ka bill banao"* |
| **Check Low Stock** | *"Check stock"* | *"Dukaan ka stock check karo"* |
| **Check Expiring Goods** | *"Check expiry items"* | *"Expiring item dikhao"* |
| **Order from Distributor** | *"Send order to distributor"* | *"Distributor ko order bhejo"* |
| **Verify UPI Soundbox** | *"Verify UPI payment 500"* | *"UPI check karo 500 aaya kya"* |
| **End-of-Day Closing Hisab** | *"Today summary and profit"* | *"Aaj ka hisab batao"* |

---

## 🚀 Installation & Setup Guide

### Prerequisites
- **Node.js** (v18 or newer)
- **Expo Go** app installed on your Android or iOS phone

### Step 1: Clone the Repository
```bash
git clone https://github.com/YOUR-USERNAME/bolbazaar-kirana-voice-os.git
cd bolbazaar-kirana-voice-os

## 🏗️ Complete Technical Architecture & Voice Pipeline

BolBazaar is built with a **100% Real Data Pipeline** (zero hardcoded dummy responses). Every spoken word goes through a 6-stage architecture:
