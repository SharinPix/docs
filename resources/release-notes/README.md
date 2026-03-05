---
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: false
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Winter '26 Release Notes

This release introduces Form Template Versioning, visual inspection capabilities with Plotted Sections, enhanced Rich Text and PDF generation, and dual-camera video recording. It also brings improvements to Salesforce integration, mobile data capture, image management, and overall performance and reliability.

## New Features

### SharinPix Forms

* [**Form Template Versioning**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-template-editor#work-with-form-template-versions) — Manage multiple versions of a Form Template while keeping each Form Response associated with the version used for submission.
* [**Plotted Sections**](https://docs.sharinpix.com/forms/form-elements/form-features-plotted-sections) — Place markers on sketches and automatically create linked repeated sections for visual inspections and location-based reporting.
* [**Annotation-Based Questions**](https://docs.sharinpix.com/forms/form-elements/form-features-plotted-sections#using-the-markers-annotation-type-in-formulas) — Display a different set of questions in Plotted Sections based on the annotation tool name or type.
* [**Rich Text Area Input**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-sections-and-repeated-sections-1) — Use Rich Text Areas as standalone form questions with formatting options.
  * [**Rich Text Area Merge Fields**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-sections-and-repeated-sections-1) — Reference dynamic values using merge fields in the Rich Text Area element.
  * [**Rich Text Area Image Grids**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-sections-and-repeated-sections-1) — Embed organized image grids using photos captured within a form.
* [**Record Datasets in Repeated Sections**](https://docs.sharinpix.com/forms/form-elements/form-features-use-dynamic-salesforce-data-with-record-datasets) — Automatically prefill repeated sections using existing Salesforce data.
* [**Web-Based PDF Form Filling**](https://docs.sharinpix.com/documentation/lightning-web-component/sharinpix-pdf-form-builder) — Fill PDF forms directly in the web interface and prepopulate fields with SharinPix Form data.
* [**Dark Mode for Form Themes**](https://docs.sharinpix.com/forms/form-elements/form-features-theme-customization#how-to-configure-dark-mode) — Enable dark mode for forms.
* [**Fullscreen Form Editor**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-template-editor) — Expand the Form Template Editor to fullscreen for a more focused form-building experience.

### Mobile App

* [**Dual Camera Video Recording**](https://docs.sharinpix.com/documentation/features/upload-images/sharinpix-video-capabilities) — Record video using the front and rear cameras simultaneously.
* [**Dual Camera Live Preview on Android**](https://docs.sharinpix.com/documentation/features/upload-images/sharinpix-video-capabilities) — Preview both camera views while recording in dual camera mode on supported Android devices.
* [**Checklist Upload Progress**](https://docs.sharinpix.com/documentation/mobile-app/sharinpix-mobile-app-checklist) — View image upload progress directly on checklist thumbnails to monitor synchronization.

### Salesforce Integration

* [**Merge Multiple PDFs**](https://docs.sharinpix.com/documentation/cookbook/merge-multiple-pdf-urls-into-a-single-merged-pdf-url) — Combine multiple PDF URLs into a single PDF using the `mergePdfUrls` Apex method or `MergePdfUrlAutomation` Salesforce Flow action.
* [**Programmatic Image Selection**](https://docs.sharinpix.com/documentation/cookbook/handle-image-selection-on-sharinpix-album-developer-oriented#setup) — Select or clear images in SharinPix Albums through custom events from Salesforce components.

### Core Platform

* [**Download Images as PDF**](https://docs.sharinpix.com/documentation/features/download-images/single-image-download-1) — Export one or multiple images directly into a PDF document.
* **AVIF Image Support** — View and render images in AVIF format.
* **PNG Image Export** — Export images in PNG format.

## Enhancements

### SharinPix Forms

* [**Form Template Editor Element Selection**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-template-editor) — Select all elements with the ability to Cut, Copy, Paste and Delete.
* **Voice-to-Form Input Highlighting** — Automatically highlight fields populated through voice input to make captured information easier to review.
* [**Formula Editor Autocomplete**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-formula-fields-and-attributes) — Improved formula suggestions for faster and easier configuration.
* [**Conditional Media Requirements**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-formula-functions-and-operators) — Use the new Media Required When formula to dynamically control when photos are mandatory.
* [**Plotted Section Prefill**](https://docs.sharinpix.com/forms/form-elements/form-features-plotted-sections) — Automatically position markers on sketches using existing Salesforce data.
* [**Plotted Section Navigation**](https://docs.sharinpix.com/forms/form-elements/form-features-plotted-sections) — Highlight linked sections when selecting markers, and vice versa, for easier navigation.
* [**Rich Text Image Information**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-sections-and-repeated-sections-1#demo-inserting-an-image-grid) — Include image titles and descriptions in Rich Text image grids.
* [**Flexible Repeated Section Layouts**](https://docs.sharinpix.com/forms/form-pdf-configuration/pdf-view-for-repeated-questions) — Configure repeated sections to appear differently in forms and PDFs, including inline, table, and plotted layouts.
* [**Full-Width Form Layouts**](https://docs.sharinpix.com/forms/form-elements/sharinpix-form-template-editor) — Sections and tables can now use the full available screen width.
* [**Improved PDF Table Rendering**](https://docs.sharinpix.com/forms/form-elements/form-features-table) — Render tables in generated PDFs while automatically excluding empty or fully hidden columns.
* [**Full-Width Sketches and Plotted Sections in PDFs**](https://docs.sharinpix.com/forms/form-elements/form-features-plotted-sections) — Use the available page width to display sketches and plotted sections more clearly.
* [**Rich Text Area PDF Rendering**](https://app.gitbook.com/s/rRD1Xcn9HtKcyfQ9Ghyk/form-elements/sharinpix-form-sections-and-repeated-sections-1) — Improved splitting of rich text content across PDF pages for better readability.
* **Optimized PDF File Size** — Reduced the size of generated PDF documents.
* [**Spacer Background Colors**](https://docs.sharinpix.com/forms/form-elements/form-features-spacer-element#configuration-options) — Configure background colors for Spacer elements to create more flexible form layouts.
* [**Manual Salesforce Synchronization Retry**](https://docs.sharinpix.com/forms/salesforce-integration/sharinpix-form-response) — Retry Form Response synchronization and related-record creation directly from the Admin dashboard using Upsert on Salesforce.
* [**Extended Form Response Error Messages**](https://docs.sharinpix.com/forms/salesforce-integration/sharinpix-form-response#fields-and-relationships) — Increased `sharinpix__ErrorMessages__c` to 50,000 characters to retain more detailed Salesforce synchronization errors.
* [**AI Form Generation Attachment Warning**](https://docs.sharinpix.com/forms/overview-and-getting-started/generate-forms-with-ai) — Display a warning when large attachments are used with Work with AI.
* **Increase Salesforce Record Mapping Field Size** — Increased the supported field length for larger Salesforce record mappings.

### Mobile App

* [**Configurable Camera Aspect Ratio**](https://docs.sharinpix.com/documentation/mobile-app/sharinpix-mobile-app-global-configuration#configure-the-aspect_ratio-parameter) — Configure camera capture ratios, such as 9:16 or 4:3, to suit different field requirements.
* Icon Update — Replaced the Exit icon with a standard Back button for a more familiar navigation experience.
* [**Auto File Export Configuration**](https://docs.sharinpix.com/forms/form-elements/mobile-app-configuration-in-form-template-editor) — A new configuration option has been added to the Mobile App Configuration to automatically save photos captured during form filling to the user's device gallery.

### Salesforce Integration

* [**Automatic Error Notifications**](https://docs.sharinpix.com/documentation/access-and-security/notification-settings) — Subscribe to email notifications for technical failures, including unsuccessful Form Response synchronization and media import errors.
* [**Offline Record Dataset Control**](https://docs.sharinpix.com/forms/salesforce-integration/record-datasets#flow-input-parameters) — Choose which Record Datasets are prepared for offline use in the mobile app.
* [**Updated SharinPix Settings Page**](https://docs.sharinpix.com/documentation/access-and-security/notification-settings#open-the-notifications-tab) — Improved access to Organization, Mobile App Configuration, and Notification settings.

### Core Platform

* [**Tag Actions for Media Imports**](https://docs.sharinpix.com/documentation/cookbook/sharinpix-media-import-feature#overview) — Configure whether tag actions should be triggered when importing media.
* [**Tags During Image Upload**](https://docs.sharinpix.com/documentation/cookbook/utils-methods#uploadfromurl_2) — Specify tags directly when uploading images using the `uploadFromUrl` utility method.
* [**Tags During Image and Album Duplication**](https://docs.sharinpix.com/documentation/cookbook/utils-methods#duplicatealbum-with-additional-tags) — Apply tags directly when duplicating images or albums through the API.
* **Improved Thumbnail Tag Loading** — Reduced delays when displaying tags on image thumbnails.
* **Clearer Sorting Icons** — Updated sorting icons to make their meaning easier to understand.
* [**SharinPix Map Compatibility**](https://docs.sharinpix.com/documentation/lightning-web-component/sharinpix-map) — Added a compatibility workaround for the Google Maps Drawing API deprecation.

## Bug Fixes

### SharinPix Forms

* **Large Dataset Loading** — Fixed an issue where forms using large datasets could remain stuck on an infinite loading screen.
* **Form Relaunch Token Expiry** — Fixed tokens expiring when locally saved forms were reopened after several hours.
* **Duplicate Salesforce Records** — Added verification to prevent duplicate record creation when retrying Upsert on Salesforce operations.
* **Nested Record Creation** — Fixed Salesforce record creation from nested repeated sections within a section.
* **Object Query Namespace** — Fixed prefill and synchronization issues when custom objects shared names with internal SharinPix objects.
* **Dataset Display Values** — Fixed hidden dependent dataset fields submitting Salesforce record IDs instead of configured display values.
* **Checkbox Prefill** — Fixed checkbox values appearing incorrectly when prefilling forms.
* **Form Template Activation** — Prevented unsaved templates from being activated and unchanged templates from being saved.
* **Deleted Draft Images** — Fixed deleted photos from in-progress forms being included in submitted answer albums.
* **Plotted Section Backgrounds** — Fixed blank sketch backgrounds when opening configured Plotted Sections.
* **Sketch Backgrounds on Android** — Fixed background images failing to load in sketch elements.
* **Mobile Capture Settings** — Fixed image preview and upload confirmation settings not being applied correctly.
* **PDF Generation Reliability** — Fixed forms getting stuck during PDF generation or generating PDFs before uploaded images were ready.
* **PDF Image Layouts** — Fixed cropped, split, or overlapping images in generated PDF documents.
* **PDF Table Visibility** — Fixed conditional table rows not following configured visibility rules in PDFs.
* **Comparison Images in PDFs** — Fixed before-and-after images not rendering correctly in generated documents.
* **PDFs from Related Albums** — Fixed errors when generating PDFs using selected images across multiple related albums.

### Mobile App

* **Synchronization Screen Freeze** — Fixed cases where the mobile app could remain stuck on the synchronization screen.
* **Geolocation Form Submission** — Fixed crashes when submitting forms containing geolocation fields.
* **Dual Camera Black Screen** — Fixed a black screen issue during dual camera capture.
* **Post-Submission Navigation** — Fixed navigation returning users to the synchronization screen instead of the configured exit page.
* **Salesforce Field Service Navigation** — Fixed redirection back to the Salesforce Field Service Mobile App after completing tasks in SharinPix.

### Drawing & Annotation

* **Save Button Visibility** — Fixed annotation menus obscuring the Save button.
* **Arrow Annotation Tools** — Fixed issues when creating Plotted Sections with arrow tools or using arrows without text.
* **Plotted Section Deletion** — Fixed marker deletion so the corresponding repeated section is also removed.

### Salesforce Integration

* **Copy to Clipboard** — Fixed clipboard operations failing or retaining previous values when Open preview in new tab was enabled.

### Core Platform

* **Media Import Filenames** — Fixed import failures caused by blank or unusual filenames.
* **Processing Reliability** — Fixed intermittent processing failures caused by memory limits.
* [**Tag Filter Configuration**](https://docs.sharinpix.com/documentation/features/working-with-tags/filter-albums-by-tags-tag-filter) — Fixed empty settings remaining after tag-filter permissions were removed.

## Breaking Changes

### SharinPix Forms

* [**Conditional Visibility — Hidden Field Submission**](https://docs.sharinpix.com/forms/form-elements/form-features-conditional-visibility#submit-answer-even-when-hidden) — Fields hidden by conditional visibility no longer submit previously entered values by default. Enable **Include hidden answer** in the field configuration if hidden values must be retained and submitted to Salesforce.

{% hint style="warning" %}
**Note:**

Latest Version containing the above Bug Fixes and New Features:

* SharinPix Mobile App: 2.7.21308
* SharinPix on Salesforce App Exchange: v1.421
{% endhint %}
