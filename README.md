# Сайт приватного нотаріуса Андруса Анатолія Валерійовича (notary-andrus.com.ua)

Готовий до публікації на **GitHub Pages** із підключеним доменом **`notary-andrus.com.ua`**.

## Публікація на GitHub Pages

1. Створіть публічний репозиторій на [github.com](https://github.com).
2. Завантажте в корінь усі файли з цього архіву (`index.html`, `404.html`, `CNAME`, `robots.txt`, `sitemap.xml`).
3. Відкрийте **Settings → Pages**:
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)`
   - У полі **Custom domain** з’явиться `notary-andrus.com.ua` (автоматично з файлу `CNAME`). Після перевірки DNS увімкніть **Enforce HTTPS**.

## Налаштування DNS у реєстратора домену `notary-andrus.com.ua`

Додайте 4 `A`-записи для `@` (кореневого домену):
- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

І один `CNAME`-запис для `www`:
- `www` → `<ваш-логін>.github.io`

## Індексація в Google

1. Відкрийте Google Search Console і додайте `https://notary-andrus.com.ua/`.
2. Надішліть карту сайту: `https://notary-andrus.com.ua/sitemap.xml`.
3. Додайте посилання `https://notary-andrus.com.ua/` у профіль компанії на Google Картах.
