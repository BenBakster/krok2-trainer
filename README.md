# КРОК-2 Клінічний Тренажер / KROK-2 Clinical Decision Trainer

**Інтерактивний тренажер для підготовки до КРОК-2 (Медицина), побудований на аналізі ~3260 реальних екзаменаційних питань за 2005–2024 рр.**

**Interactive clinical decision trainer for USMLE-style Ukrainian medical licensing exam (KROK-2), built from analysis of ~3260 real exam questions spanning 2005–2024.**

---

## 🇺🇦 Українська

### Що це?

Standalone HTML-інструмент для підготовки до КРОК-2 (Загальна лікарська підготовка). Не замінює підручники — допомагає систематизувати клінічне мислення та розпізнавати паттерни екзаменаційних питань.

Створений на основі ретроспективного аналізу 20 років офіційних екзаменаційних буклетів КРОК-2 Медицина (україномовний варіант, вітчизняні студенти): 2005–2021 (текстові файли) та 2024 (обидві частини по 150 питань).

### Модулі

**🌲 Алгоритми прийняття рішень (6 дерев)**
Інтерактивні дерева рішень з 2–3 рівнями розгалуження для найчастіших невідкладних станів: шок (анафілактичний / кардіогенний / септичний / геморагічний), коми при цукровому діабеті (гіпоглікемічна / ДКА), ускладнення інфаркту міокарда (кардіогенний шок / набряк легень / ШТ), отруєння (ФОС / CO / метанол / ботулотоксин), акушерські невідкладні стани (еклампсія / ПОНРП / клінічно вузький таз / атонія матки), гострий головний біль (САК / менінгіт / інсульт / ТІА). Кожна гілка містить препарат першої лінії, ключові діагностичні критерії та посилання на конкретні питання КРОК.

**⚖️ Дифдіагностика за синдромом (7 таблиць)**
Горизонтальні порівняльні таблиці з кольоровим виділенням ключових ознак: висип у дитини, анемії за аналізом крові, нефрологічний синдром, ендокринологія, інфекції з лихоманкою, психіатрія, суглобовий синдром. Flashcard-режим: ячейки відповідей приховані, розкриваються по тапу.

**⚠️ Пастки (18 пар)**
Пари нозологій, які найчастіше плутають на КРОК: ПОНРП vs передлежання, апоплексія vs позаматкова, ХМЛ vs гострий лейкоз, дисфорія vs гнівлива манія, ХОЗЛ vs БА, ГГН vs пієлонефрит, констриктивний перикардит vs СН, ботулізм vs мухомор, черевний тиф vs сальмонельоз та інші. Фільтрація за спеціальністю (16 категорій) та текстовий пошук. Для кожної пари — мнемонічна підказка з посиланням на номер питання.

**🎯 Quiz (90 вінь'єток)**
Клінічні віньєтки за 12 спеціальностями: невідкладна допомога (10), кардіологія (8), пульмонологія (7), гастроентерологія (6), нефрологія (7), інфекційні хвороби (7), акушерство та гінекологія (10), педіатрія (5), хірургія/травматологія (10), неврологія (5), психіатрія (5), профпатологія/гігієна (10). 5 варіантів відповіді з правдоподібними дистракторами. Fisher-Yates shuffle варіантів при кожному показі. Прогрес-бар, кнопка «Пропустити», підсумковий екран з розбором помилок.

**🔑 Паттерни питань (14 шаблонів)**
Типові формулювання КРОК з автоматичною діагностичною гілкою: «після ангіни через 2 тижні», «працює на виробництві X років», «качині яйця», «кондиціонер + колеги хворіють», «PQ 0.1 с + дельта-хвиля», «варфарін — який контроль?» тощо.

**📊 ТОП-30 тем за частотою**
Рейтинг нозологій за кількістю років появи в КРОК: від відкритої артеріальної протоки (12 разів за 8 років) до маніакального нападу (4 рази за 4 роки).

### Методологія

Правильна відповідь у КРОК завжди варіант А (буклети створюються з фіксованою правильною відповіддю, перемішування відбувається на комп'ютерному тестуванні). Це дозволило автоматично витягти правильні відповіді з усіх текстових файлів і побудувати частотний аналіз.

Дані оброблені скриптами Python: парсинг питань, класифікація за 20 клінічними спеціальностями, пошук дублікатів між роками, побудова частотних таблиць.

Виявлено ~200 повних або часткових дублікатів між роками (ідентичні клінічні віньєтки зі зміною лише віку пацієнта на ±2 роки). Ці дублікати — ядро підготовки.

У 2024 році між частиною 1 та частиною 2 виявлено 43 пари ідентичних питань.

### Обмеження

- Відповідь А — конвенція буклетного формату. На реальному комп'ютерному тестуванні варіанти перемішуються.
- Якість розпізнавання тексту з PDF/сканів неідеальна: OCR-артефакти в деяких питаннях 2005–2012. Валідація проведена вибірково.
- Не всі роки представлені (відсутні 2020, 2022). Наявні: 2005–2019, 2021, 2023–2024.
- Інструмент не замінює системну підготовку за підручниками та клінічну практику.
- Питання КРОК можуть містити клінічні неточності порівняно з міжнародними гайдлайнами.

### Технічні характеристики

- Формат: PWA (index.html + manifest.json + sw.js, ~75 КБ)
- Залежності: Google Fonts (Playfair Display, IBM Plex Sans, IBM Plex Mono)
- Фреймворки: немає (vanilla JS)
- Працює: будь-який сучасний браузер, оптимізовано під мобільні
- Зберігання даних: немає (stateless, все в пам'яті)
- Бекенд: немає

### Ліцензія та авторське право

Вміст питань КРОК є власністю Центру тестування при МОЗ України. Цей інструмент використовує агреговані дані (частотний аналіз, патерни, синдромна класифікація) та перефразовані клінічні віньєтки в освітніх цілях. Жодне питання не відтворено дослівно.

---

## 🇬🇧 English

### What is this?

A standalone HTML clinical decision trainer for KROK-2 — Ukraine's national medical licensing examination, equivalent in structure to USMLE Step 2 CK. Built from retrospective analysis of ~3,260 real exam questions across 20 years (2005–2024).

KROK-2 (General Medical Training) is a mandatory computer-based examination for all medical graduates in Ukraine before internship. The exam consists of 150–200 clinical vignette questions covering all major medical disciplines.

### Modules

**🌲 Clinical Decision Trees (6 algorithms)**
Interactive branching algorithms for the most frequently tested emergency scenarios: shock differentiation (anaphylactic / cardiogenic / septic / hemorrhagic), diabetic comas (hypoglycemic / DKA), MI complications (cardiogenic shock / pulmonary edema / VT), poisoning (organophosphate / CO / methanol / botulism), obstetric emergencies (eclampsia / placental abruption / CPD / uterine atony), acute headache (SAH / meningitis / stroke / TIA). Each branch includes first-line treatment, key diagnostic criteria, and cross-references to specific exam questions.

**⚖️ Syndrome-Based Differential Diagnosis (7 tables)**
Horizontal comparison tables with color-coded key features: pediatric rash + fever, anemias by CBC, nephrological syndromes, endocrinology, febrile infections, psychiatry, joint syndromes. Optional flashcard mode hides answer cells until tapped.

**⚠️ Trap Patterns (18 pairs)**
The most commonly confused diagnostic pairs on KROK: placental abruption vs. previa, ovarian apoplexy vs. ectopic pregnancy, CML vs. acute leukemia, dysphoria vs. irritable mania, COPD vs. asthma, acute glomerulonephritis vs. pyelonephritis, constrictive pericarditis vs. heart failure, botulism vs. muscarinic poisoning, typhoid vs. salmonellosis, and others. Filterable by 16 specialty categories. Each pair includes a mnemonic tip with exam question references.

**🎯 Quiz Mode (90 vignettes)**
Clinical vignettes across 12 specialties: emergency medicine (10), cardiology (8), pulmonology (7), gastroenterology (6), nephrology (7), infectious diseases (7), obstetrics & gynecology (10), pediatrics (5), surgery/traumatology (10), neurology (5), psychiatry (5), occupational medicine/hygiene (10). 5 answer choices with plausible distractors from differential diagnosis tables. Fisher-Yates shuffle on every question display. Progress bar, skip button, final results screen with error review.

**🔑 Question Stem Patterns (14 templates)**
Recurring question formulations with automatic diagnostic branching: "2 weeks after tonsillitis," "works at X factory for Y years," "duck eggs / omelet," "air conditioning + colleagues sick," "PR 0.1s + delta wave," "warfarin — which monitoring test?" etc.

**📊 Top 30 Topics by Frequency**
Topics ranked by number of exam years they appeared in, from patent ductus arteriosus (12 appearances across 8 years) to manic episode (4 appearances across 4 years).

### Methodology

In the official KROK paper booklets, the correct answer is always option A. Randomization occurs only during computer-based testing. This convention allowed automated extraction of correct answers from all available text-format booklets and subsequent frequency analysis.

Data processed via Python scripts: question parsing, classification into 20 clinical specialties, cross-year duplicate detection, and frequency table construction.

Approximately 200 full or partial duplicates were identified across examination years — identical clinical vignettes with only the patient's age changed by ±2 years. These duplicates form the high-yield core of exam preparation.

In 2024, 43 pairs of identical questions were identified between Part 1 and Part 2 of the same exam.

### Data Sources

| Year(s) | Format | Questions | Notes |
|---------|--------|-----------|-------|
| 2005–2019 | OCR'd text from scanned booklets | ~190/year | Some OCR artifacts |
| 2021 | Text | ~90 | Reduced question count |
| 2023 | Text | ~100 | |
| 2024 Part 1 | PDF (native) | 150 | Full extraction |
| 2024 Part 2 | PDF (native) | 150 | Full extraction |

Missing years: 2020, 2022.

### Key Findings from 20-Year Analysis

**Most repeated topics** (appeared in 4+ different exam years):
- Patent ductus arteriosus (8+ years)
- Sepsis (10 years)
- Premenstrual syndrome (10 years)
- Subarachnoid hemorrhage (9 years)
- Epidemic typhus (9 years)
- Dermatomyositis (8 years)

**Most reliable diagnostic patterns:**
- Erythrocytes 40–60 per HPF in urine → always acute glomerulonephritis (never pyelonephritis)
- "Cottage-cheese-like scraping" in postmenopausal bleeding → always endometrial cancer
- Electrician/welder + pulmonary nodules → always metaloconiosis (not silicosis)
- Calf muscle pain + jaundice + oliguria → always leptospirosis
- Somatized depression: 5× in 2013–2017 — the most repeated psychiatry question

**Psychiatry-specific findings:**
- Somatized depression (cardiac mask): "squeezing, drilling" chest pain, morning hours, autumn-spring seasonality, cardiologists find nothing — 5 appearances
- Dysphoria vs. irritable mania: key distinction is depressed (dysphoria) vs. elevated (mania) mood
- Paranoid schizophrenia: Kandinsky-Clérambault automatisms + emotional monotony + 15+ year illness duration
- Catatonic stupor: immobility + waxy flexibility + mutism — 3 appearances
- Alcohol delirium: visual hallucinations (spiders, worms) after 3–5 day binge cessation — 4 appearances

### Technical Specifications

- Format: PWA (index.html + manifest.json + sw.js, ~75 KB)
- Dependencies: Google Fonts (Playfair Display, IBM Plex Sans, IBM Plex Mono)
- Framework: none (vanilla JavaScript)
- Compatibility: any modern browser, mobile-optimized
- Storage: none (stateless, all data in memory)
- Backend: none

### Limitations

- Option A convention applies only to paper booklets; actual computer-based testing randomizes answer positions.
- OCR quality varies for 2005–2012 scanned booklets; some artifacts remain.
- Not all examination years are available (2020, 2022 missing).
- The tool supplements but does not replace systematic textbook-based study and clinical experience.
- Some KROK questions may contain clinical inaccuracies relative to current international guidelines.

### License and Copyright

KROK exam content is the property of the Testing Center of the Ministry of Health of Ukraine. This tool uses aggregated data (frequency analysis, patterns, syndrome-based classification) and paraphrased clinical vignettes for educational purposes. No questions are reproduced verbatim.

---

## Author

Built by **Anton Vilenchyk** (Антон Віленчик), MD — psychiatrist and narcologist, Kyiv, Ukraine.

Bogomolets National Medical University (2010–2017). Neuroscience Education Institute, Master of Psychopharmacology (2020, 2021 with distinction).

Contact: [@ben.bakster](https://instagram.com/ben.bakster)

## Acknowledgments

Clinical vignette analysis and tool architecture developed with Claude (Anthropic) as a real-time thinking partner for data parsing, pattern extraction, and interface design.
