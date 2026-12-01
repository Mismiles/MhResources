# Pharmacy Resource Hub

A single web page for finding and opening pharmacy resources, with all the data held in a Google Sheet.

## Features

- Search as you type, then press Enter to open the highlighted result
- Filter by category
- Pin your own favourites, saved in your browser
- Add, edit and delete resources from the page with a team passcode
- Edit rows directly in the Google Sheet if you prefer
- Works on desktop and phone
- Shows the last loaded list if the Google Sheet cannot be reached

## How it works

    index.html  <-->  Google Apps Script web app  <-->  Google Sheet

The page is one HTML file with no build step. The script reads the sheet for anyone who has its address, and checks the passcode before it changes anything.

## Set up

### 1. Create the Google Sheet

Create a sheet, name its tab `Resources`, and put these headings in row 1:

| id | name | category | url | description | pinned |
|----|------|----------|-----|-------------|--------|

Add resources underneath. You can leave `id` blank. Links must start with `https://`. The `pinned` column is no longer used and can be left blank.

### 2. Add the script

1. In the sheet, open **Extensions > Apps Script**.
2. Replace the contents of `Code.gs` with [`apps-script/Code.gs`](apps-script/Code.gs) and save.
3. Open **Project Settings > Script properties** and add a property named `PASSCODE` with a value of at least 10 characters.

### 3. Publish the script

1. Select **Deploy > New deployment > Web app**.
2. Set **Execute as** to **Me** and **Who has access** to **Anyone**.
3. Approve the Google permissions and copy the web app URL, which ends in `/exec`.

### 4. Connect and host the page

1. In `index.html`, set the address:

       const API_URL = 'https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec';

   If the file already holds an address, replace it with your own.
2. Upload `index.html` to any static web host.

The `STARTER` list in `index.html` is shown until the sheet has loaded for the first time. Edit it to match your own resources.

## Everyday use

| Task | How |
|------|-----|
| Search | Type in the search box. `/` jumps to it and `Esc` clears it |
| Pin or unpin | Press the pin icon beside a resource |
| Add | Open **Add or edit resource**, fill in the form and enter the passcode |
| Edit or delete | Press the pencil icon beside a resource |
| Undo a change | In the sheet, open **File > Version history** |
| Change the passcode | Edit the `PASSCODE` script property |

After changing the script, select **Deploy > Manage deployments**, edit the deployment and choose **New version**. The address stays the same.

## Run and test locally

You need Node.js 18 or later. There is nothing to install.

Run the script tests:

    node --test tests/code.test.js

Start a local copy with a stand-in sheet, so your real data is not touched:

    node tests/mock-server.js

Then open <http://localhost:4180>. The passcode for this local copy is `correct-passcode`. Restart the server after changing the test files.

## Project files

| File | Purpose |
|------|---------|
| `index.html` | The page |
| `apps-script/Code.gs` | Reads and writes the Google Sheet |
| `tests/code.test.js` | Script tests |
| `tests/fakes.js` | Stand-ins for the Google services |
| `tests/mock-server.js` | Local test server |
| `SETUP.md` | Short setup checklist |

## Security and privacy

- Anyone with the page address or the web app address can read the resource list.
- Changes need the shared passcode. There are no individual accounts, so changes are not attributed to a person.
- The passcode is stored in the script properties. Never put it in the code or the sheet.
- Do not store passwords or patient information in the sheet.

## Disclaimer

This is a directory of links, and it gives no clinical advice. Check that each resource is current and appropriate before relying on it. It is not an official NHS product.
