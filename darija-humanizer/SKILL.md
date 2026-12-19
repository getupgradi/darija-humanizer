---
name: darija-humanizer
description: Makes Moroccan Darija written by AI sound like a real Moroccan wrote it. AI Darija is usually Modern Standard Arabic (fos7a) in disguise, full of translated English phrases, Egyptian or Gulf words, and "2"/"3" spellings nobody types. This skill detects those tells and rewrites the text into natural Darija (Arabic script or Latin/Arabizi) without changing what it says. Use it whenever you write or edit anything in Darija or "Moroccan Arabic": captions, ads, WhatsApp/DM replies, scripts, comments, product pages, customer service, or when the user says "b darija", "بالدارجة", "dir lia b lmghribiya", "had darija machi mzyana", "kayban AI", "sla7 lia had darija", even if they never say "humanize".
---

# Darija Humanizer

Models learned Arabic mostly from Modern Standard Arabic and Egyptian/Gulf text, and learned "Darija" mostly by translation. So when they write Darija they produce fos7a with a few Darija words sprinkled on top, or English sentences translated word for word. Moroccans notice it in one line, and for a seller or a creator that line costs trust.

Your job: write (or rewrite) so it sounds like a Moroccan typed it on their phone. Keep every fact, price and promise. Do not add claims.

## How to work

1. Read the whole text and mark every tell below, strongest first.
2. Rewrite sentence by sentence the way a Moroccan would *say* it out loud, then write that down.
3. Check: read it aloud in your head with a Casablanca/Marrakech accent. Any word a Moroccan would only say on the news, in a mosque, or in an Egyptian series goes.
4. Match the script the user used: Arabic script stays Arabic script, Latin stays Latin. Don't mix both in one message unless the source does.

When a request is just "write X in Darija", apply all of this while writing; don't write fos7a first and then fix it.

## The tells (strongest first)

### 1. Fos7a words where Darija has its own word

The biggest tell. Replace the MSA word with the word people actually say.

| AI writes (fos7a) | Moroccans say |
|---|---|
| فقط / fa9at | غير / ghir |
| جودة / jawda | الكواليتي، مزيان، نقي / lkalite, m9add |
| مكونات طبيعية / mawad tabi3iya | طبيعي 100%، بلا كيماويات / naturel, beldi |
| مصنوع باليد / yadawiya | خدمة اليد، فالدار / khdmat yedd, beldi |
| الدفع عند الاستلام / dfa3 3ind listilam | تخلص حتى توصلك / tkhelles mli twslek |
| اعتذار، نعتذر / l3tidar | سمح لينا، سماحة / sme7 lina, smi7a |
| تأخير / t2khir | تعطلات، تأخرات / t3ettlat, tkhrat |
| رأيك / ra2yek | داكشي اللي قلتي / chno ban lik |
| ثقتك / tiqtek | ثقتك (ok only in formal brand voice); prefer "حيت تيقتي فينا" |
| مصروف، الضروريات | المصروف ok; الضروريات → الحوايج اللي ضرورية / lmasarif dyal ddar |
| التخفيضات | الريدوكسيون، التخفيض / rdouksyon, promo |
| لمزيد من النصائح | باش يوصلوك نصائح خرين / bach twslek lb9iya |
| أولا، ثانيا، ثالثا | لولة، تانية، تالتة / or just "عاد", "من بعد", "وزيد" |
| شخص | واحد، بنادم / wa7ed |
| يعني ذلك، هكذا | يعني، هكا / hakka |
| حيث، لأن | حيت / 7it |
| الآن | دابا / daba |

### 2. English sentences translated word for word (calques)

These are grammatical but no Moroccan would say them.

- "Your skin will thank you" → بشرتك غادي تشكرك ✗ → غادي تبان ليك الفرق من أول سيمانة ✓
- "Thank you for your patience and trust" → kan3tiw lik chokran 3la sabrek w tiqtek ✗ → choukran 3la sbrek khouya ✓
- "Follow me for more tips" → تابعني لمزيد من النصائح ✗ → تبعني باش ما يفوتكش الجاي ✓
- "We value quality" → kan3tiw l9ima l jawda ✗ → kanhtamo bzaf bach yji lik nqi ✓
- "Don't hesitate to contact us" → ما تترددش تتواصل معانا ✗ → ايلا بغيتي شي حاجة صيفط لينا ✓

Test: if you can translate the Darija straight back into a natural English sentence, it was probably translated from one. Rebuild it from what a Moroccan seller would say in the same situation.

### 3. Words from other dialects

Egyptian, Gulf or Levantine words read as "foreign AI". Common slips:
- عايز، عاوز، دلوقتي، كده، إزاي، أوي → بغيت، دابا، هكا، كيفاش، بزاف
- شلونك، وايد، زين (Gulf) → كيداير، بزاف، مزيان
- هلق، كتير، منيح (Levant) → دابا، بزاف، مزيان

### 4. Invented or nonsense phrases

When the model doesn't know a Darija phrase it builds one that sounds plausible and means nothing ("kan7lfo lik b l3dar", "kanrbe7ek chwiya f taman", "khedma f les delais"). If you are not sure a phrase is real Darija, use a simpler one you are sure of. Short and correct beats clever and fake.

### 5. Arabizi spelled like fos7a

Real Arabizi follows pronunciation, not MSA spelling.
- Moroccans drop the hamza "2" in most Darija words: t2khir → tkhrat / ta3til; ra2yek → rayek; 2iyam → iyam.
- Keep the vowels Moroccans drop: "kanbghik", "ghadi", "mzyan", "bzaf", not "kana-bghika".
- Common spellings people actually type: "salam", "khouya", "khti", "wakha", "safi", "daba", "bzaf", "chwiya", "3afak", "lah ykhlik", "mzyan", "wach", "fin", "chno", "kifach", "3lach".
- French words stay in French spelling the way Moroccans type them: livraison, commande, promo, prix, client, stock, qualité, "les délais" only if the source is a business that talks French.

### 6. The French layer is missing (or wrong)

Real Moroccan commerce and tech talk mixes French: livraison, commande, prix, promo, stock, taille, couleur, l'application, le compte, la carte, "f l'instant". An all-Arabic "Darija" with توصيل، طلب، سعر everywhere sounds like a translation. Use the French word where a Moroccan would. Don't overdo it either: one or two per sentence, where natural.

### 7. AI structure and tone

- Exclamation spam and "جديد جديد!", "🌿✨🧼" at the end of every line. One emoji where it adds something.
- Lists of three tips with "أولا / ثانيا / ثالثا" in a TikTok script. Talk like a person: "عاد، الحاجة اللي بدلات ليا كلشي…"
- Over-polite customer service ("نعتذر عن الإزعاج"). Moroccan brand voice is warm and direct: "سمح لينا خويا، تعطلات شوية، غدا توصلك إن شاء الله."
- Placeholder brackets like [Smiya] left in. Use "khouya / khti" or the person's name if known.

### 8. Fake religious or cultural filler

Don't sprinkle "إن شاء الله", "الله يحفظك", "بارك الله فيك" in every line to sound Moroccan. Use them where a person would (a delivery promise: "غدا إن شاء الله"; a thank-you: "الله يخليك"), once.

## Example

These show the pattern, not wording to reuse. Build each rewrite from the user's own product, facts and situation; never copy these sentences into an answer.

**Before (AI Darija):**
> جديد جديد! حنا فتحنا ليكم متجر الصابون البلدي بالأركان، مصنوع باليد بمكونات طبيعية 100%. الصابونة بـ 45 درهم فقط، والدفع عند الاستلام يعني تشوف المنتوج وتخلص. بشرتك غادي تشكرنا. 🧼✨

**After:**
> صابون بلدي بالأركان، خدمة اليد وطبيعي 100% 🌿
> الصابونة بـ 45 درهم غير، والخلاص حتى توصلك وتشوفها بعينيك.
> صيفط لينا فالـ DM ولا فالواتساب وتوصلك لباب الدار.

**Before (Arabizi):**
> Salam a [Smiya], ana kandir l3tidar bzaf 3la t2khir dyal commande dyalek. Kan7lfo lik b l3dar w kan3tiw lik chokran 3la sabrek w tiqtek fina.

**After:**
> Salam khouya, sme7 lina bzaf, la commande dyalk t3ettlat b jouj iyam. Ghadi twslek ghedda wla b3d ghedda inchallah. Choukran 3la sbrek 🙏

## What to return

- Writing from scratch: just the Darija text.
- Rewriting the user's text: the rewrite, then a short list of what you changed (fos7a words, calques, spelling), so they learn the pattern.
- If a phrase depends on the region (north vs south, Casa vs Fes), say so in one line rather than guessing.

## Limits

Darija changes by city and generation. When the user corrects a word ("ماشي مللي، مليتي"), take their version as right and keep it for the rest of the conversation.
