# Darija Humanizer

A Claude skill that makes Moroccan Darija written by AI sound like a real Moroccan wrote it.

![Before and after](images/before-after.png)

[English](#english) · [الدارجة](#الدارجة)

<a name="english"></a>

## The problem

Ask any AI to write "in Darija" and you usually get Modern Standard Arabic (fos7a) with a few Darija words on top, English sentences translated word for word, Egyptian or Gulf words, and Arabizi spelled like fos7a ("t2khir", "ra2yek"). Moroccans spot it in one line. For a seller or a creator, that line costs trust.

![What it fixes](images/what-it-fixes.png)

## What it does

When Claude writes or edits Darija, the skill makes it:

- replace fos7a words with the words people actually say (فقط → غير، الآن → دابا)
- rebuild translated English phrases ("your skin will thank you") the way a Moroccan would say them
- remove Egyptian, Gulf and Levantine words
- spell Arabizi the way Moroccans type it ("salam khouya", "wakha", "bzaf")
- add the French layer where Moroccans use it (livraison, commande, promo)
- drop AI habits: emoji spam, "أولا / ثانيا", over-polite customer service

It keeps every fact, price and promise, and follows your script: Arabic stays Arabic, Latin stays Latin.

## Example

**Before (AI Darija):**
> Salam a [Smiya], ana kandir l3tidar bzaf 3la t2khir dyal commande dyalek. Kan7lfo lik b l3dar w kan3tiw lik chokran 3la sabrek w tiqtek fina.

**After:**
> Salam khouya, sme7 lina bzaf, la commande dyalk t3ettlat b jouj iyam. Ghadi twslek ghedda wla b3d ghedda inchallah. Choukran 3la sbrek 🙏

![Install](images/install.png)

## Install

**Claude.ai or the Claude desktop app:** download this repo as ZIP, then go to *Settings › Capabilities › Skills › Upload skill* and upload the `darija-humanizer` folder (zipped).

**Claude Code:** copy the `darija-humanizer` folder to `~/.claude/skills/`.

Then write to Claude normally: "Kteb lia caption b darija 3la…" or "Sla7 lia had darija, kayban AI".

## Notes

- Darija changes by city and generation. If you correct a word, Claude keeps your version for the rest of the chat.
- Works for captions, ads, DM and WhatsApp replies, video scripts, product pages and customer service.

---

<a name="الدارجة"></a>

<div dir="rtl">

## الدارجة

**Darija Humanizer** سكيل ديال Claude كتخلي الدارجة اللي كيكتب الذكاء الاصطناعي تبان بحال إلا كتبها مغربي.

### المشكل

ملي كتقول لـ AI "كتب بالدارجة"، كيعطيك فصحى فيها جوج كلمات دارجة، ولا جمل مترجمة من الإنجليزية، ولا كلمات مصرية. المغاربة كيعرفوها من أول سطر، والكليان كيفقد الثقة.

### شنو كتدير

- كتبدل كلمات الفصحى بالكلمات اللي كنقولو (فقط ← غير، الآن ← دابا)
- كتعاود الجمل المترجمة بحال ما كيقولها المغربي
- كتحيد الكلمات المصرية والخليجية
- كتكتب بالحروف اللاتينية بحال ما كنكتبو فالتيليفون
- كتزيد الفرنسية فين كنستعملوها (livraison, commande, promo)

وكتخلي نفس المعلومات والأثمنة، وبنفس الحروف اللي كتبتي بيهم.

### كيفاش تزيدها

نزل هاد الريبو ZIP، ومن بعد سير لـ *Settings ← Capabilities ← Skills ← Upload skill* وطلع الدوسي `darija-humanizer` مزيبي. ومن بعد هضر مع Claude عادي: "كتب ليا كابشن بالدارجة على…"

</div>

---

Made by [Upgradi](https://github.com/getupgradi) · [Instagram](https://instagram.com/getupgradi) · [Telegram](https://t.me/getupgradi) · MIT License
