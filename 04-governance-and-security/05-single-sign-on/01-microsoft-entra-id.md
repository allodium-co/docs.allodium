---
title: Microsoft Entra ID
description: Register Allodium in Microsoft Entra ID and connect it in the accounts portal, with a certificate or a client secret.
order: 1
---

# Microsoft Entra ID

This guide connects your Microsoft Entra ID tenant, so your team signs in to
Allodium with their Microsoft work account. It takes about ten minutes.

## Before you begin

You need:

- an account admin login to the Allodium accounts portal;
- an Entra account that can register applications and grant admin consent in
  your tenant.

In the accounts portal, open **Settings → Identity provider** and, under
**Provider**, choose **Microsoft Entra ID**. Keep this page open: the steps
below copy values to and from it.

## 1. Register the app

In the [Microsoft Entra admin center](https://entra.microsoft.com), go to
**App registrations** and select **New registration**.

- **Name:** anything your users will recognize, such as `Allodium`.
- **Supported account types:** *Accounts in this organizational directory
  only* (single tenant).
- **Redirect URI:** choose the platform **Web**, then paste the redirect URI
  from the *Register Allodium* section of the Allodium page.

Select **Register**.

## 2. Copy the IDs into Allodium

On the new app registration's **Overview** page, copy:

| From Entra | Into the Allodium page |
| --- | --- |
| **Directory (tenant) ID** | **Directory (tenant) ID** |
| **Application (client) ID** | **Application (client) ID** |

Allodium works out everything else, such as the issuer and the endpoints, from
the tenant ID.

## 3. Grant admin consent

In the app registration, open **API permissions**. The default Microsoft Graph
permission, `User.Read`, is all Allodium needs. Select **Grant admin consent
for** *your organization*, and confirm.

If your tenant doesn't let users consent to apps themselves, this step is
required. Without it, users see "Need admin approval" when they sign in.

## 4. Choose how Allodium authenticates

Pick one. The certificate is recommended: there is no secret to store or
renew. See [certificate or key, or client secret](/docs/governance-and-security/single-sign-on#certificate-or-key-or-client-secret).

### Option A: certificate (recommended)

1. On the Allodium page, under **Client authentication**, keep
   **Certificate / key (recommended)** selected. Select **Download
   certificate**. You get a `.cer` file.
2. In the app registration, open **Certificates & secrets**, then the
   **Certificates** tab. Select **Upload certificate**, choose the `.cer` file,
   and select **Add**.
3. Check that the **Thumbprint** Entra lists for the certificate matches the
   **Thumbprint** on the Allodium page.
4. On the Allodium page, select **Connect identity provider**.

The certificate is self-signed and valid for ten years. If your tenant has a
policy that limits certificate lifetimes, Entra may refuse it. Use a client
secret instead.

### Option B: client secret

1. In the app registration, open **Certificates & secrets**, then the
   **Client secrets** tab. Select **New client secret**, give it a description,
   choose when it expires, and select **Add**.
2. Copy the secret's **Value** now: Entra shows it only once. Don't copy the
   **Secret ID**, which is a different value.
3. On the Allodium page, under **Client authentication**, choose **Client
   secret**. Paste the value into **Client secret**, and set **Secret expires
   on** to the date in Entra's **Expires** column.
4. Select **Connect identity provider**.

The page now shows **Microsoft Entra ID** as **Connected**.

## 5. Test it

Open a private browser window and go to the Allodium sign-in page. Select
**Microsoft Entra ID** and sign in with your Microsoft work account.

If your email address already has an Allodium login, you'll see "An account
with this email already exists". That means the connection works. See
[signing in with an existing Allodium login](/docs/governance-and-security/single-sign-on#signing-in-with-an-existing-allodium-login).

Next, link your login and turn passwords off: see
[require sign-in through your identity provider](/docs/governance-and-security/single-sign-on/require-sign-in-through-your-identity-provider).

## Replacing the client secret

The page warns you from 30 days before the secret expires. Entra accepts
several secrets on one app at once, so you can replace it without a gap:

1. Under **Certificates & secrets → Client secrets**, create a new client
   secret and copy its **Value**.
2. On the Allodium page, choose **Client secret**, paste the new value, enter
   its expiry date, and select **Save settings**.
3. Sign in through Entra to check it works.
4. In Entra, delete the old secret.

## Switching method

The redirect URI stays the same, so you only change the authentication.

- **From secret to certificate:** upload the certificate first (option A, steps
  1 to 3). Then, on the Allodium page, choose **Certificate / key
  (recommended)** and select **Save settings**. Once sign-in works, delete the
  client secret in Entra.
- **From certificate to secret:** create the secret first (option B), then
  enter it on the Allodium page and save. Once sign-in works, you can delete
  the certificate in Entra.

## Troubleshooting

**AADSTS50011: the redirect URI does not match.** Entra shows this on its own
sign-in page. The app registration doesn't have Allodium's redirect URI. Under
**Authentication**, add the redirect URI from the Allodium page, on the **Web**
platform, exactly as shown.

**AADSTS700027: the certificate is not registered on the application.** The
certificate isn't on this app registration: it was never uploaded, or it was
uploaded to a different app. The error quotes the thumbprint Allodium sent.
Compare it with the **Thumbprint** on the Allodium page, and upload the
certificate to the app whose client ID you entered.

**"Need admin approval".** Grant admin consent, as in
[step 3](#3-grant-admin-consent).

**The page refuses the directory (tenant) ID.** Enter the GUID from your app
registration's **Overview** page. `common`, `organizations` and `consumers`
aren't accepted, and neither is the tenant for personal Microsoft accounts:
Allodium connects to one organization's tenant.

**The client secret is refused, or sign-in fails with a secret.** Check you
pasted the secret's **Value**, not its **Secret ID**, and that it hasn't
expired in Entra.
