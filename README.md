# The Mountain Bank Welcome Page

GitHub Pages တွင် တိုက်ရိုက်အသုံးပြုနိုင်သော static HTML စာမျက်နှာ ဖြစ်ပါသည်။ External framework သို့မဟုတ် build command မလိုအပ်ပါ။

## GitHub တွင်တင်နည်း

1. GitHub တွင် repository အသစ်တစ်ခု ဖန်တီးပါ။
2. `index.html`, `.nojekyll` နှင့် `README.md` ဖိုင်များကို repository ၏ root folder သို့ upload လုပ်ပါ။
3. **Settings → Pages** သို့သွားပါ။
4. **Build and deployment → Source** တွင် **Deploy from a branch** ကိုရွေးပါ။
5. Branch ကို `main` နှင့် folder ကို `/ (root)` ရွေးပြီး **Save** နှိပ်ပါ။
6. GitHub ပေးသော Pages URL ကိုဖွင့်ပါ။

## မှတ်ချက်

- စာမျက်နှာ၏ font နှင့် mascot image များကို HTML ထဲတွင် embedded လုပ်ထားသောကြောင့် asset ဖိုင်များ သီးခြားတင်ရန် မလိုပါ။
- App, Website, Telegram နှင့် Email လင့်ခ်များကို `index.html` ထဲရှိ JavaScript `L` object မှ ပြင်နိုင်ပါသည်။
- `localStorage` အသုံးပြုထားသောကြောင့် အသုံးပြုသူတစ်ဦးချင်းစီ၏ progress ကို browser ထဲတွင်သာ သိမ်းထားပါသည်။
