---
title: Okta
description: Create an Allodium app integration in Okta and connect it in the accounts portal, with a public key or a client secret.
order: 2
---

# Okta

This guide connects your Okta org, so your team signs in to Allodium with their
Okta account. It takes about ten minutes.

## Before you begin

You need:

- an account admin login to the Allodium accounts portal;
- an Okta admin account that can create app integrations and assign them to
  users.

In the accounts portal, open **Settings → Identity provider** and, under
**Provider**, choose **Okta**. Keep this page open: the steps below copy values
to and from it.

## 1. Create the app integration

In the Okta Admin Console, go to **Applications → Applications** and select
**Create App Integration**. Choose:

- **Sign-in method:** *OIDC - OpenID Connect*;
- **Application type:** *Web Application*.

Select **Next**, then fill in the form:

- **App integration name:** anything your users will recognize, such as
  `Allodium`.
- **Client definition**, if your form has it: **Use Okta-generated client ID**.
- **Grant type:** **Authorization Code** only.
- **Proof of possession:** leave **Require Demonstrating Proof of Possession
  (DPoP)** unchecked.
- **Sign-in redirect URIs:** remove the example value and paste the redirect
  URI from the *Register Allodium* section of the Allodium page.
- **Sign-out redirect URIs:** remove the example value and leave it empty.
- **Trusted Origins:** leave empty.
- **Assignments:** allow everyone in your organization, or limit access to the
  groups who should sign in to Allodium.

Select **Save**.

## 2. Turn off the consent screen

On the app's **General** tab, edit **General Settings**. If **User consent →
Require consent** is checked, uncheck it and save. With it on, each user sees
an Okta consent screen the first time they sign in.

## 3. Copy the IDs into Allodium

| From Okta | Into the Allodium page |
| --- | --- |
| Your **Okta domain**, such as `acme.okta.com` | **Okta domain** |
| **Client ID**, on the app's **General** tab under **Client Credentials** | **Client ID** |

The Okta domain is your org's address. The Admin Console runs at a different
address, with `-admin` in it, such as `acme-admin.okta.com`. If you paste that,
or a URL copied from the Admin Console, the page turns it into your org's
domain.

The domain must end in `okta.com`, `okta-emea.com` or `oktapreview.com`. A
custom domain, such as `login.acme.com`, isn't accepted: enter your org's Okta
domain instead.

Allodium works out everything else, such as the issuer and the endpoints, from
the domain.

## 4. Choose how Allodium authenticates

Pick one. The key URL is recommended: there is no secret to store or renew, and
Okta follows changes to Allodium's key by itself. See
[certificate or key, or client secret](/docs/governance-and-security/single-sign-on#certificate-or-key-or-client-secret).

All three options are set on the app's **General** tab: under **Client
Credentials**, select **Edit**.

### Option A: public key from a URL (recommended)

1. On the Allodium page, under **Client authentication**, keep
   **Certificate / key (recommended)** selected, and copy the public key URL
   it shows.
2. In Okta, set **Client authentication** to **Public key / Private key**.
3. Under **Public key configuration**, choose **Use a URL to fetch keys
   dynamically**, and paste the URL. Select **Save**.
4. Leave **ID Token Encryption** set to **None**.
5. On the Allodium page, select **Connect identity provider**.

### Option B: public key saved in Okta

Use this only if your organization doesn't let Okta fetch keys from a URL.
Unlike the URL, a saved key doesn't follow changes to Allodium's key.

1. On the Allodium page, keep **Certificate / key (recommended)** selected, and
   copy the public key below the URL.
2. In Okta, set **Client authentication** to **Public key / Private key**.
3. Under **Public key configuration**, choose **Save keys in Okta**, select
   **Add key**, paste the key, and select **Done**. Then select **Save**.
4. Leave **ID Token Encryption** set to **None**.
5. On the Allodium page, select **Connect identity provider**.

### Option C: client secret

1. In Okta, set **Client authentication** to **Client secret**, and select
   **Save**. Copy the secret from the **Client Secrets** section.
2. On the Allodium page, under **Client authentication**, choose **Client
   secret**, and paste it into **Client secret**.
3. Set **Secret expires on**. Okta doesn't put an expiry date on client
   secrets, but the page needs one: enter the date by which your
   organization's policy says the secret must be replaced. The page warns you
   from 30 days before.
4. Select **Connect identity provider**.

The page now shows **Okta** as **Connected**.

## 5. Test it

Open a private browser window and go to the Allodium sign-in page. Select
**Okta** and sign in with an Okta account that is assigned to the app.

If your email address already has an Allodium login, you'll see "An account
with this email already exists". That means the connection works. See
[signing in with an existing Allodium login](/docs/governance-and-security/single-sign-on#signing-in-with-an-existing-allodium-login).

Next, link your login and turn passwords off: see
[require sign-in through your identity provider](/docs/governance-and-security/single-sign-on/require-sign-in-through-your-identity-provider).

## Replacing the client secret

Okta keeps up to two client secrets on an app, so you can replace one without a
gap:

1. On the app's **General** tab, under **Client Secrets**, select **Generate
   new secret** and copy it.
2. On the Allodium page, choose **Client secret**, paste the new secret, enter
   its new replacement date, and select **Save settings**.
3. Sign in through Okta to check it works.
4. In Okta, deactivate the old secret, then delete it.

## Switching method

The redirect URI stays the same, so you only change the authentication. Okta
uses one client authentication method at a time, so sign-in fails between the
change in Okta and the change in Allodium. Make both changes together, at a
quiet time:

1. In Okta, change **Client authentication** as in option A, B or C, and save.
2. On the Allodium page, choose the matching method under **Client
   authentication**, enter the secret and its date if you switched to a
   secret, and select **Save settings**.

## Troubleshooting

**Okta says the redirect URI isn't allowed.** The app's **Sign-in redirect
URIs** doesn't have Allodium's redirect URI. Add it exactly as the Allodium page
shows it.

**Users see "User is not assigned to the client application".** Assign the
user, or one of their groups, to the app on its **Assignments** tab.

**The page refuses the Okta domain.** Enter your org's domain, such as
`acme.okta.com`, not a custom domain.

**Users see a consent screen.** Turn off **Require consent**, as in
[step 2](#2-turn-off-the-consent-screen).
