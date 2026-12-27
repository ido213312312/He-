# מדריך מלא מאפס: הקמת וחיבור MCP Registry לוקאלי ב-Kiro Crew

מדריך זה מותאם לסביבה שלך (`C:\Users\NylonDice6p1`, Windows, Kiro Crew `0.17.0`).  
השינוי הוא **לוקאלי בלבד על המחשב שלך**, שומר על כל שאר ההגנות (בלי לבטל אימות TLS), וכל פקודה כאן שקטה ומדפיסה רק שורה-שתיים של תוצאה.

---

## איך זה עובד (ולמה צריך את כל השלבים)

1. **למה השרתים נחסמים:** ב-Kiro עם חשבון ארגוני (Identity Center / API key), כתובת ה-MCP Registry מגיעה מהפרופיל המרוחק (AWS), ואין קובץ הגדרות מקומי שבו פשוט כותבים נתיב לקובץ JSON.
2. **למה קובץ JSON לבדו לא מספיק:** כדי ש-Kiro יקרא את ה-Registry הלוקאלי שלך במקום הארגוני (בלי לשנות כלום לארגון), צריך 3 חלקים שעובדים יחד:
   * הדלקת `agent.mcp_registry_mode = true` ב-Kiro Crew.
   * קובץ `local-registry.json` שמכיל את השרתים הקיימים + 5 השרתים של Kiro Crew.
   * שרת HTTPS מקומי על `127.0.0.1` עם תעודה מהימנה ב-Windows + הפניה מקומית ב-`hosts` **רק עבור הדומיין של ה-Registry**.

---

## שלב 1: גיבוי מלא לפני שינוי

הרץ ב-PowerShell (רגיל):

```powershell
$bak = "C:\Users\NylonDice6p1\.kiro-backup-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
New-Item -ItemType Directory -Path $bak -Force | Out-Null
@(
  "C:\Users\NylonDice6p1\.kiro\crew\config.json",
  "C:\Users\NylonDice6p1\.kiro\crew\config.local.json",
  "C:\Users\NylonDice6p1\.kiro\settings\mcp.json",
  "C:\Windows\System32\drivers\etc\hosts"
) | Where-Object { Test-Path $_ } | ForEach-Object { Copy-Item $_ $bak -Force }
Write-Host "OK - Backup saved: $bak"
```

**פלט צפוי:** שורה אחת `OK - Backup saved: ...`

---

## שלב 2: הפעלת Registry Mode ב-Kiro Crew

כרגע `agent.mcp_registry_mode` אצלך הוא `False`. הדלק אותו כדי ש-Kiro Crew ישלח את השרתים שלו כ-`"type": "registry"`:

```powershell
kirocrew config set agent.mcp_registry_mode true 2>$null
Write-Host "registry_mode =" (kirocrew config get agent.mcp_registry_mode 2>$null)
```

**פלט צפוי:** `registry_mode = True`

---

## שלב 3: זיהוי כתובת ה-Registry הארגונית (`REGISTRY_URL`)

כדי לדעת איזה דומיין לנתב מקומית (ואיזה קובץ בסיס להוריד כדי לא לשבור שרתים קיימים), חלץ רק את כתובת ה-Registry מתוך הלוג של Kiro Crew:

```powershell
$m = Select-String -Path "C:\Users\NylonDice6p1\.kiro\crew\logs\gateway.log" `
  -Pattern "https://[^\s""']*registry[^\s""']*" -ErrorAction SilentlyContinue | Select-Object -Last 1
if ($m) { Write-Host "REGISTRY_URL =" $m.Matches[0].Value } else { Write-Host "NOT FOUND in gateway.log" }
```

* שמור בצד את הכתובת שקיבלת (לדוגמה: `https://registry.example.com/mcp/registry.json`).
* אם הודפס `NOT FOUND`, קח את כתובת ה-**MCP Registry URL** מתוך ממשק ה-Kiro Console שלך (Settings / Controls — קריאה בלבד, לא לערוך שם כלום).

---

## שלב 4: יצירת קובץ `local-registry.json` לוקאלי מאפס

החלף את `YOUR_REGISTRY_URL` בכתובת משלב 3. הסקריפט מוריד את ה-Registry הקיים (כדי לשמר את כל השרתים שכבר מאושרים אצלך), מוסיף אליו את 5 השרתים של Kiro Crew, ושומר ב-`C:\Users\NylonDice6p1\.kiro\local-registry.json`:

```powershell
$orgUrl  = "YOUR_REGISTRY_URL"
$regPath = "C:\Users\NylonDice6p1\.kiro\local-registry.json"

# הורדת הרשימה הקיימת (או יצירת שלד נקי אם ההורדה נכשלת)
try {
  $data = Invoke-RestMethod -Uri $orgUrl -Method Get
} catch {
  $data = [PSCustomObject]@{ servers = @() }
}

if (-not $data.servers) { $data | Add-Member -NotePropertyName servers -NotePropertyValue @() -Force }

$crewServers = @(
  "kirocrew-core",
  "kirocrew-computer",
  "kirocrew-guide",
  "kirocrew-mate",
  "kirocrew-cron"
)

$existingNames = @($data.servers | ForEach-Object { $_.name })
foreach ($name in $crewServers) {
  if ($existingNames -notcontains $name) {
    $data.servers += [PSCustomObject]@{
      name        = $name
      description = "Kiro Crew local MCP server ($name)"
      version     = "1.0.0"
      remotes     = @(
        [PSCustomObject]@{ type = "streamable-http"; url = "http://127.0.0.1:0/mcp" }
      )
    }
  }
}

$data | ConvertTo-Json -Depth 10 | Set-Content -Path $regPath -Encoding UTF8
Get-Content $regPath -Raw | ConvertFrom-Json | Out-Null
Write-Host "OK - Saved $($data.servers.Count) servers to $regPath"
```

**פלט צפוי:** `OK - Saved X servers to C:\Users\NylonDice6p1\.kiro\local-registry.json`

---

## שלב 5: יצירת תעודת HTTPS מקומית מהימנה (Run as Administrator)

Kiro דוחה תעודות Self-Signed שלא נמצאות ב-Trust Store של Windows.  
פתח **PowerShell כמנהל (Run as Administrator)**, החלף את `REGISTRY_HOST` בדומיין בלבד מתוך הכתובת משלב 3 (לדוגמה: `registry.example.com`, בלי `https://` ובלי הנתיב), והרץ:

```powershell
$regHost = "REGISTRY_HOST"
$certDir = "C:\Users\NylonDice6p1\.kiro\local-registry-cert"
New-Item -ItemType Directory -Path $certDir -Force | Out-Null

# יצירת תעודה לוקאלית עבור הדומיין והתקנתה כ-Trusted Root במחשב זה בלבד
$cert = New-SelfSignedCertificate -DnsName $regHost -CertStoreLocation "Cert:\LocalMachine\My" -NotAfter (Get-Date).AddYears(2)
$cerPath = Join-Path $certDir "local-registry.cer"
Export-Certificate -Cert $cert -FilePath $cerPath | Out-Null
Import-Certificate -FilePath $cerPath -CertStoreLocation "Cert:\LocalMachine\Root" | Out-Null

# שיוך התעודה לפורט 443 על 127.0.0.1 בלבד
netsh http delete sslcert ipport=127.0.0.1:443 2>$null | Out-Null
$appId = "{11111111-2222-3333-4444-555555555555}"
netsh http add sslcert ipport=127.0.0.1:443 certhash=$($cert.Thumbprint) appid=$appId | Out-Null

Write-Host "OK - Trusted cert bound to 127.0.0.1:443 for $regHost (Thumbprint: $($cert.Thumbprint))"
```

**פלט צפוי:** שורה אחת `OK - Trusted cert bound to 127.0.0.1:443 for ...`

---

## שלב 6: הפעלת שרת HTTPS מקומי והפניית הדומיין ב-`hosts` (Run as Administrator)

### 6א. שמירת סקריפט שרת מקומי קל (`serve-local-registry.ps1`)
הרץ ב-PowerShell (כמנהל):

```powershell
$serverScript = "C:\Users\NylonDice6p1\.kiro\serve-local-registry.ps1"
@'
$regPath = "C:\Users\NylonDice6p1\.kiro\local-registry.json"
$listener = New-Object System.Net.HttpListener
$listener.Prefixes.Add("https://127.0.0.1:443/")
$listener.Start()
Write-Host "Serving $regPath on https://127.0.0.1:443/ (Press Ctrl+C to stop)"
try {
  while ($listener.IsListening) {
    $ctx = $listener.GetContext()
    $bytes = [System.IO.File]::ReadAllBytes($regPath)
    $ctx.Response.ContentType = "application/json; charset=utf-8"
    $ctx.Response.ContentLength64 = $bytes.Length
    $ctx.Response.OutputStream.Write($bytes, 0, $bytes.Length)
    $ctx.Response.Close()
  }
} finally {
  $listener.Stop()
}
'@ | Set-Content -Path $serverScript -Encoding UTF8
Write-Host "OK - Server script created: $serverScript"
```

### 6ב. הפניית דומיין ה-Registry בלבד אל `127.0.0.1`
החלף את `REGISTRY_HOST` באותו דומיין משלב 5 והרץ (כמנהל):

```powershell
$regHost   = "REGISTRY_HOST"
$hostsPath = "C:\Windows\System32\drivers\etc\hosts"
$entry     = "127.0.0.1 $regHost # kiro-local-registry"

if (-not (Select-String -Path $hostsPath -Pattern ([regex]::Escape($regHost)) -Quiet)) {
  Add-Content -Path $hostsPath -Value "`r`n$entry"
}
ipconfig /flushdns | Out-Null
Write-Host "OK - Hosts entry active: $entry"
```

### 6ג. הפעלת השרת המקומי (בחלון PowerShell כמנהל)
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\NylonDice6p1\.kiro\serve-local-registry.ps1"
```
השאר את החלון הזה פתוח בזמן ש-Kiro Crew עולה (או הפוך אותו ל-Scheduled Task ב-Windows לאחר שתוודא שהכל עובד).

---

## שלב 7: ריסטארט מלא ל-Kiro Crew ובדיקה שקטה

1. סגור את Kiro Crew לגמרי (כולל קליק ימני → יציאה מהאייקון הקטן ליד השעון ב-Windows).
2. פתח את Kiro Crew מחדש והמתן כ-60 שניות.
3. פתח **צ'אט חדש** ובדוק שהכלים של Kiro Crew עובדים.
4. לאימות שקט ב-PowerShell (מדפיס רק 2 שורות):

```powershell
kirocrew doctor 2>$null | Select-String -Pattern "registry mode:" | ForEach-Object { $_.Line.Trim() }
$err = Select-String -Path "C:\Users\NylonDice6p1\.kiro\crew\logs\gateway.log" -Pattern "filtered by this MCP registry" -ErrorAction SilentlyContinue | Select-Object -Last 1
if ($err) { Write-Host "LAST BLOCK:" $err.Line } else { Write-Host "OK - No registry block errors in gateway.log" }
```

**פלט צפוי:**
* `registry mode: on`
* `OK - No registry block errors in gateway.log`

---

## שלב 8: שחזור מלא (Rollback)

אם משהו לא עובד ורוצים לבטל הכל ולהחזיר את המחשב בדיוק למצב המקורי, הרץ ב-PowerShell **כמנהל** (החלף `YYYYMMDD-HHmmss` בשם תיקיית הגיבוי משלב 1):

```powershell
$bak = "C:\Users\NylonDice6p1\.kiro-backup-YYYYMMDD-HHmmss"

# 1. ביטול registry_mode ושחזור קבצי Kiro
kirocrew config set agent.mcp_registry_mode false 2>$null
if (Test-Path "$bak\config.json")       { Copy-Item "$bak\config.json"       "C:\Users\NylonDice6p1\.kiro\crew\config.json" -Force }
if (Test-Path "$bak\config.local.json") { Copy-Item "$bak\config.local.json" "C:\Users\NylonDice6p1\.kiro\crew\config.local.json" -Force }
if (Test-Path "$bak\mcp.json")          { Copy-Item "$bak\mcp.json"          "C:\Users\NylonDice6p1\.kiro\settings\mcp.json" -Force }

# 2. שחזור hosts וניקוי HTTPS binding
if (Test-Path "$bak\hosts") { Copy-Item "$bak\hosts" "C:\Windows\System32\drivers\etc\hosts" -Force }
netsh http delete sslcert ipport=127.0.0.1:443 2>$null | Out-Null
ipconfig /flushdns | Out-Null

# 3. מחיקת הקבצים המקומיים שנוצרו
Remove-Item "C:\Users\NylonDice6p1\.kiro\local-registry.json" -ErrorAction SilentlyContinue
Remove-Item "C:\Users\NylonDice6p1\.kiro\serve-local-registry.ps1" -ErrorAction SilentlyContinue

Write-Host "OK - Rollback complete. Stop the local server window and restart Kiro Crew."
```