# Touge Drift 3D — iPhone App ထည့်သွင်းနည်းလမ်းညွှန်

ဒီ folder ထဲမှာ **Touge Drift 3D** ဂိမ်းကို iPhone ပေါ်မှာ App တစ်ခုလို သုံးနိုင်အောင် **နည်းလမ်း ၂ မျိုး** ပြင်ဆင်ပေးထားပါတယ်။

---

## နည်းလမ်း ၁ — iPhone Home Screen App (အလွယ်ဆုံး၊ အခမဲ့၊ Mac မလို)

Mac / Xcode / Apple Developer Account မလိုဘဲ ၁ မိနစ်အတွင်း iPhone ပေါ်မှာ **Fullscreen App Icon နဲ့ Offline ဆော့နိုင်**ပါတယ်:

1. `www/` folder ထဲက ဖိုင်အားလုံးကို အခမဲ့ HTTPS hosting တစ်ခုပေါ် တင်ပါ (ဥပမာ- **Netlify Drop**, **Cloudflare Pages**, **Vercel**, သို့မဟုတ် **GitHub Pages**)။
2. iPhone ရဲ့ **Safari** Browser နဲ့ အဲဒီ HTTPS link ကို ဖွင့်ပါ။
3. အောက်ခြေ **Share (□↑)** ခလုတ်ကို နှိပ်ပြီး **Add to Home Screen** → **Add** နှိပ်ပါ။
4. iPhone Home Screen ပေါ်မှာ **Touge Drift** app icon လေး ပေါ်လာပါမယ်။ ဖွင့်လိုက်တာနဲ့ Browser bar မပါဘဲ Fullscreen App လို ဆော့လို့ရပြီး အင်တာနက်မရှိလည်း offline ပြန်ဖွင့်ဆော့နိုင်ပါတယ် (`sw.js`)။

> **အကြံပြုချက်**: အကောင်းဆုံးမြင်ကွင်းနဲ့ ထိန်းချုပ်ရလွယ်ဖို့ iPhone ကို **အလျားလိုက် (Landscape)** လှည့်ဆော့ပါ။

---

## နည်းလမ်း ၂ — Native `.ipa` / App Store Build (Capacitor + Xcode)

Apple `.ipa` ဖိုင်အစစ်ထုတ်ဖို့က macOS + Xcode လိုအပ်ပါတယ်။ ဒီ project မှာ **Capacitor iOS** config (`capacitor.config.json`, `package.json`, `www/icons/icon-1024.png`) အဆင်သင့် ထည့်ပေးထားပါတယ်။

Mac ပေါ်မှာ (သို့မဟုတ် **Codemagic / GitHub Actions macOS** runner ပေါ်မှာ) အောက်က command တွေ run လိုက်ရုံပါပဲ:

```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```

Xcode ပွင့်လာရင်:
1. **Signing & Capabilities** မှာ ကိုယ့် Apple ID / Team ကို ရွေးပါ။
2. `AppIcon` ထဲမှာ `www/icons/icon-1024.png` ကို ထည့်ပါ။
3. **Supported Interface Orientations** မှာ `Landscape Left` / `Landscape Right` ကို ရွေးထားရင် ပိုမိုက်ပါတယ်။
4. iPhone ကြိုးချိတ်ပြီး **Run (▶)** နှိပ်ရင် iPhone ပေါ် တိုက်ရိုက်သွင်းနိုင်ပြီး Archive လုပ်ပြီး TestFlight / App Store တင်နိုင်ပါတယ်။

---

## ပါဝင်သောဖိုင်များ
- `www/index.html` — iPhone Safe-Area, Touch Controls, Audio Unlock & Full 3D WebGL Game
- `www/manifest.json` — Fullscreen PWA Manifest
- `www/sw.js` — Offline Service Worker
- `www/icons/` — `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-1024.png`
- `capacitor.config.json` & `package.json` — Native iOS Xcode wrapper config
