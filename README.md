# SSH via Pinggy – שרת SSH זמני על GitHub Actions

Workflow יחיד (`.github/workflows/main.yml`) שמקים מכונת Ubuntu זמנית על runner של GitHub Actions עם שרת SSH, ומאפשר להתחבר אליה מרחוק דרך מנהרת TCP של **Pinggy**.

## מה ה-workflow עושה

1. מתקין `xvfb`, `fluxbox` ו-`curl` (סביבת שולחן וירטואלית).
2. מפעיל מסך וירטואלי `Xvfb :99` ברזולוציה 1280x720.
3. מגדיר סיסמה למשתמש `runner` (`MyPassword123`) ומאפשר התחברות עם סיסמה ב-`sshd_config`, ואז מפעיל מחדש את שירות ה-SSH.
4. פותח מנהרה הפוכה לפורט 22 המקומי:
   ```
   ssh -o StrictHostKeyChecking=no -p 443 -R 0:localhost:22 tcp@a.pinggy.io
   ```
5. הכתובת והפורט הציבוריים של המנהרה מודפסים בלוג – דרכם מתחברים:
   ```
   ssh -p <PORT> runner@<HOST>
   ```

## הפעלה

`Actions → SSH via Pinggy → Run workflow`. ה-workflow מוגדר להפעלה ידנית בלבד (`workflow_dispatch`).

## אזהרות

- **הסיסמה קבועה ומופיעה בקוד** (`MyPassword123`) – כל מי שיש לו את כתובת המנהרה יכול להתחבר.
- ה-runner זמני והכול נמחק בסיום הריצה (עד 6 שעות).
- אין להשתמש בזה למידע רגיש או לחיבור קבוע.
