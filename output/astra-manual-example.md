# Astra review and proposed Breeze admin manual

Reviewed: 16 November 2026
Reference: output/pdf/admin-manual.pdf, seven physical pages in the current export.
Purpose: a text-only review and replacement-copy example for Sol. This file does not change the official PDF or the application.

## Instructions for Sol

Keep the existing visual direction: A4 portrait, navy headings, orange step numbers, white background, generous margins and restrained screenshot frames. The manual is visually approachable. It needs clearer instructions and more consistent examples, rather than a new identity.

The client-facing draft below describes the current local implementation. The new image picker and recent editor refinements were completed locally. Confirm the released client interface before making a final live-site handover PDF. Do not deploy the application as part of this document task.

The owner's workflow is to import separate pages manually. Produce replacement/additional pages separately when asked; do not overwrite or merge the official manual without a new instruction.

### Fix these before the client receives it

1. **Remove the duplicate and correct the sequence.** Physical pages 3 and 4 are identical mobile-menu pages, both numbered 3. The current footer sequence is 1, 2, 3, 3, 4, 6, 5. Keep this topic order: sign in; workspace; mobile menu; Homepage editing; changing images; managing reviews. Number the final assembled pages consecutively.
2. **Show the missing action in the Homepage example.** The screenshot starts on `1. Hero`, but the following example edits the Heating & cooling heading. Tell the reader to choose `2. Heating & cooling` before discussing that heading.
3. **Present image sources as alternatives.** Uploading and choosing from the library are two ways to complete the same step. They should be `Option A` and `Option B` under `Choose your photo`, not consecutive required steps 2 and 3.
4. **Explain that edits are not saved automatically.** `Your draft` can show unsaved changes. Define `Save draft`, `Publish changes` and `Live on website`, and tell the client to save before switching pages or closing the editor. Publishing applies all current edits to the selected page, not only the field they last touched.
5. **Add one short remembered-sign-in note.** Returning in the same browser can open the editor without a code. Signing out, clearing browser data, using another browser/device or an expired session can require another code. The current implementation uses 30 idle days / 90 total days; exact limits are not needed in the introductory client copy.
6. **Refresh the workspace screenshot.** The overview still shows the removed `Draft preview` badge. Show the current preview controls and the fixed bottom publishing bar. Use callouts for navigation, editing, preview and the save/publish area.
7. **Improve screenshots where they teach an action.** Several enlarged button crops are soft: the Homepage preview toggles are about 57-58 effective pixels per inch; `+ Add review` is about 66. Capture sharper source images and avoid enlarging tiny crops. The desktop overview has more pixels, but its labels become too small when the whole interface is reduced onto the page. Use it for orientation, then use readable detail crops for instructions.
8. **Restore context to the review examples.** Show a complete review row with its name, star and arrows. The current crop of three sets of icons does not clearly show which review each set belongs to. Include the optional Homepage excerpt field if the text explains it.
9. **Use one body typeface and emphasis pattern.** Most pages use Segoe UI at about 11 pt; the Homepage's edited body copy uses Myriad Pro at 12 pt. Standardize the typeface, body size, line spacing and bold UI labels. Use bold for control names, not long blocks of prose. Avoid awkward automatic word splits such as `addition-al` on the mobile page.
10. **Make the PDF useful on screen.** Add explicit clickable links for the admin URL and support email. The current export has no embedded link annotations; some viewers may detect the addresses automatically, but the PDF itself should provide them.

### Editorial details

- Use the exact labels the client sees, including `Client`, `Reviews`, `Business details`, `Show this review` and `Use image`.
- Explain that `Client page` in the review preview means the public Reviews page.
- Explain that a star selects a Homepage favorite; it does not change a customer's rating.
- Explain that hiding a favorite also removes its star. Showing it again does not automatically make it a favorite again.
- Use `removing a review` when referring to the `Remove review` button. Do not imply that the client has a restore-from-history feature. Publication history is retained internally, but the editor has no general undo-history interface.
- Define a hero image as the large banner photo at the top of a page. A crop preview shows how an image fills the space; it is not a cropping or repositioning tool.
- Explain image descriptions in ordinary language. Avoid making the decorative checkbox sound like a way to bypass a required field.
- Keep the Homepage artwork exception: the Homepage hero photo is fixed; the shared picker applies to editable images on other pages.
- Support belongs in the workspace guide as well as the login help. Include the existing email/phone at the bottom of the sidebar; do not invent contact information.
- On mobile, include `Edit content`, `Preview`, `Expand preview` and `Cancel preview`, not only opening the navigation menu.

### Layout guidance

The six topics below are the intended reading order, not a requirement to force every topic onto exactly one page. Preserve readable body text and useful screenshot sizes. If the images or reviews topic needs an extra page, split it cleanly and renumber the final assembly. Do not shrink text to fit.

Keep short action paragraphs beside the relevant image. Leave enough surrounding interface in a crop to show where the control lives. Each screenshot should answer a specific question: where to click, what to choose or how to confirm the result. Remove browser tabs and addresses from crops. Reuse the existing orange annotation style sparingly.

For image replacement, show the two source tabs together, then a selected thumbnail and the `Cancel` / `Use image` footer. A separate close-up of the banner crop can explain why a wide photo works better. No new graphics are supplied in this file.

For review management, separate adding/editing, favorites and hiding/removing into small sections. The button names should be easy to scan. The current generous white space on the mobile page is acceptable; correct grouping matters more than filling every area.

Before export, verify all links, numbering, current UI labels, legibility at normal A4 size and mobile PDF viewing. Keep text selectable. Treat the examples below as client-facing copy; the instructions above are for Sol and must not appear in the client's manual.

---

# Proposed client-facing copy

## 1. Sign in to your website

Open your admin page to manage your website content.

### 1. Open the admin page

Type this address into your browser's address bar and press **Enter**:

**https://www.breezehc.com/admin**

You can bookmark this address for next time.

### 2. Request a verification code

If the sign-in screen appears, enter the email address approved for your Breeze admin access. Select **Send verification code**.

### 3. Check your email

Look for an email from **Breeze admin**, sent by **verification@nikodola.com**. Check your Inbox and Spam folder.

### 4. Enter the code

Return to the browser where you requested the code. Enter the six-digit code and select **Verify and sign in**.

The code expires after 10 minutes and can be used once.

**Returning later:** Your usual browser may keep you signed in and open the editor straight away. A new code may be needed after signing out, clearing browser data, changing browser or device, or when your session expires.

**Code missing?** Check the email address and Spam folder. When **Resend code** becomes available, request a fresh code and use the latest one. For help, contact **nikodola@gmail.com**.

---

## 2. Your admin workspace

After signing in, the **Homepage** opens automatically.

### Choose a page

On a desktop computer, the sidebar is on the left. Under **Pages**, select the page you want to edit. Expand a group such as **Client** to see its pages, or use **Search pages** to find one quickly.

### Edit and preview

The selected page opens in the main workspace. Edit its content in the **Content** panel and check the result in **Preview**.

**Your draft** shows your working copy, including unsaved edits. **Published** shows the saved published version for comparison. Previewing does not save your changes.

### Understand the bottom bar

Your edits are not saved automatically. The bottom bar stays visible as you scroll:

- **Unsaved changes:** your latest edits are only in the editor.
- **Save draft:** keeps your changes for later without updating the public website.
- **Publish changes:** saves and publishes all your current edits to the selected page.
- **Live on website:** confirms that the published version is visible on the website.

Save before switching pages, closing the editor or signing out. Save and publish buttons become available when there is something to save or publish; they can also be temporarily unavailable while an operation is running.

### Business details, legal pages and help

Under **Other**, open **Business details** to manage the phone number, public email, address, directions link, social profiles and shared website text.

Expand **Legal** to open **Privacy Policy** or **Terms and Conditions**.

Support contact information is at the bottom of the sidebar. Scroll down to find it if you need help or want to report a problem: **nikodola@gmail.com** or **+389 74 222 858**.

---

## 3. Using the menu on mobile

On a phone or smaller screen, open the navigation from the top-right corner.

### 1. Open the menu

Tap the three-line menu icon. The menu contains the same pages as the desktop sidebar.

### 2. Choose a page

Tap a page name to open it. Tap the arrow beside a group to see more pages. You can also use **Search pages**.

Scroll within the menu to see additional pages and the support contact information. Tap **X** to close it.

### 3. Switch between editing and previewing

Use **Edit content** to work on the page and **Preview** to see the result.

Tap **Expand preview** for a full-screen preview. Tap **Cancel preview** to return to the editor; this keeps your edits.

Use the bottom **Save draft** or **Publish changes** controls when you are ready.

---

## 4. Editing the Homepage

Choose a section, edit its content, preview the result, then save or publish.

### 1. Choose a section

The Homepage contains several sections. **1. Hero** is selected when it first opens.

Click **Select Section** to open the list, or type to search. For this example, choose **2. Heating & cooling**.

### 2. Edit text and heading colors

Click inside the heading and edit the text. To change the color of particular words, select those words and choose **Orange** or **Default**. Default restores the normal dark text color.

Press **Enter** to add a line break. You can also edit the introduction and service-card text in the fields below. Use the same approach for other editable sections.

### 3. Preview your changes

Choose **Your draft** to see your current edits. Choose **Published** to compare them with the saved published version.

Check **Desktop**, **Tablet** and **Mobile**, and use **Expand preview** for a larger view.

### 4. Save a draft or publish

Choose **Save draft** to keep your changes private, or **Publish changes** to update the website. Publishing includes all your current Homepage edits, including changes in other sections.

Wait for **Live on website**, then select **View website** to check the result.

**Remember:** Previewing does not save your changes. The Homepage hero artwork is fixed; editable photos on other pages use the image picker explained next.

---

## 5. Changing images

A hero image is the large banner photo at the top of a page. This example changes the Reviews page banner. Other editable images use the same picker.

### 1. Open the image picker

In the sidebar, expand **Client** and select **Reviews**.

Open **Reviews page hero, headings and search settings**. Scroll to **Hero image**, then select **Replace hero image**.

### 2. Choose your photo - use either option

**Option A: Upload from device**

Choose **Upload from device**, then drag one photo into the upload area or select **Browse files**.

Use a JPEG, PNG, WebP or AVIF file up to 10 MB. Wait for the upload and checks to finish. The new photo is selected automatically.

**Option B: Choose from library**

Choose **Choose from library** to reuse a photo. Search by name or description and click its thumbnail.

**Uploaded images** contains your uploads. **Website images** contains the existing site photos. A checkmark shows your selection.

### 3. Check and apply the selection

Look at **Selected image**. Use a wide photo for a banner: the site fills the banner area and may hide some of the edges. Check the result on different screen sizes.

For an uploaded photo, use **Image description** to briefly describe what it shows, for example, "Breeze technician checking an outdoor unit." Mark it **Decorative image** only when it adds no information that needs a description.

Select **Use image** to apply the photo to your editor, or **Cancel** to keep the existing photo. An uploaded file stays in the library if you cancel.

### 4. Preview, save and publish

Check **Your draft** on **Desktop**, **Tablet** and **Mobile**. **Use image** does not save or publish the page.

Choose **Save draft** to keep your edits private, or **Publish changes** to publish all your current edits to this page, including its image. Wait for **Live on website**.

---

## 6. Managing reviews

Open **Client > Reviews** to manage the feedback shown on the public Reviews page and choose up to three Homepage favorites.

### 1. Add or edit a review

Select **+ Add review**, or click an existing reviewer's name to open it.

Fill in **Reviewer name** and **Full review** using the client's original wording. Leave **Show this review** checked to display the entry after publishing.

Use **Homepage excerpt (optional)** for a shorter extract from the same review. Leave it blank to use the full review on the Homepage. The public Reviews page uses **Full review**.

### 2. Choose Homepage favorites

Click the **star** beside a visible review to feature it on the Homepage. A filled star means it is selected. The star chooses a favorite; it does not change the customer's rating.

You can select up to **three** favorites. If all three places are used, click a filled star to free a place before choosing another review.

Use the **up and down arrows** beside starred reviews to change their order. Favorites also appear first on the public Reviews page.

### 3. Hide or remove a review

**Hide:** Uncheck **Show this review**. The entry stays in your library but will be hidden from the website after publishing. Hiding also removes its Homepage star. If you show it again later, star it again if you want it featured.

**Remove:** Open the review, select **Remove review** and confirm. This removes the entry from the draft. Publish to apply the removal to the website.

### 4. Preview and publish

In **Your draft**, use **Client page** to preview the public Reviews page and **Homepage favorites** to preview the selected Homepage reviews.

Select **Save draft** to keep your edits private, or **Publish changes** to publish the Reviews changes, including favorites. Wait for **Live on website**.

The library supports up to 50 reviews. Add only genuine client feedback that you have permission to display.

---

## Optional small help box for the final layout

Use this only if it fits without crowding the main instructions. A separate short help page is another option.

**Made an unsaved mistake?** Use **Discard changes** to return to the saved draft. This discards all unsaved edits to the selected page.

**Publication still pending or showing an error?** Follow the message in the editor. **Check status** appears with an operation error. **Publishing details** may offer **Retry website update**. If you are unsure, send a screenshot of the message to **nikodola@gmail.com** before making further changes.

**Need help with an image?** Choose a supported file under 10 MB. If it is rejected, try a smaller still image. For a banner, choose a wide photo with important details away from the edges.

---

## Completion notes for the handoff

- The official PDF was reviewed visually, including all seven physical pages. Its duplicate mobile pages were also compared by rendered pixels and were identical.
- Application labels and behavior were checked against the current local login, editor, image-picker and review source. This was a document review, not a new production deployment check.
- The proposed copy is a draft for the owner to review. It adds no application features or guarantees of undo, image cropping, automatic saving or automatic review imports.
