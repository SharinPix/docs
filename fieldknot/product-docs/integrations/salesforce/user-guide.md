# User Guide

Once FieldKnot is set up in **Salesforce**, you're ready to start managing and completing jobs.

This guide explains how to create workers, assign jobs, and track progress in **Salesforce**, as well as how field workers use the **SharinPix Mobile App** to complete forms, capture photos, and share updates directly from the field.

## Manage Workers

Workers are the people who carry out jobs in the field. The **Workers** page lists all active workers with their SharinPix Worker Name, linked Contact and Owner.

<figure><img src="../../.gitbook/assets/manage worker list.png" alt=""><figcaption></figcaption></figure>

### Create a worker

1. In the **SharinPix FieldKnot App**, navigate to the **SharinPix Workers** tab.
2. Click **New**.
3. Enter the **SharinPix Worker Name** (required).
4. Complete any additional fields, if applicable.
5. Click **Save** to create the worker.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (6).png" alt=""><figcaption></figcaption></figure>

Once saved, the worker record also provides:

* **Link**: the worker's personal SharinPix link, which allows them to access their assigned jobs through the SharinPix mobile app.
* **UUID**: a read-only identifier for the worker in SharinPix.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (7).png" alt=""><figcaption></figcaption></figure>

{% hint style="danger" %}
**Important:** The worker link contains an access token. Share it only with the worker it belongs to.
{% endhint %}

### Assign jobs to a worker

In Salesforce, you can assign workers to a job either when creating a new job or afterward using the **Assignments** tab.

**Option 1: Assign a worker when creating a job**

1. Open the **SharinPix FieldKnot App** in Salesforce.
2. Navigate to the **SharinPix Jobs** tab.
3. Click **New** to create a job.
4. Enter the required **SharinPix Job Name**.
5. Fill in any additional details, such as the **Description**, **Due Date**, and **SharinPix Job Template**.
6. In the **SharinPix Worker** field, search for and select the worker you want to assign.
7. Click **Save** to create the job.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (10).png" alt=""><figcaption></figcaption></figure>

**Option 2: Assign a worker to an existing job**

1. Navigate to the **SharinPix Jobs** tab.
2. Open the job you want to assign.
3. Select the **Assignments** tab on the job record.
4. In the **SharinPix Job Assignments** section, click **New**.
5. Select the worker you want to assign to the job and save the assignment.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (11).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (13).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (12).png" alt=""><figcaption></figcaption></figure>

Once assigned, workers can access their jobs through the **SharinPix mobile app** using their personal worker link.

## Manage Jobs

The **SharinPix Jobs** tab displays a list of existing jobs in Salesforce. You can open any job to view its details or create a new one.

To create a job:

1. In the **SharinPix FieldKnot App**, navigate to the **SharinPix Jobs** tab.
2. Click **New**.
3. Enter the required **SharinPix Job Name** and any additional details, such as the description, due date, job template, and assigned worker.
4. Click **Save** to create the job.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (14).png" alt=""><figcaption></figcaption></figure>

### View a job record

1. In the **SharinPix Job App**, navigate to the **SharinPix Jobs** tab.
2. Select a job from the list to open its record.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (11) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (15).png" alt=""><figcaption></figcaption></figure>

The job record displays the following sections:

* **Job tab:** Displays the job's activities, including updates and information recorded from the field.
* **Assignments tab:** Shows the workers assigned to the job and allows you to add new assignments.
* **Line Items tab:** Displays the individual tasks or inspections associated with the job.
* **Details panel (right):** Shows the SharinPix Job Name, Description, Due Date, Location, SharinPix Worker, and SharinPix Job Template. You can edit these details directly from the panel.

The **Job** tab also includes an **Activity** section where you can review job updates recorded through SharinPix.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (16).png" alt=""><figcaption></figcaption></figure>

### View job line items

Line items are the individual tasks or inspections that make up a job, such as equipment to be inspected or maintained.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (17).png" alt=""><figcaption></figcaption></figure>

To view them, open a job from the **SharinPix Jobs** tab and select the **Line Items** tab. The list displays the line items associated with the job.

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (19).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Copy of DOC Mobile - 1920 x 1080 (18).png" alt=""><figcaption></figcaption></figure>

Click **New** to create a new job line item to the job.

### What's Next?

Now that you know how to manage workers and jobs in Salesforce, it's time to get your field workers started.

Follow these guides to install the SharinPix mobile app, access assigned jobs, and complete field activities.

<table data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><strong>SharinPix Mobile App</strong><br>Learn how to install the app and access your assigned jobs.</td></tr><tr><td><strong>Field Worker Guide</strong><br>Learn how to complete inspections, capture photos, add comments, and track job progress.</td></tr></tbody></table>

