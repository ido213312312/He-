# מדריך תיקון שרתי MCP ב-Kiro Crew (לוקאלי בלבד)

מדריך זה מותאם למחשב שלך (`C:\Users\NylonDice6p1`, גרסת Kiro Crew `0.17.0`).  
פועלים **לפי הסדר**, שלב אחרי שלב. בכל שלב יש פקודה אחת להעתקה והדבקה ב-PowerShell, ותוצאה מדויקת שצריך לראות.

---

## שלב 1: גיבוי הגדרות (חובה לפני שמשנים משהו)

הרץ ב-PowerShell:

```powershell
$bak = "C:\Users\NylonDice6p1\.kiro-backup-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
New-Item -ItemType Directory -Path $bak -Force | Out-Null
@(
  "C:\Users\NylonDice6p1\.kiro\crew\config.json",
  "C:\Users\NylonDice6p1\.kiro\crew\config.local.json",
  "C:\Users\NylonDice6p1\.kiro\settings\mcp.json"
) | Where-Object { Test-Path $_ } | ForEach-Object { Copy-Item $_ $bak -Force }
Write-Host "Backup saved to: $bak"
```

**מה אמור לקרות:** תודפס שורה אחת עם הנתיב של תיקיית הגיבוי.

---

## שלב 2: הפעלת מצב Registry ב-Kiro Crew

כרגע אצלך `agent.mcp_registry_mode` כבוי (`False`), ולכן Kiro חוסם את השרתים של Crew.  
הרץ ב-PowerShell:

```powershell
kirocrew config set agent.mcp_registry_mode true
kirocrew config get agent.mcp_registry_mode
```

**מה אמור לקרות:** השורה האחרונה תדפיס `True`.

---

## שלב 3: ריסטארט מלא ל-Kiro Crew ובדיקה

1. סגור את Kiro Crew לגמרי (כולל קליק ימני → יציאה מהאייקון הקטן ליד השעון ב-Windows).
2. פתח את Kiro Crew מחדש והמתן כדקה.
3. פתח **צ'אט חדש** ובדוק אם שגיאת ה-`filtered by this MCP registry` נעלמה.

* **אם השגיאה נעלמה והכלים עובדים:** עצור כאן — סיימת!
* **אם השגיאה עדיין מופיעה בצ'אט החדש:** המשך לשלב 4.

---

## שלב 4: איתור הקובץ של ה-Override הקודם (רק אם שלב 3 לא פתר)

הסקריפט הבא ממוקד — הוא מחזיר **רק שמות קבצים** (בלי להציף את המסך בשורות) שבהם יש התייחסות ל-`registry` או לשרת הקודם שלך.

הרץ ב-PowerShell:

```powershell
# 1. הצג רק שמות קבצים רלוונטיים תחת .kiro
Get-ChildItem "C:\Users\NylonDice6p1\.kiro" -Recurse -Include *.json,*.env -ErrorAction SilentlyContinue |
  Where-Object { $_.FullName -notmatch "\\logs\\|\\models\\|\\engines\\" } |
  Select-String -Pattern "registry|github-taskbot" -List |
  Select-Object -ExpandProperty Path
```

בנוסף, בדוק בשורה אחת אם יש הפניה לוקאלית בקובץ `hosts` או במשתני סביבה:

```powershell
Get-Content "C:\Windows\System32\drivers\etc\hosts" | Where-Object { $_ -and $_ -notmatch "^\s*#" }
Get-ChildItem Env: | Where-Object { $_.Name -match "KIRO|REGISTRY|PROXY|SSL_CERT" } | Format-Table Name, Value -AutoSize
```

**מה אמור לקרות:** תקבל רשימה קצרה של 1–3 קבצים בלבד. אחד מהם הוא קובץ ה-Registry הלוקאלי שבו אישרת את השרת הקודם.

---

## שלב 5: הוספת 5 שרתי Kiro Crew לקובץ שמצאת בשלב 4

1. פתח את קובץ ה-Registry הלוקאלי שמצאת בשלב 4 (למשל ב-Notepad או VS Code).
2. **אל תמחק שום דבר קיים** (כדי שהשרת שכבר עובד ימשיך לעבוד).
3. העתק את המבנה של השרת שכבר קיים שם, והוסף **5 רשומות** עם השמות המדויקים האלה (בדיוק כפי ש-`kirocrew doctor` דורש):
   * `kirocrew-core`
   * `kirocrew-computer`
   * `kirocrew-guide`
   * `kirocrew-mate`
   * `kirocrew-cron`
4. שמור את הקובץ ובדוק שה-JSON תקין (החלף לנתיב האמיתי של הקובץ שלך):

```powershell
Get-Content "C:\PATH\TO\YOUR_REGISTRY.json" -Raw | ConvertFrom-Json | Out-Null
Write-Host "JSON is valid!"
```

**מה אמור לקרות:** יודפס `JSON is valid!` בלי שגיאה אדומה.

---

## שלב 6: ריסטארט סופי ואימות קצר

1. בצע שוב ריסטארט מלא ל-Kiro Crew (כמו בשלב 3).
2. פתח **צ'אט חדש**.
3. הרץ ב-PowerShell בדיקה ממוקדת לסטטוס ה-Registry בלבד (בלי כל הפלט הארוך של `doctor`):

```powershell
kirocrew doctor | Select-String -Pattern "registry mode:|@kirocrew-|KAS engine"
```

**מה אמור לקרות:** תראה `registry mode: on` ואת 5 שרתי `@kirocrew-*` תקינים.

---

## בדיקת לוגים ממוקדת (רק אם שרת עדיין נחסם)

הפקודה הזו מציגה רק את **5 השורות האחרונות** שקשורות לחסימת Registry:

```powershell
Select-String -Path "C:\Users\NylonDice6p1\.kiro\crew\logs\gateway.log" `
  -Pattern "filtered by this MCP registry|accessModeFilteredServers" |
  Select-Object -Last 5 -ExpandProperty Line
```

---

## שחזור מלא (Rollback) במקרה שמשהו השתבש

החלף את `YYYYMMDD-HHmmss` לשם תיקיית הגיבוי שנוצרה בשלב 1, והרץ:

```powershell
$bak = "C:\Users\NylonDice6p1\.kiro-backup-YYYYMMDD-HHmmss"
kirocrew config set agent.mcp_registry_mode false
if (Test-Path "$bak\config.json")       { Copy-Item "$bak\config.json"       "C:\Users\NylonDice6p1\.kiro\crew\config.json" -Force }
if (Test-Path "$bak\config.local.json") { Copy-Item "$bak\config.local.json" "C:\Users\NylonDice6p1\.kiro\crew\config.local.json" -Force }
if (Test-Path "$bak\mcp.json")          { Copy-Item "$bak\mcp.json"          "C:\Users\NylonDice6p1\.kiro\settings\mcp.json" -Force }
Write-Host "Rollback complete. Restart Kiro Crew."
```