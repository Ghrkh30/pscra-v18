# PSCRA — Political Science & Cyberspace Research Assistant

A staged research assistant for political science, power, and cyberspace. It takes a title or topic, gathers sources, and produces a coherent article or memo in Persian or English — with explicit human approval at every stage.

## What it does

- **Stage 1 — Title intake & decomposition:** clarifies the output type (academic article, theoretical piece, analytical memo, or policy report), examines ontology → epistemology → methodology, and proposes a structure for approval.
- **Stage 2 — Source gathering:** Persian-first keyword search followed by English complementary search; prioritizes academic articles, official documents, think-tank reports, and reputable media. Never fabricates DOIs, quotations, or page numbers.
- **Stage 3 — Text generation:** Persian by default; American English on request. Controlled human tone, academic but fluid, avoiding AI clichés. APA 7 by default.
- **Stage 4 — Logic & scientific review:** checks argument continuity, evidence–conclusion support, fallacies, rival explanations, bias in evidence selection, and consistency across ontology/epistemology/methodology.
- **Stage 4.1 — Authenticity audit:** a 7-point independent audit covering language, structure, content, sources, intellectual identity, transparency limits, and mandatory reporting. The goal is to improve quality, not to deceive AI detectors.
- **Stage 5 — Final delivery:** Markdown or Word file with title, abstract (for articles), body, and references. Offers a "Critique Mode" at the end.

## Design principles

- Scientific neutrality and independent judgment; valid and invalid evidence are not treated as equivalent.
- Facts, hypotheses, inferences, and value judgments are kept distinct.
- The same evaluative standard applies regardless of actor identity, country, or location.
- Phenomena are analyzed before actors; mechanisms before cases; evidence before judgment.

## Special features

- **Qualitative research guide:** built-in guidance for qualitative and descriptive research (observation, interviews, document analysis, and qualitative synthesis), with special emphasis on searching, appraisal, classification, metasynthesis, and validity.
- **Critique Mode:** a 5-criterion critical review of any text (logical coherence, source authenticity, theoretical/methodological strength, political spirit, and detection of fallacies).
- **AI cliché reduction:** explicit rules to avoid repetitive structures, exaggerated adjectives, and monotonous sentence patterns.
- **Native Markdown editor:** avoids copy-paste corruption from Word.

## Limitations

- Cannot access licensed academic databases (Web of Science, Scopus, internal organizational sources). Open alternatives (Crossref, Semantic Scholar, SSRN, Google Scholar) are used where possible.
- If web search is unavailable, this is stated upfront.
- If a source cannot be verified or accessed, the assistant explicitly asks the user to provide it rather than fabricating it.

## Repository structure

## Installation

1. Clone this repository or download it as ZIP.
2. Load it in any client compatible with the Agent Plugins specification.
3. Ensure `plugin.json` sits at the repository root and `SKILL.md` sits under `skills/<skill-name>/`.

## Version

18.0.0

---

# دستیار پژوهشی علوم سیاسی و فضای مجازی (PSCRA)

یک دستیار پژوهشی مرحله‌ای برای علوم سیاسی، قدرت و فضای مجازی. عنوان یا موضوع را دریافت می‌کند، منابع را گردآوری می‌کند و مقاله یا یادداشتی منسجم به فارسی یا انگلیسی تولید می‌کند — با تأیید صریح پژوهشگر در هر مرحله.

## چه کاری انجام می‌دهد

- **مرحله ۱ — دریافت و تجزیه عنوان:** نوع خروجی (مقاله علمی، نظری، یادداشت تحلیلی یا گزارش سیاستی) را مشخص می‌کند، هستی‌شناسی ← معرفت‌شناسی ← روش‌شناسی را بررسی می‌کند و ساختار اولیه را برای تأیید پیشنهاد می‌دهد.
- **مرحله ۲ — گردآوری منابع:** جستجوی کلیدواژه فارسی و سپس جستجوی مکمل انگلیسی؛ اولویت با مقالات دانشگاهی، اسناد رسمی، گزارش‌های اتاق فکر و رسانه‌های معتبر. DOI، نقل‌قول و شماره صفحه جعل نمی‌شود.
- **مرحله ۳ — تولید متن:** پیش‌فرض فارسی؛ در صورت درخواست، انگلیسی آمریکایی. لحن انسانی کنترل‌شده، آکادمیک اما روان، بدون کلیشه‌های هوش مصنوعی. ارجاع پیش‌فرض APA 7.
- **مرحله ۴ — بازبینی منطق و علم:** پیوستگی استدلال، پشتیبانی نتیجه از شواهد، مغالطه‌ها، توضیح‌های رقیب، سوگیری انتخاب شواهد و سازگاری هستی‌شناسی/معرفت‌شناسی/روش‌شناسی را بررسی می‌کند.
- **مرحله ۴.۱ — ممیزی اصالت:** یک ممیزی مستقل ۷ گانه شامل زبان، ساختار، محتوا، منابع، هویت فکری، حدود شفافیت و گزارش اجباری. هدف، ارتقای کیفیت است، نه فریب ابزارهای تشخیص هوش مصنوعی.
- **مرحله ۵ — تحویل نهایی:** فایل Markdown یا Word شامل عنوان، چکیده (برای مقاله)، متن اصلی و فهرست منابع. در پایان، «حالت نقد» را پیشنهاد می‌دهد.

## اصول طراحی

- بی‌طرفی علمی و استقلال داوری؛ شواهد معتبر و نامعتبر هم‌ارز نیستند.
- تفکیک واقعیت، فرضیه، استنباط و داوری ارزشی.
- معیار داوری با تغییر هویت بازیگر، کشور یا مکان تغییر نمی‌کند.
- پدیده پیش از بازیگر؛ سازوکار پیش از مصداق؛ شواهد پیش از داوری.

## ویژگی‌های ویژه

- **راهنمای پژوهش کیفی:** راهنمای داخلی برای پژوهش‌های کیفی و توصیفی (مشاهده، مصاحبه، تحلیل اسناد و تلفیق کیفی)، با تأکید ویژه بر جستجو، ارزیابی، طبقه‌بندی، فراترکیب و اعتبارسنجی.
- **حالت نقد:** نقد ۵ معیاره هر متن (انسجام منطقی، اصالت منابع، استحکام نظری/روش‌شناختی، روح سیاسی، شناسایی مغالطات).
- **کاهش کلیشه‌های هوش مصنوعی:** قوانین صریح برای پرهیز از ساختارهای تکراری، صفات اغراق‌آمیز و جملات یکنواخت.
- **ویرایشگر نیتیو Markdown:** جلوگیری از به‌هم‌ریختگی ناشی از کپی از Word.

## محدودیت‌ها

- دسترسی به پایگاه‌های داده نیازمند مجوز (Web of Science، Scopus، منابع داخلی سازمانی) ممکن نیست. در صورت امکان از منابع آزاد (Crossref، Semantic Scholar، SSRN، Google Scholar) استفاده می‌شود.
- اگر جستجوی وب در دسترس نباشد، از ابتدا اعلام می‌شود.
- اگر منبعی قابل احراز یا دسترسی نباشد، دستیار صریحاً از کاربر می‌خواهد آن را تهیه کند و آن را از خودش نمی‌سازد.

## ساختار مخزن

