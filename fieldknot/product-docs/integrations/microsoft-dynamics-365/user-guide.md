# User Guide

Once FieldKnot is set up in **Microsoft Dynamics 365**, you're ready to start managing and completing jobs.

This guide explains how to create workers, assign jobs, and track progress in **Microsoft Dynamics 365**, as well as how field workers use the **SharinPix mobile app** to complete forms, capture photos, and share updates directly from the field.

## Manage workers

Workers are the people who carry out jobs in the field. The **Workers** page lists all active workers with their SharinPix Worker Name, linked Contact and Owner.

<figure><img src="../../.gitbook/assets/figure-04-workers-page.png" alt=""><figcaption></figcaption></figure>

### Create a worker

1. In the left navigation, select **Workers**.
2. Select **New**.
3. Enter the **SharinPix Worker Name** (required).
4. Optionally, select a **Contact** to link the worker to an existing Dynamics 365 contact.
5. Check that **Owner** is set, then select **Save**.

Once saved, the worker record also shows:

* **Link**: the worker's personal SharinPix link, which opens the SharinPix app with that worker's jobs.
* **UUID**: a read-only identifier for the worker in SharinPix.

{% hint style="warning" %}
The worker link contains an access token. Share it only with the worker it belongs to.
{% endhint %}

### Assign jobs to a worker

A worker can have several jobs. In the **Active Jobs** section of the worker record, select **New Job** to create a job for that worker, or **Add Existing Job** to assign a job that already exists.

<figure><img src="../../.gitbook/assets/figure-05-worker-record.png" alt=""><figcaption></figcaption></figure>

## Manage jobs

The **Jobs** page lists all active jobs with their SharinPix Job Name, Due Date, Job Template Name and Created On date. To create a job, select **Jobs** in the left navigation, then select **New**.

<figure><img src="../../.gitbook/assets/figure-06-jobs-page.png" alt=""><figcaption></figcaption></figure>

### View a job record

Open a job from the **Jobs** page or from the **Active Jobs** section of a worker record. The **General** tab has two areas:

* **Job details** (left): SharinPix Job Name (required), Description, Due Date, SharinPix Worker (the worker assigned to the job) and Job Template Name.
* **SharinPix panel** (right): the job name and due date, plus a **Line Items** tab and an **Activity** tab. The Line Items tab lists each line item with its status, such as _Not Started_ or _In Progress_. Use the search box to find a specific line item.

<figure><img src="../../.gitbook/assets/figure-07-job-record.png" alt=""><figcaption></figcaption></figure>

### View job line items

Line items are the individual items that make up a job, for example, pieces of equipment to inspect. To see them, open the **Job Line Items** tab on the job record. The list shows each line item's Name and Created On date.

Select **New Job Line Item** to create one, or **Add Existing Job Line Item** to add one that already exists.

<figure><img src="../../.gitbook/assets/figure-08-job-line-items.png" alt=""><figcaption></figcaption></figure>

### What's Next?

Now that you know how to manage workers and jobs in Microsoft Dynamics 365, it's time to get your field workers started.

Follow these guides to install the SharinPix mobile app, access assigned jobs, and complete field activities.

<table data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><strong>SharinPix Mobile App</strong><br>Learn how to install the app and access your assigned jobs.</td></tr><tr><td><strong>Field Worker Guide</strong><br>Learn how to complete inspections, capture photos, add comments, and track job progress.</td></tr></tbody></table>

