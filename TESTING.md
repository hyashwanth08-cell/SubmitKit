# SubmitKit manual testing checklist

Use sample files, not real personal documents. Repeat in Chrome, Firefox, Safari and on a phone.

## General
- [ ] Page loads with no errors in the browser console (F12)
- [ ] Every menu link jumps to its section
- [ ] Theme button switches light/dark, and the choice survives a reload
- [ ] Tool cards work with mouse and keyboard (Tab, arrow keys)
- [ ] No sideways scrolling on a narrow phone screen
- [ ] GitHub link appears in the footer and opens your repository (after publishing)

## Image to PDF
- [ ] Create button is disabled with no images
- [ ] JPG, JPEG and PNG upload and show previews
- [ ] A portrait photo taken on a phone comes out upright
- [ ] A text file renamed to .jpg is rejected with a message
- [ ] Move up, Move down, Remove and Clear all work
- [ ] All page sizes and margins produce a PDF that opens

## Merge PDF
- [ ] Merge is disabled with fewer than two files
- [ ] File names, sizes and page counts are correct
- [ ] Output follows the order shown
- [ ] Filled form answers are still visible

## Split PDF
- [ ] `1-3, 5` extracts pages 1, 2, 3 and 5
- [ ] `0`, `3-1`, `abc` and a page past the end each show an error
- [ ] An empty box keeps the button disabled

## Rotate PDF
- [ ] Thumbnails appear, including when scrolling a long document
- [ ] Rotating with nothing selected shows a message
- [ ] Only selected pages are rotated in the download
- [ ] Select all, Select none, left, right and 180° work

## PDF Preview
- [ ] Page count is correct
- [ ] Previous, Next, page number box and arrow keys work
- [ ] "Preview result" opens a generated PDF

## Errors and privacy
- [ ] Empty, damaged, non-PDF and password-protected files show clear messages
- [ ] Dropping a file outside the upload area does not open it
- [ ] A large file shows a loading message
- [ ] In the Network tab (F12), adding and processing files sends no uploads
