# Garden Calculator — Калькулятор посадок

Статичний вебзастосунок українською для планування посадок. Не потребує сервера, залежностей, реєстрації або API.

## Як запустити
Відкрийте `index.html` у сучасному браузері. Усі файли застосунку містяться в цьому HTML. Дані розрахунків зберігаються локально в браузері, якщо браузер дозволяє localStorage. На різних пристроях вони не синхронізуються.

## GitHub Pages
1. Створіть публічний репозиторій, наприклад `garden-calculator`.
2. Завантажте файли `index.html`, `.nojekyll` і, за бажанням, `README.md` **у корінь** гілки `main`.
3. Відкрийте **Settings → Pages → Build and deployment**.
4. Виберіть **Deploy from a branch**, гілку **main** і папку **/(root)**. Натисніть **Save**.
5. Після публікації отримаєте адресу виду `https://ВАШ-ЛОГІН.github.io/garden-calculator/`. Поділіться нею з іншими.

## Режими
- **Нижній ярус:** N = (A − D × F − K − P) × G. Вихідний коефіцієнт F = 0,5 м² для дерев і кущів з відкритою нижньою частиною є умовним; користувач може його змінити. Зони не мають перекриватися. Однорідну посадку можна додати до кошторису або використати ту саму доступну площу для розрахунку змішаної посадки.
- **За кроком:** для квадратної схеми густота G = 1/d²; для рівносторонньої трикутної G = 1/((√3/2) × d²), де d — крок у метрах. Результат теоретичний: межі та форма клумби можуть змінювати фактичну кількість.
- **Куртини:** Nᵢ = округлення вгору(A × часткаᵢ / 100 × густотаᵢ). Частки не повинні перевищувати 100%; незасаджена частина допускається. Заповнені рослини — приклад; назви, частки та густоту можна змінити, рядки — додати або видалити.
- **Кошторис:** кількість × ціна одиниці. Назви рослин, кількість і ціни можна редагувати. Якщо є позиції без ціни, загальна сума неповна.

Кількість рослин округлюється вгору. CSV має кодування UTF-8 з BOM і розділювач «;» для електронних таблиць. Для збереження PDF використайте кнопку «Друк / PDF» і функцію «Зберегти як PDF» у браузері.

## Довідник густоти посадки
На вкладці «Нижній ярус» під калькулятором наведено 36 позицій — рослини нижнього ярусу та загальні групи осок. Орієнтири узагальнено за практичними рекомендаціями, [брошурою Lorenz von Ehren](https://www.lve-baumschule.de/media/db/f4/9c/1692172451/19_Stauden_PLH_DE.pdf) (PDF, с. 1019–1020) та фаховими європейськими джерелами. Для кожної позиції є числовий орієнтир, а види й сорти з різною густиною позначено примітками. Дерева й великі кущі додавайте до кошторису вручну.

### Джерела додаткових 12 норм (для перевірки)
Посилання наведені тут, а не в таблиці застосунку. Орієнтири за дробовими нормами округлено до цілих; інтервали, складені з кількох норм, — це практичні узагальнення, а не єдиний норматив.

| Рослина | Орієнтир, шт./м² | Підстава |
|---|---:|---|
| Плющ звичайний | 7 | [Dobrepole](https://dobrepole.pl/products/4520/hedera-helix): 7. |
| Конюшина повзуча | 5 | [Meadowmania](https://meadowmania.co.uk/products/wild-white-clover-plug-plants-trifolium-repens): 5 касетних саджанців у природних групах, не норма висіву. |
| Гірчак стеблообгортний | 3–5 | [DutchGrown](https://www.dutchgrown.co.uk/collections/persicaria-bistort/products/persicaria-amplexicaulis-fat-domino) (‘Fat Domino’), [Skalniak](https://skalniak.pl/oferta/rdest-himalajski-dark-red-persicaria-amplexicaulis%2Cp1734) (‘Dark Red’): 3–5. |
| Клопогін | 1–5 | Gaißmayer: [‘Brunette’](https://www.gaissmayer.de/web/shop/gestaltung/verwendungsschwerpunkte/schnittstauden/blattwerk/1077/cimicifuga-actaea-simplex-brunette/1859/) — 1,4; [‘Chocoholic’](https://www.gaissmayer.de/web/shop/gestaltung/pflanzengestalten/bluetenformen/kerzen-und-kandelaber/86/cimicifuga-actaea-simplex-chocoholic/8724/) — 4,6. |
| Морозник | 6–7 | Gaißmayer: [‘Pink Lady’](https://www.gaissmayer.de/web/shop/gestaltung/verwendungsschwerpunkte/grabbepflanzung/schattigere-graeber/157/helleborus-orientalis-hybride-pink-lady/3265/) — 5,7; [‘Red Spotted Lady’](https://out.gaissmayer.de/web/shop/gestaltung/verwendungsschwerpunkte/schnittstauden-slowflower/haupt-und-leitblumen/1075/helleborus-orientalis-hybride-red-spotted-lady/5821/) — 7,2. Для садових гібридів. |
| Конвалія | 12–13 | [Praskac](https://www.praskac.at/maigloeckchen/convallaria-majalis) — 12; [Gaißmayer](https://www.gaissmayer.de/web/shop/gestaltung/verwendungsschwerpunkte/grabbepflanzung/symbolpflanzen/162/convallaria-majalis/1379/) — 12,8. |
| Волжанка дводомна | 1–3 | [Gaißmayer](https://out.gaissmayer.de/web/shop/gestaltung/verwendungsschwerpunkte/schnecken-unempfindliche-stauden/174/aruncus-dioicus-sylvestris/6785/) — 1,2; [Praskac](https://www.praskac.at/waldgeissbart/aruncus-dioicus) — 3. |
| Костриця овеча | 8–13 | [Foerster Stauden](https://shop.foerster-stauden.de/produkt/festuca-ovina/) — 8; [Gaißmayer](https://www.gaissmayer.de/web/shop/pflanzen-sortiment/graeser/sommerattraktive-graeser/572/festuca-ovina-eisvogel/7102/) — 12,8 для ‘Eisvogel’. |
| Пеннісетум | 2–5 | [Berliner Hochschule für Technik](https://studiengang.bht-berlin.de/landschaftsarchitektur/lange-nacht-der-wissenschaft-2024/pflanzensteckbrief/pennisetum-alopecurus-hameln-federborstengras) — 2–3; [Gaißmayer](https://out.gaissmayer.de/web/shop/gestaltung/pflanzengestalten/prachtvolle-herbstfaerbung/graeser-mit-herbstfaerbung/968/pennisetum-alopecuroides-hameln/7410/) — 4,6 для ‘Hameln’. |
| Стефанандра | 4–7 | [Baumschule Eggert](https://www.eggert-baumschulen.de/de/stephanandra-incisa-crispa.html): ‘Crispa’, саджанці 15–20 см. |
| Тис ‘Repandens’ | 3–8 | [Heckenpflanzen24](https://heckenpflanzen24.de/44-96-taxus-baccata-repandens---bodendeckereibe.html): 15–20 см — 5–8; 20–40 см — 4–7; 40–50 см — 3–4. |
| Магонія | 1–5 | [Coolplants](https://coolplants.com/en/plants/mahonia-aquifolium): 1–2 і 3–5; [Terra](https://terra-pflanzenhandel.de/products/gewohnliche-mahonie): 4–5 для групових посадок. |

Gaißmayer розраховує густоту для трикутної схеми. Цифри залежать від розміру посадкового матеріалу, сорту та бажаного часу змикання.
