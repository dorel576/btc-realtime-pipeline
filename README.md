# btc-realtime-pipeline

צינור נתונים (Data Pipeline) שמציג את מחיר הביטקוין כמעט בזמן אמת, בנוי על Databricks (Free Edition, Serverless) עם Apache Spark. פרויקט גמר, הנדסת תעשייה וניהול, מגמת מערכות מידע, SCE.

## זרימת הנתונים

```
Coinbase API -> JSON files -> Bronze -> Silver -> Gold -> Dashboard (BTC Live)
                                          |
                                          +-> Prediction (Ridge, MLflow) -> predictions -> Dashboard
```
| שכבה | טבלה | מה קורה בה |
|---|---|---|
| קליטה | `workspace.btc.raw` (Volume) | קובץ JSON לכל מדידה, כל 5 שניות |
| Bronze | `bronze_prices` | Auto Loader קורא את הקבצים החדשים בלבד |
| Silver | `silver_prices` | מחיר הופך למספר, שעה לזמן, בלי כפילויות (`MERGE INTO`) |
| Gold | `gold_prices_1min` | סיכום לכל דקה: פתיחה, סגירה, גבוה, נמוך, ממוצע |
| חיזוי | `predictions` | המחיר החזוי לדקה הבאה |
| היסטוריה | `history_1min` | כ-3,000 דקות מ-Coinbase, לאימון המודל |

## ה-notebooks

| קובץ | תפקיד |
|---|---|
| `btc_pipeline_run` | סבב אחד של הצינור (קליטה, Bronze, Silver, Gold, חיזוי). ה-Job מריץ אותו שוב ושוב |
| `btc_model` | טעינת נתונים היסטוריים, אימון מודלים, מעקב ב-MLflow ורישום ב-Registry |
| `btc_pipeline` | המעבדה: הבנייה והבדיקה הראשונית שלב אחר שלב |

## איך מריצים

1. ב-Databricks Free Edition: ליצור Git folder מהמאגר הזה.
2. להריץ את `btc_pipeline_run`, ואז `btc_model` (ליצירת המודל `workspace.btc.btc_next_minute`).
3. ליצור Job עם Trigger מסוג Continuous שמריץ את `btc_pipeline_run`.
4. ליצור דשבורד מ-`gold_prices_1min` ו-`predictions`.

## הערות ומגבלות ידועות

- "זמן אמת" כאן הוא Micro-batch של כדקה וחצי: ב-Serverless נתמך רק `Trigger.AvailableNow()`.
- המודל (Ridge) לא מנצח את הניחוש הפשוט "המחיר לא ישתנה". זו תוצאה כנה, והיא נשמרת ב-MLflow.
- כל השעות בטבלאות הן UTC.
- מקור הנתונים: Coinbase API ציבורי, בלי מפתח.
