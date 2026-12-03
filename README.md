# Mashmatrix Sheet plugin for ChatGPT

- [README (Japanese)](./README_ja.md)

A plugin that lets the ChatGPT desktop app work with [Mashmatrix Sheet](https://www.mashmatrix.com/) in a conversation. Ask in plain words, and ChatGPT works on the books and sheets you have open.

## What you can ask for

- Read the books, sheets, and records on screen, and answer questions about them.
- Open a book or switch to a sheet.
- Sort and filter the records of a sheet, and group its rows.
- Add and remove conditional formats, to color the records that meet a condition.
- Highlight or select the records you want to look at.
- Edit cell values in many records at once, including lookup columns. The edits stay unsaved until you press Save.

The plugin tells ChatGPT:

- which requests are for Mashmatrix Sheet,
- how to open Mashmatrix Sheet in the in-app browser,
- to work through the tools Mashmatrix Sheet provides, not by clicking the screen or reading its text,
- to leave Save and Revert to you.

## Requirements

- The ChatGPT desktop app.
- Mashmatrix Sheet 39.0 or later installed in your Salesforce org.
- **AI Agent Integration** turned on in the Mashmatrix Sheet admin console ("Allow AI agents in the browser to operate Mashmatrix Sheet (WebMCP)"). Ask your Salesforce administrator.

## Install

Use one of the two ways. Both start from **Plugins** in the sidebar of the ChatGPT desktop app.

### From this repository

Add this repository as a marketplace, then install **Mashmatrix Sheet** from it.

```text
mashmatrix/msmx-sheet-chatgpt-plugin
```

### From a ZIP file

Download `mashmatrix-sheet.zip` from the [latest release](https://github.com/mashmatrix/msmx-sheet-chatgpt-plugin/releases/latest) and upload it as a plugin archive.

To update, upload the ZIP file of the new release as a new version.

The upload is on the plugins screen of the ChatGPT (Work) view. The Codex view has no upload; add this repository as a marketplace there.

## Use

Ask ChatGPT about your records. For example:

- Sort the opportunities in my sheet by amount, largest first
- Highlight the opportunities closing this month that have no next step
- Change the close date of the selected rows, and leave saving to me

ChatGPT opens Mashmatrix Sheet in the in-app browser. When it cannot tell which Salesforce org to open, it asks you for the address. Sign in to Salesforce yourself when the login page appears.

## Notes

- Edited cells stay unsaved on screen until you press Save. ChatGPT does not press Save or Revert for you.
- When you have Mashmatrix Sheet open in a Lightning page, ChatGPT opens it again in a new tab and works there. What you selected or edited without saving in the Lightning page is not carried over.
- When the tools are not available in your org, ChatGPT tells you so and stops.

## License

[MIT](./LICENSE)
