# Form Features - Auto Tags

## Overview

{% hint style="info" %}
SharinPix Form questions that capture media can automatically tag every photo, video or file added through them. Tags can be fixed (static) or calculated with a formula from the answers in the form (dynamic), so the same question can tag photos differently depending on how the form is filled.

This configuration is available in the [SharinPix Form Template Editor](sharinpix-form-template-editor.md).<br>

This article covers the following:

* [Where to configure Auto Tags](form-features-auto-tags.md#where-to-configure-auto-tags)
* [How to configure fixed Auto Tags](form-features-auto-tags.md#configure-fixed-auto-tags)
* [How to configure Auto Tags with a formula](form-features-auto-tags.md#configure-auto-tags-with-a-formula)
* [How tags are combined](form-features-auto-tags.md#how-tags-are-combined)
* [Demo: Tag photos with the name of their section](form-features-auto-tags.md#demo-1-tag-photos-with-the-name-of-their-section)
* [Demo: Tag photos based on an answer](form-features-auto-tags.md#demo-2-tag-photos-based-on-an-answer)
{% endhint %}

{% hint style="warning" %}
**Prerequisite**

* Users capturing media on mobile must use the latest version of the **SharinPix Mobile App**.
* Users configuring the form need the **SharinPix Forms Admin** permission set.
{% endhint %}

## Getting Started

### Where to configure Auto Tags

Auto Tags are available on every question that can capture media:

| Question               | Where to find Auto Tags                                                    | Formula available |
| ---------------------- | -------------------------------------------------------------------------- | ----------------- |
| Capture                | **General** tab                                                            | Yes               |
| Text, Text Area, Radio | **Media** tab, after enabling **Enable media capture**                     | Yes               |
| Radio option           | Under the option, after enabling **Enforce media capture** for that option | No                |

<figure><img src="../.gitbook/assets/DOC SF - 1920 x 1080 (9) (3).png" alt=""><figcaption></figcaption></figure>

Auto Tags apply to media captured with the **SharinPix Mobile App** and to files uploaded from the web form.

{% hint style="info" %}
**Good to know**

Auto Tags used to be set inside the **Configure Mobile App** settings. Existing configurations have been moved to the new **Auto tags** field automatically. You do not need to configure them again.
{% endhint %}

### Configure fixed Auto Tags

Use fixed Auto Tags when every media captured by a question should get the same tags.

{% stepper %}
{% step %}
#### Open the form template

Open the form template in the **Form Template Editor**.
{% endstep %}

{% step %}
#### Select the media question

Select the question that captures media.
{% endstep %}

{% step %}
#### Open the relevant tab

Open the tab listed in the [table above](form-features-auto-tags.md#where-to-configure-auto-tags).
{% endstep %}

{% step %}
#### Select the tags

In **Auto tags**, select one or more tags from the list.
{% endstep %}

{% step %}
#### Save and activate

Save and activate the new template version.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/DOC SF - 1920 x 1080 (1) (5).png" alt=""><figcaption></figcaption></figure>



Every media captured or uploaded through this question is now tagged with the selected tags.

### Configure Auto Tags with a formula

Use the **Auto tags formula** field when the tags depend on the answers in the form, on the section the question is in, or on the parameters the form was launched with.

The formula must return **text**. To apply several tags, separate them with a semicolon (`;`).

| Formula returns   | Tags applied        |
| ----------------- | ------------------- |
| `"Roof"`          | Roof                |
| `"Roof;Exterior"` | Roof, Exterior      |
| `""` (empty)      | No tag from formula |

<figure><img src="../.gitbook/assets/DOC SF - 1920 x 1080 (2) (4).png" alt=""><figcaption></figcaption></figure>

#### Formula examples

<table data-search="false"><thead><tr><th>Goal</th><th>Formula</th></tr></thead><tbody><tr><td>Tag with the name of the section</td><td><mark style="color:red;"><code>label</code></mark></td></tr><tr><td>Tag depending on a Yes/No answer</td><td><mark style="color:red;"><code>IF(Damage.value = "Yes", "Damaged", "No Damage")</code></mark></td></tr><tr><td>Apply several tags depending on an answer</td><td><mark style="color:red;"><code>IF(Damage.value = "Yes", "Damaged;To Review", "No Damage")</code></mark></td></tr><tr><td>Tag with a parameter used to launch the form</td><td><mark style="color:red;"><code>form.params.site</code></mark></td></tr></tbody></table>

{% hint style="success" %}
**Tips:**

* The formula is calculated from the **section** the question is in. Questions of the same section are referenced by their API name, and <mark style="color:red;">`label`</mark> returns the label of the section.
* To reference a question on the main page from inside a section, use the <mark style="color:red;">`form.`</mark> prefix.
* All functions and operators are listed in [sharinpix-form-formula-functions-and-operators.md](sharinpix-form-formula-functions-and-operators.md "mention").
  * Fields and attributes you can reference are listed in [sharinpix-form-formula-fields-and-attributes.md](sharinpix-form-formula-fields-and-attributes.md "mention").
{% endhint %}

{% hint style="warning" %}
**Note:**

The formula must return text, not a list. Turn a multi-select or list value into text with <mark style="color:red;">`JOIN(list, ";")`</mark>.
{% endhint %}

If the formula contains an error, an error message appears on the question while the form is being filled out.

### How tags are combined

When media is captured, SharinPix applies all of the following tags together:

1. The tags returned by the **Auto tags formula**.
2. The fixed **Auto tags** of the question.
3. For a Radio question, the fixed **Auto tags** of the selected option.

Duplicate tags are applied once. Empty values and extra spaces around tag names are ignored.

{% hint style="warning" %}
**Note:**

* Tags are calculated when the media is captured or uploaded. If an answer changes afterwards, media already captured keeps its tags.
* A tag that does not exist yet is created automatically.
{% endhint %}

## Demo 1: Tag photos with the name of their section

In this example, a solar panel installation form has one section per area to document: **Roof**, **Inverter,** and **Electrical Panel**. Each section contains a Capture question. The goal is to tag each photo with the area it was taken in.

{% stepper %}
{% step %}
### Build the sections

Add a Section for each area and set its label, for example, **Roof**. Add a Capture question inside each section.

<figure><img src="../.gitbook/assets/DOC SF - 1920 x 1080 (8) (3).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Set the Auto tags formula

Select the Capture question and open the **General** tab. In the **Auto tags formula**, enter:

<mark style="color:red;">`label`</mark>

<figure><img src="../.gitbook/assets/DOC SF - 1920 x 1080 (7) (5).png" alt=""><figcaption></figcaption></figure>

{% hint style="success" %}
**Tip:**

The formula is the same for every section. Configure one section, then duplicate it and change only its label.
{% endhint %}
{% endstep %}

{% step %}
### Test the form

Open the form and capture photos in each section. Photos taken in the **Roof** section are tagged **Roof**, photos taken in the **Inverter** section are tagged **Inverter**, and so on.

{% hint style="info" %}
This also works for the [Repeated Section Element](../form-sections-and-repeated-sections/sharinpix-form-sections-and-repeated-sections-1.md). To set each repeated section apart, add the section number to the label, for example: <mark style="color:red;">`label + " " + index`</mark> returns **Roof 1**, **Roof 2**, and so on.
{% endhint %}
{% endstep %}
{% endstepper %}

## Demo 2: Tag photos based on an answer

In this example, a renovation inspection form asks **Is there any damage?**. Photos of the area must be tagged **Damaged** when the answer is **Yes**, and **No Damage** otherwise, so damaged areas can be filtered quickly in the album.

{% stepper %}
{% step %}
#### Add the questions

1. Add a Radio question **Is there any damage?** with the options **Yes** and **No**. Set its API name to <mark style="color:red;">`Damage`</mark>.
2. Add a Capture question **Photos of the area** below it.
{% endstep %}

{% step %}
#### Set the Auto tags formula

Select the Capture question and open the **General** tab. In **Auto tags formula**, enter:

<mark style="color:red;">`IF(Damage.value = "Yes", "Damaged", "No Damage")`</mark>

<figure><img src="../.gitbook/assets/DOC SF - 1920 x 1080 (6) (4).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Test the form

1. Answer **Yes** to **Is there any damage?** and capture a photo. The photo is tagged **Damaged**.
2. Answer **No** and capture another photo. The photo is tagged **No Damage**.

{% hint style="success" %}
**Tip:**

For this simple case, a formula is optional: enable **Enforce media capture** on the **Yes** and **No** options of the Radio question, and set the **Auto tags** of each option. Use a formula when the tags depend on several answers or on values that are not options.
{% endhint %}
{% endstep %}
{% endstepper %}

## Related articles

* [SharinPix Form Formula Functions and Operators](sharinpix-form-formula-functions-and-operators.md)
* [SharinPix Form Formula: Fields and Attributes](sharinpix-form-formula-fields-and-attributes.md)
* [Auto Tags](https://app.gitbook.com/s/5EvYRrLbUyvRh8o1jmMG/features/working-with-tags/auto-tags)
* [Mobile App Configuration In Form Template Editor](mobile-app-configuration-in-form-template-editor.md)

