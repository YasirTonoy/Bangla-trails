# Private Google Sheet Setup for BanglaTrails Profiles

This guide lets you receive travelers' **Name, Phone, and Email** in your own **private Google Sheet** while keeping the sheet completely hidden from visitors.

## How protection works (read this first)
- **Right now (before setup):** `GOOGLE_SHEET_ENDPOINT` is empty (`""`). All profile details stay **only inside the visitor's own browser** (`localStorage`). Nothing is sent to you.
- **After setup:** Visitors submit data via a **write-only HTTPS POST** to your Google Apps Script Web App.
  - Only **your Google account** can open or read the Google Sheet.
  - Visitors **cannot** view your Sheet or anyone else's phone number or email.
  - Photos stay strictly in the visitor's browser (Sheets cells cannot safely hold images).
- **Important security limits:**
  - Keep the Google Sheet sharing set to **Restricted (Only you)**. Never set it to "Anyone with the link can view."
  - Do **not** collect passwords, NID numbers, or payment details through a static site + Google Sheet.
  - Because any public form endpoint can receive spam, validate inputs in Apps Script and consider upgrading to a proper backend (e.g., Supabase with Row Level Security + CAPTCHA/Turnstile) once your site grows.
  - Publish a short privacy note explaining why you collect name, phone, and email and how users can ask you to delete them.

---

## Step 1: Create your private Google Sheet
1. Go to [Google Sheets](https://sheets.google.com/) and create a new blank spreadsheet.
2. Name it `BanglaTrails Travelers`.
3. Keep sharing as **Restricted** (only you have access).
4. In Row 1, add these headers:
   - `A1`: `Timestamp`
   - `B1`: `Name`
   - `C1`: `Phone`
   - `D1`: `Email`
   - `E1`: `Has Photo`
   - `F1`: `Theme`
   - `G1`: `Consent`

## Step 2: Add the write-only Apps Script
1. Inside the spreadsheet, click **Extensions → Apps Script**.
2. Delete any starter code and paste this:

```javascript
function doPost(e) {
  try {
    var data = JSON.parse(e.postData.contents || "{}");
    var name = String(data.name || "").trim().slice(0, 80);
    var phone = String(data.phone || "").trim().slice(0, 24);
    var email = String(data.email || "").trim().slice(0, 120);
    var consent = data.consent === true;

    // Basic validation (prevent blank or formula-injection rows)
    var safe = function (s) {
      return /^[=+\-@]/.test(s) ? "'" + s : s;
    };
    if (!consent || name.length < 2 || !/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(email)) {
      return ContentService.createTextOutput(JSON.stringify({ ok: false }))
        .setMimeType(ContentService.MimeType.JSON);
    }

    var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
    sheet.appendRow([
      new Date(),
      safe(name),
      safe(phone),
      safe(email),
      data.hasPhoto ? "Yes" : "No",
      safe(String(data.theme || "").slice(0, 20)),
      "Yes"
    ]);

    return ContentService.createTextOutput(JSON.stringify({ ok: true }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ ok: false }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

// Block GET requests so nobody can read your sheet through this URL
function doGet() {
  return ContentService.createTextOutput("Forbidden")
    .setMimeType(ContentService.MimeType.TEXT);
}
```

## Step 3: Deploy as a Web App
1. Click **Deploy → New deployment**.
2. Click the gear icon next to **Select type** and choose **Web app**.
3. Set:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone` *(this lets visitors submit the form — `doGet` is blocked and the Sheet itself stays private)*
4. Click **Deploy**, authorize permissions for your own account, and copy the **Web app URL** (it ends in `/exec`).

## Step 4: Connect it to your website
Open `bangladesh-place-picker.html` in VS Code and paste your URL into:

```javascript
const GOOGLE_SHEET_ENDPOINT = "https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec";
```

Save the file. Now whenever a visitor ticks consent and saves their profile, a new row is appended to your private Google Sheet while keeping everyone's data hidden from other visitors.
