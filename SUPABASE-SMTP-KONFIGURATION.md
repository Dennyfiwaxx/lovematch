# Supabase SMTP-Konfiguration für Resend

## Problem
Der Passwort-Reset gibt einen 500 Internal Server Error zurück, weil die SMTP-Konfiguration in Supabase nicht korrekt ist.

## Lösung

### Schritt 1: Resend API-Key abrufen
1. Gehen Sie zu https://resend.com/api-keys
2. Erstellen Sie einen neuen API-Key (falls noch nicht vorhanden)
3. Kopieren Sie den API-Key (beginnt mit `re_...`)

### Schritt 2: Supabase SMTP-Einstellungen konfigurieren
1. Öffnen Sie Ihr Supabase Dashboard: https://app.supabase.com/project/wlxyqbmcpmntrxckaowg
2. Navigieren Sie zu **Project Settings** (Zahnrad-Symbol unten links)
3. Klicken Sie auf **Auth** im linken Menü
4. Scrollen Sie zu **SMTP Settings**
5. Aktivieren Sie **Enable Custom SMTP**

### Schritt 3: SMTP-Werte eintragen

**WICHTIG:** Verwenden Sie diese exakten Werte:

```
Sender name: LoveMatch
Sender email: onboarding@resend.dev
Host: smtp.resend.com
Port: 465
Minimum interval: 60 (seconds)
Username: resend
Password: [Ihr Resend API-Key, beginnt mit re_...]
```

### Schritt 4: E-Mail-Templates anpassen (Optional)
1. Bleiben Sie in den **Auth Settings**
2. Scrollen Sie zu **Email Templates**
3. Passen Sie das **Reset Password** Template an:

```html
<h2>Passwort zurücksetzen</h2>
<p>Hallo!</p>
<p>Du hast eine Anfrage zum Zurücksetzen deines Passworts bei LoveMatch erhalten.</p>
<p>Klicke auf den folgenden Link, um dein Passwort zurückzusetzen:</p>
<p><a href="{{ .ConfirmationURL }}">Passwort zurücksetzen</a></p>
<p>Wenn du diese Anfrage nicht gestellt hast, kannst du diese E-Mail ignorieren.</p>
<p>Dieser Link ist 24 Stunden gültig.</p>
<br>
<p>Viele Grüße,<br>Dein LoveMatch Team</p>
```

### Schritt 5: URL-Konfiguration überprüfen
1. Bleiben Sie in den **Auth Settings**
2. Scrollen Sie zu **URL Configuration**
3. Stellen Sie sicher, dass folgende Werte gesetzt sind:

```
Site URL: https://lovematch.figma.site
Redirect URLs: https://lovematch.figma.site/**
```

### Schritt 6: Speichern und Testen
1. Klicken Sie auf **Save** unten auf der Seite
2. Warten Sie 30 Sekunden, bis die Änderungen übernommen wurden
3. Testen Sie die Passwort-Reset-Funktion auf https://lovematch.figma.site/forgot-password

## Häufige Fehlerquellen

### ❌ Falsch: Eigene E-Mail-Adresse ohne verifizierte Domain
```
Sender email: info@lovematch.com  ← FUNKTIONIERT NICHT
```

### ✅ Richtig: Resend Onboarding-Adresse
```
Sender email: onboarding@resend.dev  ← FUNKTIONIERT
```

### Warum onboarding@resend.dev?
- Resend erlaubt ohne verifizierte Domain nur die Absender-Adresse `onboarding@resend.dev`
- Um eine eigene Domain zu verwenden (z.B. `noreply@lovematch.com`), müssen Sie:
  1. Eine Domain bei Resend verifizieren
  2. DNS-Records (SPF, DKIM, DMARC) einrichten
  3. Dann die verifizierte E-Mail-Adresse in Supabase eintragen

## Weitere SMTP-Optionen

### Alternative: Port 587 mit TLS
Falls Port 465 Probleme macht:
```
Host: smtp.resend.com
Port: 587
Username: resend
Password: [Ihr Resend API-Key]
```

### Alternative: Port 2465 oder 2587
Resend bietet auch alternative Ports:
```
Port: 2465 (für SSL)
Port: 2587 (für TLS)
```

## Test-Checklist

Nach der Konfiguration testen Sie:
- [ ] Passwort-Reset-E-Mail wird versendet
- [ ] E-Mail kommt beim Empfänger an (auch Spam-Ordner prüfen)
- [ ] Link in der E-Mail funktioniert und leitet zu `/reset-password` weiter
- [ ] Neues Passwort kann gesetzt werden
- [ ] Login mit neuem Passwort funktioniert

## Troubleshooting

### Fehler: "Error sending recovery email"
- Überprüfen Sie, ob der Resend API-Key korrekt ist
- Stellen Sie sicher, dass `onboarding@resend.dev` als Sender-Adresse eingetragen ist
- Warten Sie 30-60 Sekunden nach dem Speichern der Einstellungen

### Fehler: "Invalid login credentials"
- Der Username muss exakt `resend` sein (kleingeschrieben)
- Das Password ist Ihr Resend API-Key (beginnt mit `re_`)

### E-Mail kommt nicht an
- Prüfen Sie den Spam-Ordner
- Überprüfen Sie in Resend: https://resend.com/emails
- Dort sehen Sie alle versendeten E-Mails und deren Status

## Support-Links
- Resend SMTP-Dokumentation: https://resend.com/docs/send-with-smtp
- Supabase Auth-Dokumentation: https://supabase.com/docs/guides/auth/auth-smtp
