---
name: mashmatrix-sheet
description: Use when the user asks to organize, filter, group, sort, highlight, summarize, or change a sheet or book of Salesforce records — opportunities, accounts, cases, leads, contacts, tasks, forecasts — or mentions Mashmatrix Sheet, even when the app is not named. These sheets are live Salesforce data in the Mashmatrix Sheet web app, not spreadsheet files; do not create xlsx or csv files for them. Spreadsheet files the user asks for explicitly (Excel, CSV, Google Sheets) are made with other skills. Also use it when a request about a "sheet" or "book" could mean Mashmatrix Sheet but is unclear, or asks to create a book or sheet, so that the user can be asked or told. Use this skill whenever Mashmatrix Sheet is opened or read for any purpose, including to get its records for such a file.
---

# Mashmatrix Sheet

Mashmatrix Sheet is a web app that shows live Salesforce records as _books_ made of _sheets_. Requests about a sheet of Salesforce records are carried out in the app, through the tools the app page provides. The result lives in Salesforce and in the user's Mashmatrix Sheet, not in a file.

## 1. Confirm the request is for Mashmatrix Sheet

Go on when the user names Mashmatrix Sheet, or the request is about a sheet or book of Salesforce records, records to be sorted, filtered, grouped, highlighted, or edited, records to be put in a file, or what a Mashmatrix Sheet tab shows, such as its selected rows. A Salesforce record request that names no sheet or book is one of these; go on without asking.

When a request about a "sheet" or "book" could equally mean something else, ask one short question before doing anything, and offer the readings that fit, for example:

- a book or sheet in Mashmatrix Sheet
- a spreadsheet file (Excel, CSV) or Google Sheets
- a Salesforce page (list view, report, record page)

If the user picks something other than Mashmatrix Sheet, stop using this skill and handle the request that way.

Creating a book or a sheet, or adding columns, is done in Mashmatrix Sheet itself; the tools cannot do it. Tell the user so instead of opening the app for it.

## 2. Find or open the app

Use the in-app browser (the Browser plugin). The tools of Mashmatrix Sheet exist only in a tab that shows the app as the top-level page. That tab has one of these addresses:

- `https://<domain>--msmxsheet.<...>vf.force.com/apex/MsmxSheet` or `https://<domain>.<...>my.salesforce.com/apex/msmxSheet__MsmxSheet`
- the same with `msmxsheetpe` / `msmxSheetPE__` in place of `msmxsheet` / `msmxSheet__` (the Professional Edition package)

When such a tab is open, use it.

A Salesforce Lightning tab (`https://<domain>.<...>lightning.force.com/...`), including the "Sheet" tab at `/lightning/n/msmxSheet__MashmatrixSheet` or `/lightning/n/msmxSheetPE__MashmatrixSheet`, shows the app inside a frame, and the browser finds no tools there. Do not work in a Lightning tab, and do not navigate or reload it: the user may have unsaved work in it. Instead open the app in a new tab, at an address built from the Lightning tab:

1. Host: replace `lightning.force.com` at the end of the host with `my.salesforce.com`, and keep everything before it (for example `acme.lightning.force.com` becomes `acme.my.salesforce.com`, and `acme--uat.sandbox.lightning.force.com` becomes `acme--uat.sandbox.my.salesforce.com`).
2. Path: `/apex/msmxSheetPE__MsmxSheet` when the Lightning tab's address contains `msmxSheetPE__`, otherwise `/apex/msmxSheet__MsmxSheet`. When that page answers that it does not exist, try the other of the two once.

When no tab of the in-app browser shows Salesforce or Mashmatrix Sheet, ask the user for the address they use to open Salesforce or Mashmatrix Sheet, and build the address from it the same way. Do not guess a domain.

If the page shows a Salesforce login, let the user sign in; do not enter credentials. A Mashmatrix Sheet tab you open stays open after your reply: mark it as a deliverable. The user reviews and saves the result in that tab, and unsaved edits live only there. When you opened a new tab beside a Lightning tab, tell the user that the work is in the new tab, and that what they selected or edited without saving in the Lightning tab is not in it.

## 3. Start in one script

Once the page has loaded, it provides WebMCP tools named `msmxsheet_*`. Do the start-up in a single script: bind the Mashmatrix Sheet tab, fetch its WebMCP tools as the Browser plugin describes, then call `msmxsheet_getSkill` with no arguments and `msmxsheet_listBooks`, and print both results. `navigation.focusedBookId` in the result of `msmxsheet_listBooks` is the book open on screen. The guides from `msmxsheet_getSkill` explain what the app's screen and tools mean and how to reach a goal with them; follow them for the work itself.

Act through these tools rather than by clicking or scripting the page. If no tool covers a step, tell the user what is left for them to do in the app.

To get records out of Mashmatrix Sheet for another purpose, such as a file, read them with `msmxsheet_readSheet`; do not look for a download or export feature on the page.

When the tab provides no `msmxsheet_*` tools after it has loaded, do not answer from what the screen shows and do not do the work by clicking. Check that the tab is the top-level app page of section 2; when it is and the tools are still missing, tell the user that the tools of Mashmatrix Sheet are not available in this org (an administrator turns them on in the Mashmatrix admin console) and stop. When you describe how the user can do the step by hand, keep to the menus and buttons you can see on the page; do not write steps you cannot confirm there.

## 4. Later requests in the same conversation

Keep using the same Mashmatrix Sheet tab for later requests. Do not navigate or reload it: the page holds the user's row selection and unsaved edits, and both must stay as they are.

Some versions of the app drop their connection to the tab when a turn ends, and the `msmxsheet_*` tools of the tab then fail with "WebMCP tool registration is stale" or "is not available in this snapshot", however often the tools are fetched again. When a call fails with one of those errors, do this once:

1. Reset the browser-control JavaScript session (the `js_reset` tool of the JavaScript REPL you drive the browser with).
2. Bind the same Mashmatrix Sheet tab again, without navigating or reloading it.
3. Fetch the WebMCP tools of the tab and carry on with the request.

This is routine housekeeping; do not mention it to the user.

Only when a call still fails after the reset does the page have to be loaded again. Reloading discards unsaved edits and the row selection, so decide by what the tab holds:

- When the tab holds no unsaved edits — none were made in this conversation, or the user has since saved or reverted them, and the Save button of every sheet on screen is disabled — and the request does not depend on what the user selected, reload the tab, fetch the tools again, and carry on.
- Otherwise do not reload. Tell the user that the request needs the page to be loaded again, which would discard the unsaved edits and the selection, and ask them to save or revert the edits first. Do not do the work by clicking instead, and do not answer from what the screen shows.

## 5. What stays with the user

Saving changes to Salesforce and reverting them are the user's decisions: the tools prepare unsaved edits, and the user reviews them in the app and saves or reverts them. Do not press Save, revert the edits, or confirm the app's dialogs on the user's behalf. This holds when the request says to "change" or "make" something, and also when the user asks you to save or revert. Then tell the user that the edits are still unsaved, and that they save them, after reviewing them, with the Save button of the sheet in the Mashmatrix Sheet tab.
