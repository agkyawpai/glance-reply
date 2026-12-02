# glance-reply

Claude Code ရဲ့ reply တွေကို တစ်ချက်ကြည့်ရုံနဲ့ နားလည်အောင် လုပ်ပေးတဲ့ plugin ပါ။

[English](README.md) | **မြန်မာ**

## status-reply

ဒီ plugin ကို install လုပ်ထားရင် Claude က reply တိုင်းကို အများဆုံး အပိုင်း ၆ ပိုင်းနဲ့ ပြန်ဖြေပါမယ်။ **[key point]** နဲ့ **[what i have to do]** ကတော့ အမြဲပါပါမယ်။ ကျန်တဲ့ အပိုင်းတွေက ပြောစရာရှိမှပဲ ပါပါမယ်။ "status" လို့ သီးသန့် မေးစရာ မလိုပါဘူး။

- **[key point]** — အရေးအကြီးဆုံး အချက်ကို စာကြောင်းတစ်ကြောင်းတည်းနဲ့ ပြောတာ
- **[waiting]** — လုပ်နေဆဲ ဒါမှမဟုတ် တစ်ခုခုကို စောင့်နေရတဲ့ အလုပ်တွေ
- **[finished]** — ပြီးခဲ့တဲ့ reply နောက်ပိုင်း ပြီးသွားတဲ့ အလုပ်တွေ
- **[what i have to do]** — ကိုယ်တိုင် လုပ်ရမယ့် အလုပ်တွေ
- **[next steps]** — Claude ဆက်လုပ်မယ့် အလုပ်တွေ
- **[what to tell team]** — team ကို copy ကူးပြီး ပို့လို့ရတဲ့ စာ

မြန်မာလို မေးရင် ခေါင်းစဉ်တွေလည်း မြန်မာလို ဖြစ်ပါမယ်: **[အဓိကအချက်]**, **[စောင့်နေတုန်း]**, **[ပြီးသွားတဲ့ဟာတွေ]**, **[ကိုယ့်တိုင် လုပ်ရမယ့်ဟာတွေ]**, **[နောက်ထပ်လုပ်ဖို့]**, **[team ကို share ရမယ့်ဟာတွေ]**။

**ဘာသာစကား:** အခုလောလောဆယ် English နဲ့ မြန်မာ ပဲ ရပါသေးတယ်။ တခြားဘာသာနဲ့ မေးရင် ခေါင်းစဉ်တွေက English နဲ့ ပဲ လာပါမယ်။

Claude က တစ်ခုခုကို ခန့်မှန်းပြီး လုပ်ခဲ့ရင် ဒါမှမဟုတ် ပြဿနာကို ရှောင်ပြီး လုပ်ခဲ့ရင် အဲဒါကို သီးသန့် စာကြောင်းနဲ့ ("Assumed: …" / "Workaround: …") အမြဲ ပြောပါမယ်။ Reply တိုလို့ ဖုံးမထားပါဘူး။

အပိုင်းတစ်ပိုင်းမှာ bullet ၅ ခုထက် မပိုပါဘူး။ ဒါကြောင့် reply တစ်ခုကို စက္ကန့် ၃၀ အတွင်း ဖတ်လို့ ပြီးပါတယ်။ စာရှည်ရှည် ဖတ်ရခက်တဲ့သူတွေ (ဥပမာ ADHD ရှိတဲ့သူတွေ) အတွက် ရည်ရွယ်ပြီး ရေးထားတာပါ။ ဒါပေမဲ့ အရေးကြီးတာ ဘာမှ မကျန်ခဲ့ပါဘူး။ အသေးစိတ်တွေကိုတော့ link တွေ၊ PR တွေထဲမှာ ထားပါတယ်။

### အရင်နဲ့ အခု

အရင် (ပုံမှန် reply):

> Build fail နေတာကို စစ်ကြည့်ပါတယ်။ Date helper က local timezone ကို သုံးနေလို့ test တွေ fail နေတာ ဖြစ်ပါတယ်။ UTC ကို သုံးအောင် ပြင်ပြီး အကုန် ပြန် run ကြည့်ပါတယ်။ Test 412 ခုလုံး pass ပါပြီ၊ fix ကိုလည်း branch ပေါ် push လုပ်ပြီးပါပြီ။ README မှာ install command အဟောင်း ကျန်နေသေးတာ တွေ့လို့ ပြင်သင့်ပါတယ်။ Team က ဒီ build ကို စောင့်နေကြတာဆိုတော့ build ပြန်ကောင်းပြီလို့ ပြောပေးသင့်ပါတယ်။ နောက်တစ်ခုအနေနဲ့ login page နှေးနေတာကို ကြည့်ဖို့ စီစဉ်ထားပါတယ်။

အခု (status-reply နဲ့):

> **[အဓိကအချက်]**
> **Build ပြန်ကောင်းသွားပြီ၊ team merge လုပ်လို့ရပြီ။**
>
> **[ပြီးသွားတဲ့ဟာတွေ]**
> - Fail နေတဲ့ test တွေ ပြင်ပြီးပြီ: date helper က UTC သုံးတယ် (412 ခု pass)။
>
> **[ကိုယ့်တိုင် လုပ်ရမယ့်ဟာတွေ]**
> - README ထဲက install command အဟောင်းကို **ပြင်ပါ**။
>
> **[နောက်ထပ်လုပ်ဖို့]**
> - Login page နှေးနေတာကို ကြည့်မယ်။
>
> **[team ကို share ရမယ့်ဟာတွေ]**
> - "Build ပြန်ကောင်းပြီ၊ ဆက်လုပ်လို့ရပြီ။"

### Install လုပ်နည်း

Claude Code ထဲမှာ:

```
/plugin marketplace add agkyawpai/glance-reply
/plugin install status-reply@glance-reply
```

အခု session မှာတင် သုံးချင်ရင် `/reload-plugins` ကို run ပြီး `/status-reply:status-reply` ကို တစ်ခါ ရိုက်လိုက်ပါ။ Session အသစ် စရင် (ဒါမှမဟုတ် `/clear` လုပ်ရင်) အလိုအလျောက် အလုပ်လုပ်ပါမယ်။ အဲဒီနောက်ပိုင်း reply တိုင်း ဒီ format နဲ့ လာပါမယ်။

### Update လုပ်နည်း

```
/plugin marketplace update glance-reply
```

### ပိတ်ချင်ရင် / ဖြုတ်ချင်ရင်

```
/plugin disable status-reply@glance-reply     # ခဏပိတ်မယ် (install လုပ်ထားတာ မဖြုတ်ဘူး)
/plugin enable status-reply@glance-reply      # ပြန်ဖွင့်မယ်
/plugin uninstall status-reply@glance-reply   # လုံးဝ ဖြုတ်မယ်
```

### နာမည်အဟောင်း (claude-skills / team-skills) ကနေ ပြောင်းမယ်ဆိုရင်

```
/plugin uninstall status-reply@team-skills
/plugin marketplace remove team-skills
/plugin marketplace add agkyawpai/glance-reply
/plugin install status-reply@glance-reply
```

### Privacy

ဒီ plugin မှာ စာသားပဲ ပါပါတယ်။ Skill file တစ်ခုနဲ့ session စတိုင်း local Markdown file (`hooks/reply-format.md`) ကို ပြပေးတဲ့ hook တစ်ခုပဲ ရှိပါတယ်။ Internet ကို ဘာမှ မပို့ပါဘူး၊ data လည်း ဘာမှ မစုပါဘူး။

### License

MIT ဖြစ်လို့ အခမဲ့ သုံးလို့၊ ပြင်လို့၊ မျှဝေလို့ ရပါတယ်။ [LICENSE](LICENSE) နဲ့ [CHANGELOG](CHANGELOG.md) ကို ကြည့်ပါ။
