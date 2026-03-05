# Use Your Own AI Provider for SharinPix Form AI Features

### Overview

{% hint style="info" %}
By default, the AI features of SharinPix Form, such as <a href="../overview-and-getting-started/generate-forms-with-ai.md" target="_blank">**Generate Forms with AI**</a> and <a href="../form-elements/form-features-magic-fill.md" target="_blank">**Magic Fill**</a>, run on SharinPix credentials. No setup is needed.

If your organization prefers to use its own AI account, you can connect an **OpenAI-compatible AI provider** with your own **API key**. SharinPix will then send the Form AI requests to your provider, using your key and the model you choose.

This article covers the following:

* [Before you start](use-your-own-ai-provider-for-sharinpix-form-ai-features.md#before-you-start)
* [How to configure your own AI provider](use-your-own-ai-provider-for-sharinpix-form-ai-features.md#configure-your-own-ai-provider)
* [How to update or replace the API key](use-your-own-ai-provider-for-sharinpix-form-ai-features.md#update-or-replace-the-api-key)
* [How to revert to SharinPix credentials](use-your-own-ai-provider-for-sharinpix-form-ai-features.md#revert-to-sharinpix-credentials)
* [Validation messages](use-your-own-ai-provider-for-sharinpix-form-ai-features.md#validation-messages)
{% endhint %}

### Before you start

You need the following three values from your AI provider:

| Value                    | Description                                                                                                                                                      |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AI provider hostname** | The OpenAI-compatible base URL of your provider, for example `https://api.openai.com/v1`. It must be an `https` URL and must not contain a username or password. |
| **AI provider model**    | The model identifier to use on that hostname, such as `gemini-2.5-flash` or `mistral-small`.                                                                     |
| **AI provider API key**  | The API key issued by your provider. It is sent to the provider as a Bearer token.                                                                               |

{% hint style="warning" %}
**Note:**

* The provider must be **OpenAI-compatible** and must support the **Responses API** (`/responses`). The form builder chat used by <a href="../overview-and-getting-started/generate-forms-with-ai.md" target="_blank">Generate Forms with AI</a> relies on it.
* All three values are required. A configuration in which only some fields are filled in is not accepted.
* Only a SharinPix administrator in your organization can save these settings.
{% endhint %}

### Configure your own AI provider

The AI provider settings are available in the **AI Provider** tab of the SharinPix settings. You can open this tab from either of the following places:

* The **SharinPix Settings** page in Salesforce (**App Launcher** > **SharinPix Settings**).
* The **Settings** page of the <a href="https://app.gitbook.com/s/2putv2B9RAZpym8daOH2/overview-of-the-sharinpix-administration-dashboard" target="_blank">SharinPix Administration Dashboard</a>.

<figure><img src="../.gitbook/assets/Copy of DOC SF - 1920 x 1080 (6).png" alt=""><figcaption></figcaption></figure>

#### 1. Open the AI Provider tab

Open the SharinPix settings and select the **AI Provider** tab.

#### 2. Enter the hostname

In the **AI provider hostname** field, enter the OpenAI-compatible base URL of your provider, for example `https://api.openai.com/v1`.

Any trailing `/` at the end of the URL is removed when the settings are saved.

#### 3. Enter the model

In the **AI provider model** field, enter the identifier of the model to use with that hostname, for example `gemini-2.5-flash` or `mistral-small`.

#### 4. Enter the API key

In **AI provider API key**, paste the API key provided by your AI provider.

#### 5. Save

Click **Save**. The message **Saved.** confirms that the configuration has been stored.

When you come back to the tab, the hostname and model are displayed, and the stored API key is shown masked (`*********************`).

Once saved, the AI features of SharinPix Form for your organization use your provider, your model, and your API key.

{% hint style="warning" %}
**What changes when you use your own provider:**

* **Generate Forms with AI** and **Magic Fill** send their requests to your hostname with your model.
* The **web search** that the form builder chat can use with SharinPix credentials is not available with a custom provider. The AI relies only on your prompt and the files you attach.
* Usage, billing, and rate limits are those of your own AI provider account.
{% endhint %}

### Update or replace the API key

* To **keep the stored key** while changing the model, leave the **AI provider API key** field as it is (masked) or empty, then click **Save**. An empty key field keeps the key that is already stored.
* To **replace the key**, click in the **AI provider API key** field, paste the new key, then click **Save**.

{% hint style="success" %}
If you change the **AI provider hostname**, you must enter the API key again. The stored key is cleared when the hostname changes, and the save is rejected until a key is entered.
{% endhint %}

### Revert to SharinPix credentials

To stop using your own provider:

1. Open the **AI Provider** tab.
2. Clear the **AI provider hostname**, **AI provider model**, and **AI provider API key** fields.
3. Click **Save**.

When all three fields are blank, the organization provider is removed, and the AI features of SharinPix Form use SharinPix credentials again.

### Validation messages

| Message                                              | What it means                                                                   |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Enter the hostname for this API key.**             | An API key was entered without a hostname. Fill in **AI provider hostname**.    |
| **Use an https URL without a username or password.** | The hostname is not a valid `https` URL, or it contains a username or password. |
| **Enter the model for this hostname.**               | A hostname was entered without a model. Fill in **AI provider model**.          |

### Security

{% hint style="warning" %}
**Note:**

* Your API key is stored **encrypted** by SharinPix and is shown masked in the settings once saved.
* AI requests are sent **from the user's browser** directly to your AI provider. To make this possible, the key is shared with the browsers of the users of your organization when they use a Form AI feature. We recommend using a **dedicated API key** for SharinPix, with usage or spending limits set on your provider's side.
{% endhint %}

{% hint style="success" %}
For any questions about using your own AI provider, please contact <a href="mailto:support@sharinpix.com" target="_blank">**support@sharinpix.com**</a>.
{% endhint %}
