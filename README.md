# LAB 47 — مختبر هندسة تحلية المياه والأغشية | Desalination & Membrane Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

- **المعاينة | Preview:** https://murtaza-omr.github.io/lab-desalination-membrane/
- **المستودع | Repository:** https://github.com/Murtaza-omr/lab-desalination-membrane
- **المنصة الموحدة | Unified platform:** https://murtaza-omr.github.io/murtaza-engineering-labs/
- **منصة المطور مرتضى | Mortada Platform:** https://murtaza-omr.github.io/

> ⚠ نماذج تعليمية مبسّطة/تقريبية موسومة بحدود موثقة — ليست تصميم محطة تحلية ولا تقييم سلامة ولا مطابقة كود/تصريح ولا بديل مهندس مرخّص. TDS يعامل كمكافئ NaCl فقط.
> ⚠ Educational simplified/approximate models, labelled with documented limits — not desalination plant design, safety assessment, code/permit compliance, or a substitute for a licensed engineer. TDS is treated as NaCl-equivalent only.

## ما هذا المختبر؟ | What is this lab?

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) بلوحة تحكم حية من 18 مؤشراً محسوباً فعلياً من مدخلاتك، ومنحنى تدفق RO مقابل الاسترجاع، وسجل أحداث حقيقي، وصابونة AI تجيب محلياً عن المشروع والبيانات الحية والأسئلة العامة عبر خدمة صابونة:

1. **تناضح عكسي RO** — ضغط تناضحي فان هوف تقريبي موسوم (مكافئ NaCl، φ مدخل)، Cp من رفض ملحوظ تقريبي، Cb موازنة كتلة (دقيقة فقط ضمن تلك التقريبات)، متوسط لوغاريتمي Cfb، NDP، تدفق Jw=A·NDP، مساحة وعناصر، قدرة مضخة واسترداد ERD وSEC صافي، حد ثرموديناميكي مثالي تقريبي وأقصى استرجاع تناضحي تقريبي.
2. **استقطاب تركيز مقترن (film theory)** — (Cw−Cp)/(Cfb−Cp)=exp(Jw/k) مع Cp=B·Cw/(Jw+B) تحليلياً بJw وCfb الحيين من قسم ١، تركيز جدار ورفض ذاتي/ملحوظ، مع تحذير CP عالٍ وفيض exp.
3. **تلوث أغشية (مقاومات متسلسلة)** — تدفق مع/بدون تلوث عند NDP الحي، نسبة انخفاض، NDP لازم لثبات تدفق هدف وضغط تغذية هيدروليكي تقريبي (=NDP اللازم+πfb−πp+ΔP/2)، استرجاع تنظيف، وزمن حتى حد NDP اللازم (نفس الأساس) بنمو Rf خطي موسوم.
4. **NF/UF/MF** — تدفق هاغن–بوازوي بمسام أسطوانية موسوم، نفاذية، رفض لوجستي تجريبي موسوم مقابل MW/MWCO، وتصنيف عملية تقريبي من قطر المسام.
5. **تحلية كهربائية ED** — إزالة ملح وتيار فاراداي بمكافئ NaCl، قدرة وSEC، وتيار حدّي تقريبي موسوم بالمتوسط المخفف وبالمخرج بتركيز المنتج (التحذيرات على أساس المخرج المحافظ).
6. **تحلية حرارية MED مبسّطة موسومة** — بخار ≈1000/GOR، طاقة حرارية نوعية، ΔT/مرحلة، ومساحة تقريبية جداً. ليست تصميم MSF/MED.
7. **محلول ملحي مركز وتصريف** — عامل تركيز، خلط تخفيف بموازنة كتلة (دقيقة فقط ضمن تقريبات قسم ١)، وملح مصروف t/day من Qb وCb الحيين.
8. **CSV تدفق/TMP صارم** — عنوان بالضبط `time_h,flux_lmh` أو `time_h,tmp_bar`؛ رفض كامل بلا تطبيع صامت لكلٍّ من: عنوان خاطئ/فارغ، NaN/Infinity/نص غير رقمي، قيمة صفر أو سالبة، فيض عددي (مثل 1e999) أو انهيار لصفر بمانتيسا غير صفرية (1e-999؛ أما 0e999 فصفر بالضبط)، زمن سالب أو >10⁶ h، قيمة فوق الحد (تدفق >10⁶ LMH أو TMP >1000 bar)، زمن مكرر أو غير متزايد، خلايا زائدة أو ناقصة، أي اقتباس، أقل من 3 صفوف، أكثر من 10000 صف، ونص ملصق/ملف أكبر من 5 MB؛ ملاءمة J=J0·exp(−kt) أو TMP=TMP0·exp(+kt) مع نصف عمر/تضاعف وRMSE وR²، وعيّنة اصطناعية موسومة يبقى وسمها عند إعادة تحليل نص مطابق لها.
9. **تصدير CSV/JSON** فعلي للنتائج الحالية مع وحدة ومصدر لكل قيمة وحقل `valid` (CSV معقّم ضد حقن الصيغ). `valid=true` يعني فقط أن المدخلات اجتازت التحقق من النطاقات وأن النتائج منتهية — لا يعني أن التركيبة واقعية فيزيائياً أو صالحة كتصميم؛ راجع حقل `warnings` المصدّر الذي يجمع كل التحذيرات المرئية.

An interactive bilingual university lab (Arabic RTL / English LTR) with a live dashboard of 18 indicators actually computed from your inputs, an RO flux-vs-recovery curve, a real event log, and Sabouna AI answering locally about the project and live data, with general questions via the Sabouna service: (1) RO with labelled van't Hoff osmotic pressure (NaCl-equivalent, φ input), approximate observed-rejection Cp, mass-balance Cb (exact only within those approximations), log-mean Cfb, NDP, Jw=A·NDP, area/elements, pump/ERD power and net SEC, approximate ideal thermodynamic minimum and max osmotic recovery; (2) coupled film-theory concentration polarization (Cw−Cp)/(Cfb−Cp)=exp(Jw/k) with Cp=B·Cw/(Jw+B) solved analytically from live section-1 Jw/Cfb, wall concentration, high-CP and exp-overflow warnings; (3) series-resistance fouling flux/decline, required NDP for target flux plus approximate hydraulic feed pressure, cleaning recovery, time to the required-NDP limit (same basis) under labelled linear Rf growth; (4) labelled Hagen–Poiseuille cylindrical-pore NF/UF/MF flux, empirical logistic MW/MWCO rejection, approximate process class by pore diameter; (5) NaCl-equivalent ED Faraday current/power/SEC and labelled approximate limiting current at mean diluate and at the outlet/product concentration (warnings on the conservative outlet basis); (6) labelled simplified MED steam ≈1000/GOR, thermal energy, ΔT/stage, very approximate area — not MSF/MED design; (7) brine concentration factor, dilution mixing by mass balance (exact only within section-1 approximations), salt discharge t/day; (8) strict `time_h,flux_lmh` / `time_h,tmp_bar` CSV with full rejection and no silent normalization (wrong/empty header, NaN/Infinity/text, zero/negative value, overflow or mantissa-nonzero underflow — 0e999 is exactly zero — negative or >10⁶ h time, value above cap, duplicate/non-increasing time, extra/missing cells, any quoting, <3 rows, >10,000 rows, >5 MB pasted text/file), exponential fit with half-life/doubling, RMSE and R², labelled synthetic sample whose tag persists on re-analyzing identical text; (9) real CSV/JSON export with unit, source and `valid` per value — `valid=true` only means inputs passed range validation and results are finite, not that the combination is physically realistic or design-valid; see exported `warnings` collecting every visible warning.

## طريقة الاستخدام خطوة بخطوة | Step-by-step usage

### بالعربي
1. افتح رابط المعاينة — لوحة التحكم الحية (18 مؤشراً) ومنحنى Jw مقابل الاسترجاع في الأعلى ويتحدثان مع كل تغيير.
2. القسم ١: عدّل TDS التغذية والاسترجاع وضغط التغذية والنفاذية A والرفض وكفاءات المضخة/ERD — راقب π وNDP وJw والمساحة وSEC؛ إن صار NDP≤0 تختفي Jw/المساحة (—) مع تحذير، بلا مساحة سالبة.
3. القسم ٢: عدّل k وB — راقب معامل CP وتركيز الجدار وCp الضمني مقارنة بقسم ١.
4. القسم ٣: عدّل Rm وRf والتدفق الهدف وكفاءة التنظيف ونمو Rf — راقب الانخفاض وNDP اللازم وضغط التغذية التقريبي والزمن حتى حد NDP اللازم.
5. القسم ٤: عدّل نصف قطر المسام والمسامية والسماكة وMW/MWCO — راقب التدفق التقريبي والرفض اللوجستي وتصنيف العملية.
6. القسم ٥: عدّل تدفق ED وTDS وأزواج الخلايا وكفاءة التيار — راقب التيار وSEC ونسبتَي i/i_lim التقريبيتين (متوسط ومخرج محافظ).
7. القسم ٦: عدّل GOR والمراحل والحرارتين — راقب البخار لكل م³ والطاقة الحرارية والمساحة التقريبية.
8. القسم ٧: عدّل تدفق/ملوحة ماء تخفيف البحر — راقب TDS بعد الخلط والملح المصروف.
9. القسم ٨: الصق CSV بعنوان `time_h,flux_lmh` أو `time_h,tmp_bar` ثم «حلّل CSV»، أو ارفع ملفاً فيُحلَّل فوراً، أو جرّب العيّنة الاصطناعية الموسومة؛ أي صف فاسد يرفض الكل برسالة تحدد الصف.
10. صدّر CSV/JSON من القسم ٩، واسأل صابونة AI (الكرة الحمراء) عن البيانات الحية أو سؤالاً عاماً، وبدّل اللغة بزر English/العربية أعلى الصفحة.

### In English
1. Open the preview link — the live dashboard (18 indicators) and Jw-vs-recovery curve sit at the top and update with every change.
2. §1: adjust feed TDS, recovery, feed pressure, permeability A, rejection and pump/ERD efficiencies — watch π, NDP, Jw, area and SEC; if NDP≤0, Jw/area become undefined (—) with a warning, never a negative area.
3. §2: adjust k and B — watch the CP modulus, wall concentration and implicit Cp vs section 1.
4. §3: adjust Rm, Rf, target flux, cleaning efficiency and Rf growth — watch decline, required NDP, approximate feed pressure and time to the required-NDP limit.
5. §4: adjust pore radius, porosity, thickness and MW/MWCO — watch approximate flux, logistic rejection and process class.
6. §5: adjust ED flow, TDS values, cell pairs and current efficiency — watch current, SEC and both approximate i/i_lim ratios (mean and conservative outlet).
7. §6: adjust GOR, stages and the two temperatures — watch steam per m³, thermal energy and approximate area.
8. §7: adjust dilution seawater flow/TDS — watch mixed TDS and salt discharge.
9. §8: paste a CSV headed `time_h,flux_lmh` or `time_h,tmp_bar` and press Analyze CSV, upload a file (analyzed immediately), or try the labelled synthetic sample; any bad row rejects everything with a row-naming message.
10. Export CSV/JSON from §9, ask Sabouna AI (the red sphere) about live data or a general question, and toggle language with the English/العربية button at the top.

## حدود النموذج | Model limits

كل قسم داخل المختبر يوثّق معادلاته وحدوده. باختصار: TDS كمكافئ NaCl وπ فان هوف تقريبي لا كيمياء ماء بحر حقيقية؛ Cp رفض ملحوظ تقريبي؛ CP مقترن بغشاء رقيق وk ثابت مدخل؛ تلوث بمقاومة مجمعة ونمو خطي موسوم؛ NF/UF/MF بمسام أسطوانية ورفض لوجستي تجريبي؛ ED بمكافئ NaCl وتيار حدي تقريبي؛ MED مرتبة مقدار بGOR مدخل؛ تصريف بخلط كامل فقط بلا انتشار/مطابقة بيئية. التفاصيل في [docs/MODEL_NOTES.md](docs/MODEL_NOTES.md) والمراجع في [docs/REFERENCES.md](docs/REFERENCES.md).

Each section documents its equations and limits in the lab. In short: TDS as NaCl-equivalent with van't Hoff π approximation, not real seawater chemistry; approximate observed-rejection Cp; coupled film-theory CP with constant input k; lumped fouling resistance with labelled linear growth; cylindrical-pore NF/UF/MF with empirical logistic rejection; NaCl-equivalent ED with approximate limiting current; order-of-magnitude MED with input GOR; complete-mixing discharge only, no dispersion/compliance. Details in [docs/MODEL_NOTES.md](docs/MODEL_NOTES.md), references in [docs/REFERENCES.md](docs/REFERENCES.md).

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)
- Preview: https://murtaza-omr.github.io/lab-desalination-membrane/ · Repository: https://github.com/Murtaza-omr/lab-desalination-membrane
- Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/ · Mortada Platform: https://murtaza-omr.github.io/

رخصة MIT — انظر [LICENSE](LICENSE). | MIT License — see [LICENSE](LICENSE).
