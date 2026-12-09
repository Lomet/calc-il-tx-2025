# תרומה לפרויקט · Contributing

המטרה: להראות לאדם רגיל, בשקלים, כמה מס הוא משלם ועל מה הכסף מוצא — **עם מקור רשמי לכל מספר**.

## כללי יסוד

1. **לא פוליטי.** מציגים נתונים, לא דעות. בלי מילים טעונות ("בזבוז", "מגיע", "מוצדק"), בלי השוואה בין מגזרים או מפלגות, בלי המלצות מדיניות.
2. **כל מספר עם מקור.** קישור לגוף רשמי (רשות המסים, ביטוח לאומי, משרד האוצר, הלמ״ס, מפתח התקציב). שינוי בלי מקור לא ייכנס.
3. **שקיפות במודל.** הנחה או אומדן? לכתוב את זה ליד המספר ובסעיף "מקורות ושיטת החישוב".
4. **פשטות.** קובץ HTML אחד, בלי שרת, בלי ספריות, בלי מעקב (analytics) ובלי בקשות רשת.
5. **שתי שפות.** טקסט חדש — בעברית ובאנגלית.

## איך לתרום

- **מצאתם טעות במספר?** פתחו [Issue](https://github.com/Lomet/calc-il-tx-2025/issues) עם: הערך באתר, הערך הנכון, וקישור למקור (עמוד/טבלה).
- **שינוי קוד:** Fork → ענף → שינוי ב־`index.html` → Pull Request. בתיאור: מה השתנה, למה, ואיזה מקור.
- **בדיקה לפני PR:** פתחו את `index.html` בדפדפן, בדקו במסך נייד ובמחשב, בעברית ובאנגלית, ושאין שגיאות ב־Console.

---

## English

Goal: show an ordinary person, in shekels, how much tax they pay and what it funds — **every number linked to an official source**.

- **Non-political.** Data, not opinions. No loaded wording, no sector/party comparisons, no policy advice.
- **Source every number** (Tax Authority, National Insurance, Ministry of Finance, CBS, OpenBudget). No source, no merge.
- **Label assumptions** next to the figure and in the "Sources & method" section.
- **Keep it simple:** one static HTML file, no backend, no libraries, no tracking, no network calls.
- **Bilingual:** add Hebrew and English text.
- **How:** open an issue (site value, correct value, source link) or fork → edit `index.html` → PR explaining what, why, and the source. Check mobile + desktop, both languages, no console errors.
