# NetAcad Solver

> <img src="https://emojigraph.org/media/joypixels/flag-czechia_1f1e8-1f1ff.png" width="10" /> [Česky](#česky) | <img src="https://emojigraph.org/media/joypixels/flag-united-states_1f1fa-1f1f8.png" width="10" /> [English](#english)

> 🐛 [Známé problémy](#problemy) | [Known bugs](#knownbugs)

> ❓ [Časté Otázky](#czfaq) | [FAQ](#usfaq)

---

<a name="česky"></a>

## <img src="https://emojigraph.org/media/joypixels/flag-czechia_1f1e8-1f1ff.png" width="20" /> Česky

Skript pro automatické odpovídání na otázky v testech **Cisco NetAcad IT Essentials**. Detekuje aktivní otázku, stáhne správné odpovědi (z cache nebo přes AI) a pak čeká. Podržíš CTRL, přejedeš myší přes možnosti - skript klikne na správné, špatné ignoruje.

### Co to umí

- odpovědi přes AI pokud není uložená otázks (default Groq) (`qwen/qwen3-32b`)
- offline cache s odpověďmi přímo z kurzu (JSON soubory v repozitáři)
- ovládání přes CTRL + hover - víc nenápadný jak předchozí verze
- funguje i na otázkách s obrázky (multimodální LLM)
- MCQ (jedno i více správných) i matching otázky

---

### Instalace

#### 1. Rozšíření do prohlížeče

Nainstaluj **[User JavaScript & CSS](https://chromewebstore.google.com/detail/user-javascript-and-css/nbhcbdghjpllgmfilhnhkllmkecfmpld)** do Chrome a ujisti se, že má povoleno spouštět skripty.
</br><img width="625" alt="image" src="https://github.com/user-attachments/assets/646269bf-9de0-4ad0-97b2-32baea7a7e4f" />

#### 2. Otevři NetAcad

[https://www.netacad.com/](https://www.netacad.com/)

#### 3. Nové pravidlo

Klikni na ikonu rozšíření když jsi na netacad.com → **„New rule for this site"**:
</br><img width="200" alt="image" src="https://github.com/user-attachments/assets/d1ae6a77-7a70-4c48-8689-c38f5064d107" />
</br>
a nastav:

| Nastavení | Hodnota |
|---|---|
| Název | cokoliv (třeba `NetAcad Solver`) |
| URL vzor | `https://www.netacad.com/*` |
| All frames | ✅ zapnuto </br><img width="300" alt="image" src="https://github.com/user-attachments/assets/9c925338-0862-428e-9e8c-5596d3d1779e" /> |

#### 4. Vlož skript

Zkopíruj obsah [`minified.js`](https://github.com/Hajdenko/netacad-solver/blob/main/minified.js) (nebo [`main.js`](https://github.com/Hajdenko/netacad-solver/blob/main/main.js) pokud minifikovaný nefunguje) do sekce JavaScript. Na začátku nastav API klíč:
- Lidi, který znám osobně ten klíč rovnou posílám.

```js
const API_KEY = 'TVŮJ_API_KLÍČ';
```

#### 5. Ulož a obnov stránku

Klikni na **Save** tlačítko: <img width="30" alt="image" src="https://github.com/user-attachments/assets/4fe58c67-e027-4a15-a7fb-f2afb9c729de" /> vpravo nahoře, zavři nastavení a refreshni netacad.com.

---

### Použití

1. Otevři libovolný test na NetAcad.
2. Podrž **CTRL** - skript na pozadí načte správné odpovědi pro aktuální otázku.
3. Přejíždej myší přes možnosti. Na správné klikne, špatné prostě přeskočí.

#### Matching otázky

Funguje ve dvou krocích - nejdřív hover na kategorii (skript ji klikne), pak hover na správnou možnost (skript přiřadí). Opakuj pro každý pár.

---

<a name="problemy"></a>
### 🐛 Známé problémy
Někdy se stává, že to kliká na (skoro) každou odpověď, toto se stává když se špatně přečetla otázka a skočilo to zároveň na AI, tohle úplně jednoduše opravíte když načtete stránku znovu. 

### ⚠️ Disclaimer

Je jen jeden typ otázky, který tento script nezvládá a to jsou multi otázky, kde rozklikneš box a máš tam několik odpovědí, které vybereš.
Jen pro studijní účely. Použití u ostrých zkoušek může porušovat podmínky Cisco NetAcad. Autor neručí za nic, skript nebyl testován autorem.

---
<a name="czfaq"></a>
### ❓ Časté otázky (FAQ)

**Můžu použít Tampermonkey místo User JavaScript & CSS?**
Ano, Tampermonkey funguje také. Rozšíření níže je jen hezčí a jednodušší na vysvětlení, zvlášť když si potřebuješ sám změnit API klíč.

**Funguje to na Firefoxu nebo Edgi?**
User JavaScript & CSS je pouze pro Chrome/Chromium. Na Firefoxu použij Tampermonkey nebo Greasemonkey, skript samotný funguje v obou.

**Funguje to na všech testech a cvičeních?**
Zatím ne. Skript funguje spolehlivě pouze na testech a cvičeních od modulu 10 výše až po závěrečný test. Podpora pro nižší moduly je plánovaná.

**Proč musí být zapnuté „All frames"?**
NetAcad načítá obsah testů uvnitř `<iframe>` elementů (oddělených rámců stránky). Bez tohoto nastavení skript běží jen na hlavní stránce a samotné otázky vůbec nevidí.

**Pozná to NetAcad / můžu být zabanovaný?**
Skript simuluje normální kliknutí myší a nevypadá jinak než ruční ovládání. Žádné reporty o banu nejsou známy, ale nikdo to nemůže 100% zaručit, používáš na vlastní riziko.
Pokud myslíš prozrazení učitelem nebo zkoušejícím — ano, to se může stát při instalaci skriptu, takže buď rychlý a používej na vlastní riziko.

**Funguje to i při ostrém (certifikačním) testu?**
Technicky ano, ale použití u ostrých zkoušek s největší pravděpodobností porušuje podmínky Cisco NetAcad a při odhalení může vést k diskvalifikaci nebo odebrání certifikátu.

**Skript nekliká vůbec nic — co s tím?**
Zkontroluj, že máš v rozšíření zapnuté **All frames** (viz instalace), API klíč je správně vyplněný a stránka byla po uložení skriptu refreshnutá. Pokud je otázka textová a stále nic nefunguje, zkus znovu načíst stránku.

**Musím mít připojení k internetu?**
Pro otázky pokryté cache ne — ty fungují offline. Nové nebo neznámé otázky ale vyžadují připojení pro dotaz na Groq API.

---
</br>
</br>
</br>

---

<a name="english"></a>
## <img src="https://emojigraph.org/media/joypixels/flag-united-states_1f1fa-1f1f8.png" width="20" /> English

A script that automatically answers questions in **Cisco NetAcad IT Essentials** quizzes. It detects the active question, fetches correct answers (from cache or via Groq API), and waits. Hold CTRL, hover over the options - it clicks the correct ones and ignores the rest.

### Features

- AI answers via Groq API (`qwen/qwen3-32b`)
- offline cache with answers from the official Cisco curriculum (JSON files in this repo)
- CTRL + hover control - low-key, natural
- works on image-based questions (multimodal LLM)
- supports MCQ (single and multi-select) and matching questions

---

### Installation

#### 1. Browser extension

Install **[User JavaScript & CSS](https://chromewebstore.google.com/detail/user-javascript-and-css/nbhcbdghjpllgmfilhnhkllmkecfmpld)** in Chrome and make sure it's allowed to run user scripts.
</br><img width="625" alt="image" src="https://github.com/user-attachments/assets/646269bf-9de0-4ad0-97b2-32baea7a7e4f" />

#### 2. Open NetAcad

[https://www.netacad.com/](https://www.netacad.com/)

#### 3. New rule

Click the extension icon while on the website netacad.com → **"New rule for this site"**:
</br><img width="200" alt="image" src="https://github.com/user-attachments/assets/d1ae6a77-7a70-4c48-8689-c38f5064d107" />
</br>
and configure:

| Setting | Value |
|---|---|
| Name | anything (e.g. `NetAcad Solver`) |
| URL pattern | `https://www.netacad.com/*` |
| All frames | ✅ enabled </br><img width="300" alt="image" src="https://github.com/user-attachments/assets/9c925338-0862-428e-9e8c-5596d3d1779e" /> |

#### 4. Paste the script

Copy the contents of [`minified.js`](https://github.com/Hajdenko/netacad-solver/blob/main/minified.js) (or [`main.js`](https://github.com/Hajdenko/netacad-solver/blob/main/main.js) if minified breaks) into the JavaScript section. Set your API key at the top:

```js
const API_KEY = 'YOUR_API_KEY';
```

Free key at [console.groq.com](https://console.groq.com).

#### 5. Save and refresh

Hit **Save**: <img width="30" alt="image" src="https://github.com/user-attachments/assets/4fe58c67-e027-4a15-a7fb-f2afb9c729de" /> top right, close the extension, refresh netacad.com.

---

### Usage

1. Open any quiz on NetAcad.
2. Hold **CTRL** - the script fetches the correct answers for the current question in the background.
3. Hover over the options. It clicks the correct ones and does nothing on wrong ones.

#### Matching questions

Two steps - hover over a category first (script clicks it), then hover over the correct option (script assigns it). Repeat for each pair.

---
<a name="knownbugs"></a>
### 🐛 Known Bugs
Sometimes it clicks on (almost) every answer. This happens when the question is misread, causing it to default to the AI at the same time. You can easily fix this simply by reloading the page.

### ⚠️ Disclaimer

The only question type this script doesn't work for is the multi-answer question type where your goal is to open the answer box and pick from multiple answers.
For study purposes only. Using this during official exams may violate Cisco NetAcad's Terms of Service. Use at your own risk.

---
<a name="usfaq"></a>
### ❓ FAQ

**Can I use Tampermonkey instead?**
Yes, Tampermonkey works fine. The extension below is just prettier and much easier to use and explain, especially when you need to change the API key yourself.

**Does it work on Firefox or Edge?**
User JavaScript & CSS is Chrome/Chromium only. On Firefox, use Tampermonkey or Greasemonkey instead — the script itself runs fine in both.

**Does this work on all exams and practices?**
Not yet — the script works reliably on exams and practices from module 10 onwards up to the final exam. Support for lower modules is planned.

**Why does it need to be running in all frames?**
NetAcad loads quiz content inside `<iframe>` elements — separate frames within the page. Without this setting the script only runs on the main page and can't see the questions at all.

**Will NetAcad detect it / can I get banned?**
The script simulates normal mouse clicks and is indistinguishable from manual input. No bans have been reported, but nothing can be guaranteed — use at your own risk.

**Does it work during the official certification exam?**
Technically yes, but using it during official exams most likely violates Cisco NetAcad's Terms of Service and could result in disqualification or certificate revocation.

**The script isn't clicking anything — what do I do?**
Make sure **All frames** is enabled in the extension (see installation), your API key is filled in correctly, and the page was refreshed after saving the script. If the question is text-based and it's still not working, try reloading the page.

**Do I need an internet connection?**
Not for questions covered by the cache — those work offline. New or unknown questions require a connection to call the Groq API.

---

### Repo structure

```
netacad-solver/
├── answers/          # cached answers from Cisco NetAcad curriculum (JSON)
├── main.js           # readable source
└── minified.js       # minified version for the extension
```

---

### Links

- [NetAcad](https://www.netacad.com/)
- [User JavaScript & CSS](https://chromewebstore.google.com/detail/user-javascript-and-css/nbhcbdghjpllgmfilhnhkllmkecfmpld)
