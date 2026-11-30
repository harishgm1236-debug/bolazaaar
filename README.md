# bolazaaar
# BolBazaar Kirana Voice OS 🎙️

100% Voice-operated Kirana store - Built for Scaler Wispr Flow Hackathon

### Problems Solved via Voice Only
1. Udhaar: "Ramesh ko 350 udhaar likho" / "Alex paid 300"
2. Rush Billing: "Bill 2 milk 1 oil and 2 bread"
3. Stock & Expiry: "Check expiry" / "Order from distributor"
4. UPI Verify: Soundbox verification in Hindi/English
5. Daily Hisab: "Today summary" - speaks profit in Hindi

### Tech Stack
- React Native (Expo)
- expo-av for Real Mic Recording
- Groq Whisper Large V3 for Speech-to-Text (Auto English/Hindi detection)
- expo-speech for Hindi/English replies
- AsyncStorage for offline ledger

### How to Run
npm install
npx expo start -c --tunnel
