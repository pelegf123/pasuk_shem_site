# פסוק־שם — אתר מאוחד (Next.js)

מבנה האתר:
- `/` — דף בית
- `/order` — אפליקציית ההזמנה (הקנבס המלא, מוטמע כ-iframe מ-`public/canvas.html`)
- `/account` — האזור האישי (מעקב הזמנות לפי טלפון)
- `/blog` — מאמר SEO/GEO ("למה אומרים פסוק לפי השם")
- `/admin` — מערכת הניהול (לקוחות, הזמנות, תור ייצור, פורמטים ומחירים) — **לא מקושר בניווט הציבורי בכוונה**, כי זה כלי לצוות ולא ללקוחות. מומלץ בעתיד להוסיף לו הגנת סיסמה/התחברות.

כל הדפים מדברים עם אותו פרויקט Supabase, דרך `components/supabase.js`.

## הרצה מקומית

```bash
npm install
npm run dev
```
האתר ייפתח בכתובת http://localhost:3000

## פריסה בפועל (GitHub + Vercel)

### 1. יצירת ריפוזיטורי ב-GitHub
```bash
cd pasuk-shem-site
git init
git add .
git commit -m "אתר פסוק־שם מאוחד"
```
לכו ל-github.com/new, צרו ריפו חדש (למשל `pasuk-shem-site`), ואז:
```bash
git remote add origin https://github.com/<your-username>/pasuk-shem-site.git
git branch -M main
git push -u origin main
```

### 2. חיבור ל-Vercel
1. היכנסו ל-vercel.com והתחברו עם חשבון ה-GitHub שלכם
2. "Add New Project" → בחרו את הריפו `pasuk-shem-site`
3. Vercel יזהה אוטומטית שזה פרויקט Next.js — פשוט לחצו "Deploy"
4. אחרי כמה דקות תקבלו כתובת זמנית כמו `pasuk-shem-site.vercel.app`

### 3. חיבור הדומיין
בפרויקט ב-Vercel: Settings → Domains → הוסיפו את הדומיין שרכשתם (`.com`) ועקבו אחרי ההנחיות לעדכון רשומות ה-DNS אצל הרשם שבו קניתם את הדומיין.

## הערות חשובות לפני עלייה לאוויר

- **RLS ב-Supabase עדיין פתוח לכולם** (ראו `supabase-schema.sql`) — יש לסגור לפני שימוש אמיתי.
- **`/admin` אינו מוגן בסיסמה** — כרגע כל מי שמגיע לכתובת `/admin` יכול לנהל את המערכת. יש להוסיף הגנה (למשל Supabase Auth) לפני עלייה לאוויר.
- **SMS בסימולציה בלבד** — עדיין לא מחובר לספק SMS אמיתי.
- **פרטי תשלום בעמוד ההזמנה הם דמה** — לא מחוברים לספק סליקה.
- מומלץ להעביר את `SUPABASE_URL` ו-`SUPABASE_ANON_KEY` ב-`components/supabase.js` למשתני סביבה ב-Vercel (Settings → Environment Variables) במקום להשאיר אותם קשיחים בקוד.
