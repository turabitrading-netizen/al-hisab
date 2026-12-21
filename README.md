# Al-Hisab (અલ-હિસાબ)

ઓનલાઈન અને ઓફલાઈન બિલિંગ, GST અને ઉધાર (Credit) લેજર વેબ એપ — GitHub Pages, PWA અને Android APK / WebView માટે તૈયાર.

## લાઈવ લિંક (Live URL)
- GitHub Pages: `https://turabitrading-netizen.github.io/al-hisab/`

## મુખ્ય ફીચર્સ (Key Features)
- **4 ભાષાઓનો સપોર્ટ:** ગુજરાતી (ડિફોલ્ટ), હિન્દી, અંગ્રેજી અને ઉર્દૂ (RTL લેઆઉટ સાથે).
- **બિલની વિગતો:** ગ્રાહકનું નામ, ઓટો-અપડેટ તારીખ, વાર, સમય, વસ્તુઓ (`જથ્થો × કિંમત = ટોટલ`), GST (`0%`, `5%`, `12%`, `18%`, `28%`) અને કુલ ટોટલ.
- **રોકડ અને ઉધાર હિસાબ:** રોકડ (`Cash`) અને ઉધાર (`Udhar`) નોંધ, વન-ક્લિક ઉધાર ચૂકતે અને લેજર સારાંશ.
- **એડિટ મોડ અને ઓડિટ ટ્રેલ:** સેવ થયેલા બિલ કે ઉધાર ચૂકતેમાં સુધારા સાથે સમય/તારીખની નોંધ.
- **માલિકનું નિયંત્રણ (Owner Control):** PIN લોક (ડિફોલ્ટ: `1234`), જે Edit, Settle, Delete, Backup/Export અને Reset ને સુરક્ષિત રાખે છે.
- **બેકઅપ અને શેરિંગ:** JSON બેકઅપ/રીસ્ટોર, CSV (Excel) એક્સપોર્ટ, Print/PDF અને WhatsApp શેર.
- **ઓફલાઈન તૈયારી:** `localStorage` ડેટા સ્ટોરેજ સાથે PWA ફાઈલો (`manifest.json` અને `sw.js`).

## રિપોઝિટરી ફાઈલો (Repository Files)
- `index.html` — મુખ્ય સિંગલ-ફાઈલ બિલિંગ અને લેજર એપ્લિકેશન
- `manifest.json` — PWA મેનિફેસ્ટ (એપ તરીકે ઇન્સ્ટોલ કરવા માટે)
- `sw.js` — Service Worker (ઓફલાઈન કેશ માટે)
- `README.md` — પ્રોજેક્ટ માર્ગદર્શિકા

## સેટઅપ અને ડિપ્લોયમેન્ટ (Setup & Deployment)
1. રિપોઝિટરીના રૂટમાં `index.html`, `manifest.json` અને `sw.js` અપલોડ/કમિટ કરો.
2. **Settings → Pages** ખોલો.
3. **Build and deployment → Branch** માં `main` અને `/(root)` પસંદ કરીને Save કરો.
4. 1–2 મિનિટમાં સાઈટ લાઈવ થઈ જશે.

## મોબાઈલ એપ / APK નોંધ (Mobile App / APK Notes)
- **PWA:** Chrome માં લાઈવ લિંક ખોલીને **Add to Home screen** / **Install app** કરો.
- **APK:** PWABuilder (TWA/APK) અથવા Android WebView wrapper દ્વારા APK બનાવી શકાય.
- **ડેટા સુરક્ષા:** ડેટા ડિવાઈસના `localStorage` માં રહે છે, તેથી APK અપડેટ કે રીઇન્સ્ટોલ પહેલાં નિયમિત **JSON બેકઅપ** લો.
