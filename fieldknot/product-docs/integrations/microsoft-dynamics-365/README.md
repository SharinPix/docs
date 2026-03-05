---
description: Getting Started
icon: bolt
---

# Microsoft Dynamics 365

This guide walks you through the initial setup of FieldKnot in **Microsoft Dynamics 365**, from connecting it to SharinPix using a **SharinPix Secret URL** to opening the FieldKnot app.

Once the setup is complete, follow the [**User Guide**](user-guide.md) to learn how to manage workers, assign jobs, and complete field activities using the SharinPix mobile app.

## Before you begin

Make sure that:

* The FieldKnot solution is installed from the Microsoft Marketplace in your Microsoft Dynamics 365 organization.
* You have access to the **FieldKnot Setting** app in that organization.
* You can sign in as a **Microsoft Entra administrator** of your company. This is needed to grant SharinPix access to your Dataverse environment.
* Your field workers have the SharinPix mobile app on their smartphones. See [Install the SharinPix mobile app](user-guide.md#install-the-sharinpix-mobile-app).

## Connect FieldKnot to SharinPix

### Step 1: Start the setup in FieldKnot Setting

1. In Dynamics 365, open the **App Launcher** (the grid icon in the top-left corner).
2.  Select **FieldKnot Setting**.<br>

    <figure><img src="../../.gitbook/assets/figure-01-app-launcher-fieldknot-setting.png" alt=""><figcaption></figcaption></figure>
3. In the left navigation, under **Setting**, select **Secret URL Setting**. The status next to **SharinPix Secret URL** shows **Not configured**.
4. Select **Setup FieldKnot**.

<figure><img src="../../.gitbook/assets/1.png" alt=""><figcaption></figcaption></figure>

### Step 2: Register with SharinPix

1. On the **Register for SharinPix** page, check that the URL shown is your Dataverse environment, then select **Sign in with Microsoft**.
2. Pick your Microsoft Entra administrator account.
3. On the **Permissions requested** screen, review the permissions for **FieldKnot** (published by SharinPix) and select **Accept**.

<figure><img src="../../.gitbook/assets/2.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
FieldKnot only asks to sign in and read the user profile. Accepting grants SharinPix access to your Dataverse environment and creates your SharinPix organization.
{% endhint %}

### Step 3: Copy your SharinPix Secret URL

When the registration completes, SharinPix confirms that it can access your Dataverse environment and that your SharinPix organization is ready. Copy the Secret URL shown on the page.

{% hint style="warning" %}
Treat the Secret URL like a password. Anyone who has it can access your SharinPix data. Don't share it outside your IT or admin team.
{% endhint %}

<figure><img src="../../.gitbook/assets/5.png" alt=""><figcaption></figcaption></figure>

### Step 4: Enter the Secret URL in FieldKnot Setting

1. Go back to **Secret URL Setting** in the **FieldKnot Setting** app.
2. Paste the Secret URL into the text box.
3. Select **Save**. The status next to **SharinPix Secret URL** changes to **Configured**.

<figure><img src="../../.gitbook/assets/6.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/7.png" alt=""><figcaption></figcaption></figure>

If you need to update your Secret URL, repeat Steps 1 to 4 to get a new one. Then enter it in **Secret URL Setting** and select **Save**. This replaces the previously configured Secret URL.

### Step 5: Open the FieldKnot app

1. Open the **App Launcher**.
2.  Select **FieldKnot**.<br>

    <figure><img src="../../.gitbook/assets/figure-03-app-launcher-fieldknot.png" alt=""><figcaption></figcaption></figure>

The app opens with **Workers** and **Jobs** in the left navigation.

### What's Next?

Now that FieldKnot is connected to SharinPix, you're ready to start managing workers and jobs in Microsoft Dynamics 365.

Follow the [**Microsoft Dynamics 365 User Guide**](user-guide.md) to learn how to create workers, assign jobs, manage job details, and track progress directly from Dynamics 365.
