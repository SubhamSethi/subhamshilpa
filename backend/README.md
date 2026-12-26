# Connecting the Google Sheet

The sheet **#Sushi registry** in Google Drive runs the site's gifts, funds, events and sticker wall.
`Code.gs` is the small script that serves it to the website.

## One-time setup (about 5 minutes)

1. Open the sheet, then **Extensions → Apps Script**.
2. Delete the placeholder code, paste all of `Code.gs`, and click **Save**.
3. Click **Deploy → New deployment**. Click the gear next to "Select type" and choose **Web app**.
   - Description: `registry`
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Click **Deploy**, then **Authorize access**, pick your Google account, and allow it.
   Google may warn that the app isn't verified: click **Advanced → Go to (project name)**. It's your own script.
5. Copy the **Web app URL** (it ends in `/exec`) and put it in `config.js` as `apiUrl`.

## Changing the script later

1. Open the sheet, then **Extensions → Apps Script**. Select everything in `Code.gs`, paste the new code over it, and **Save**.
2. Click **Deploy → Manage deployments** (not "New deployment", which makes a second URL the site doesn't use).
3. Select the existing deployment and click the **pencil icon**.
4. Under **Version**, choose **New version**, then click **Deploy**. The URL stays the same, so the site keeps working.

## Note length

`NOTE_LIMIT` in `Code.gs` is the longest note a guest can leave. The site reads it from the script, so it changes on the site
as soon as the script is redeployed. A script without it cuts notes at 280 characters, so the site allows only 280 with one.
