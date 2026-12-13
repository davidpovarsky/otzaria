# אוצריא · Flutter

[תיקיות מימוש](.github/code-atlas/MODULES.md) · [עץ מלא](.github/code-atlas/TREE.txt) · [מפתח נתיבים](.github/code-atlas/paths.tsv) · [הצהרות נבחרות](.github/code-atlas/symbols.tsv)

**בחירת גרסה** · המדריך להלן מתייחס לענף ברירת המחדל `dev`. לפני עריכה השוו את ענף העבודה ואת מזהה הגרסה. המפה מתעדת את מבנה הפרויקט ואינה מעניקה הרשאות כתיבה.

**davidpovarsky/otzaria** · [עץ הגרסה](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/) · 1,262 נתיבים

`dev` · `7817cb6a709bab00ae468c8ef7bf6d5abd632cb4`

מקור ההשוואה — [Otzaria/otzaria](https://github.com/Otzaria/otzaria/tree/b91b626ac6356ba5caf7016c5a9f941f44cf044c) · b91b626ac6356ba5caf7016c5a9f941f44cf044c

## משימה לדוגמה · שינוי מצב תצוגה של ספר

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| נתוני הספר | [`lib/text_book/models`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/models) | [`lib/text_book/models/search_results.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/models/search_results.dart) [TextSearchResult](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/models/search_results.dart#L1) | נתיב משותף שהשתנה |
| גישה לנתונים | [`lib/text_book/text_book_repository.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/text_book_repository.dart) | ↩ [BookContentRange](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/text_book_repository.dart#L14) | ללא התאמה במקור |
| ניהול מצב | [`lib/text_book/bloc`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/bloc) | [`lib/text_book/bloc/text_book_bloc.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/bloc/text_book_bloc.dart) [TextBookBloc](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/bloc/text_book_bloc.dart#L33) | נתיב משותף שהשתנה |
| מסכי קריאה | [`lib/text_book/view`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/view) | [`lib/text_book/view/toc_filter.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/view/toc_filter.dart)  | נתיב משותף שהשתנה |
| בדיקות | [`test/text_book`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/text_book) | [`test/text_book/toc_filter_test.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/text_book/toc_filter_test.dart)  | נתיב משותף שהשתנה |

הפרידו בין שינויי תצוגה לבין כללי האינדקס במנוע החיפוש. בדקו פתיחה חוזרת ושחזור מיקום. מקור קוד היומן דורש בדיקת היסטוריה נפרדת.

## איפה משלבים שינוי

| תפקיד | מקום בעץ | דוגמה או הצהרה | השוואת הדוגמה |
|---|---|---|---|
| עריכה | [`lib/text_book/editing`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/editing) | [`lib/text_book/editing/models/text_draft.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/editing/models/text_draft.dart) [TextDraft](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/editing/models/text_draft.dart#L4) | ללא התאמה במקור |
| חיפוש | [`lib/search`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/search) | [`lib/search/book_facet.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/search/book_facet.dart) [BookFacet](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/search/book_facet.dart#L8) | נתיב משותף שהשתנה |
| רכיבים משותפים | [`lib/widgets`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/widgets) | [`lib/widgets/widgets_exports.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/widgets/widgets_exports.dart)  | נתיב משותף שהשתנה |
| הערות | [`lib/personal_notes`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/personal_notes) | [`lib/personal_notes/personal_notes_system.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/personal_notes/personal_notes_system.dart)  | נתיב משותף שהשתנה |
| הגדרות | [`lib/settings`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/settings) | [`lib/settings/settings_exports.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/settings/settings_exports.dart)  | נתיב משותף שהשתנה |

הטבלה מתארת סדר בדיקה מומלץ. הדוגמאות בתיקיות הן נקודות עיון. התאימו את השינוי למחלקה או לממשק הקיימים לאחר בדיקת הקריאות והבעלות.

## לפני כתיבה ובדיקות

1. בדקו את הענף ואת השינויים המקומיים. קראו את הוראות המאגר והוראות התיקיות החלות על הקובץ. [`AGENTS.md`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/AGENTS.md)
2. השוו את שורות היעד למקור ולהיסטוריה. שמרו את קוד המקור ואת החוזים הקיימים. הרחבה מקומית שייכת לשכבת הפורק. נתיב חדש או שונה אינו הוכחת בעלות.
3. ודאו שהקובץ נכלל ביעד, בחבילה או ברישום הנכון. [`ios/Runner.xcodeproj/project.pbxproj`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/ios/Runner.xcodeproj/project.pbxproj) · [`macos/Runner.xcodeproj/project.pbxproj`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/macos/Runner.xcodeproj/project.pbxproj)
4. התחילו בבדיקה הקרובה לפעולה, שחזרו את המקרה המקורי והוסיפו מקרה גבול. [`test/text_book`](https://github.com/davidpovarsky/otzaria/tree/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/text_book) · [`test/fonts_test.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/fonts_test.dart) · [`test/file_sync_test.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/file_sync_test.dart) · [`test/ref_helper_test.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/ref_helper_test.dart) · [`test/pdf_isolate_test.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/pdf_isolate_test.dart)
5. ודאו שההפרש כולל רק את השינוי שלכם. תעדו גרסה, קבצים ובדיקות בפועל.

```sh
git status --short --branch
git rev-parse HEAD
git log -5 --oneline -- "lib/text_book/models"
git diff --check
```

## עץ ברמה העליונה

```text
  .github/  (7)
  AGENTS.md
  android/  (27)
  assets/  (24)
  docs/  (15)
  fonts/  (10)
  hook/  (1)
  images/  (12)
  installer/  (24)
  integration_test/  (2)
  ios/  (46)
  lib/  (640)
  linux/  (17)
  macos/  (29)
  scripts/  (1)
  test/  (356)
  tool/  (7)
  web/  (7)
  webhooks/  (3)
  windows/  (19)
```

## אינדקס לפי שמות ונתיבים

| סוג משוער | כמות | דוגמאות |
|---|---:|---|
| בנייה וכלים | 103 | [`install.sh`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/install.sh) · [`analysis_options.yaml`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/analysis_options.yaml) |
| בדיקות | 363 | [`test/text_book/toc_filter_test.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/text_book/toc_filter_test.dart) · [`test/text_book/commentary_grouping_test.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/test/text_book/commentary_grouping_test.dart) |
| מימוש נוסף | 126 | [`lib/search/book_facet.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/search/book_facet.dart) · [`lib/settings/settings_exports.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/settings/settings_exports.dart) |
| מצב ובקרים | 68 | [`lib/settings/engine/settings_bloc.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/settings/engine/settings_bloc.dart) · [`lib/text_book/bloc/text_book_bloc.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/bloc/text_book_bloc.dart) |
| מודלים וחוזים | 59 | [`lib/text_book/models/search_results.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/models/search_results.dart) · [`lib/text_book/models/commentator_group.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/models/commentator_group.dart) |
| אחסון ונתונים | 67 | [`lib/search/search_repository.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/search/search_repository.dart) · [`lib/text_book/text_book_repository.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/text_book_repository.dart) |
| רכיבי ממשק | 67 | [`lib/widgets/widgets_exports.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/widgets/widgets_exports.dart) · [`lib/widgets/misc/rtl_icon.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/widgets/misc/rtl_icon.dart) |
| מסכים ותצוגה | 123 | [`lib/text_book/view/toc_filter.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/view/toc_filter.dart) · [`lib/text_book/view/text_book_screen.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/text_book/view/text_book_screen.dart) |
| ניווט ופעולות | 23 | [`lib/core/external_uri_router.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/core/external_uri_router.dart) · [`lib/navigation/startup_indexing_decision.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/navigation/startup_indexing_decision.dart) |
| שירותים וגישור | 53 | [`lib/core/http_client_registry.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/core/http_client_registry.dart) · [`lib/services/ad_popup_service.dart`](https://github.com/davidpovarsky/otzaria/blob/7817cb6a709bab00ae468c8ef7bf6d5abd632cb4/lib/services/ad_popup_service.dart) |

העץ משקף את גרסת המקור שלפני הוספת המדריך. הסיווג האוטומטי הוא כלי איתור. סימוני ההצהרות נלקחו מסריקה טקסטואלית של קובצי מפתח לפי מזהה Git. היקף הבדיקות במדריך הוא המלצה בלבד.
