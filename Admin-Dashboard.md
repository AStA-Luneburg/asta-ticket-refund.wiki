Das Admin-Dashboard wird zur Verwaltung der Daten verwendet. **Es kann unter der URL `/admin` erreicht werden.**

## Anmelden in das Admin-Dashboard
Um sich in das Admin-Dashboard anzumelden, muss das normale Verifizierungs-Formular verwendet werden. Sobald Zugriff auf die E-Mail bestätigt wurde (mit dem Verifizierungs-Link), kann dann die `/admin`-URL aufgerufen werden.

| Anmeldung | Nach dem Anmelden |
|---|---|
| ![Screenshot des Verifizierungs-Formulars](https://user-images.githubusercontent.com/10093858/183732811-c9702a98-2f81-4999-99b4-76b8784a923e.png) | ![Screenshot des Dashboards](https://user-images.githubusercontent.com/10093858/183733584-abf2918b-139f-4783-858e-08053bd44f6c.png) |

<br />

## Einrichtung eines Admin-Nutzers
Damit das Dashboard benutzt werden kann, muss mindestens 1 Admin-Nutzer erstellt werden. Folgendes wird dafür benötigt:

### 1. **Ein Eintrag in der `users`-Tabelle mit beliebiger E-Mail**

![Screenshot der users-Tabelle](https://user-images.githubusercontent.com/10093858/183730864-e8284ce0-e18d-411a-92a2-b75c5b505199.png)

### 2. Die E-Mail muss in der Environment-Variable `ADMIN_EMAILS` hinterlegt werden.

**Ein Admin**
```env
ADMIN_EMAILS="admin@example.com"
```

**Mehrere Admins**
```env
ADMIN_EMAILS="admin1@example.com,admin2@example.com"
```
