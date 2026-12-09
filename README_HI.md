# MoodOn Android wrapper project (V5)

यह Android WebView wrapper है। यह आपके उसी Android फोन पर Termux में चल रहे MoodOn Node.js server को खोलता है।

## जरूरी बात
- यह ZIP Android Studio project source है, तैयार APK नहीं।
- APK चलाने से पहले उसी फोन पर Termux में `cd ~/MoodOn_V3 && npm start` चलना चाहिए।
- ऐप `http://127.0.0.1:3000` खोलता है। Termux server बंद होगा तो ऐप में MoodOn नहीं खुलेगा।
- यह पैकेज आपके पुराने `db.json`, `uploads/` या `.env` को छूता नहीं है।
- इस wrapper में AdMob SDK/विज्ञापन शामिल नहीं हैं। AdMob अलग integration और review के बाद जोड़ा जाएगा।

## APK बनाना (GitHub Actions से)
1. इस ZIP को extract करें।
2. GitHub पर नया खाली repository बनाएं।
3. इस ZIP के अंदर की सभी फाइलें repository में upload करें (ZIP को सीधे repository में न रखें)।
4. Repository के **Actions** tab में `Build MoodOn APK` workflow खोलें।
5. **Run workflow** दबाएं।
6. सफल होने पर workflow run के Artifacts में `MoodOn-debug-APK` डाउनलोड करें।
7. ZIP artifact खोलकर `app-debug.apk` निकालें और अपने Android फोन में install करें।

यह debug APK है, Play Store release APK नहीं। Play Store के लिए अलग release signing, privacy policy, testing और policy checks चाहिए।

## Termux में सर्वर
```bash
cd ~/MoodOn_V3
npm start
```
फिर MoodOn Android ऐप खोलें। ऐप और Termux एक ही फोन पर होने चाहिए।
