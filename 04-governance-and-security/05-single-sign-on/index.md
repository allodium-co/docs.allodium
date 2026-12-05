---
title: Single Sign-On
description: Let your team sign in to Allodium with their Microsoft Entra ID or Okta account.
order: 5
---

# Single Sign-On

Your team can sign in to Allodium with their company account from **Microsoft
Entra ID** or **Okta**. You set this up once, as an account admin, in the
accounts portal under **Settings → Identity provider**.

Follow the guide for your provider:

- [Microsoft Entra ID](/docs/governance-and-security/single-sign-on/microsoft-entra-id)
- [Okta](/docs/governance-and-security/single-sign-on/okta)

Other identity providers aren't offered yet.

## How the setup works

Each guide follows the same steps:

1. **Register Allodium as an app** in your identity provider. The
   *Identity provider* page shows the redirect URI to enter there.
2. **Choose how Allodium proves itself** to your identity provider: with a
   certificate or key, or with a client secret. See below.
3. **Copy your app's IDs into the page**, then connect.
4. **Test it.** Your sign-in page now shows a button for your provider.

Then, to turn passwords off, link your own login and
[require sign-in through your identity provider](/docs/governance-and-security/single-sign-on/require-sign-in-through-your-identity-provider).

Keep the *Identity provider* page open in one tab and your identity provider's
admin console in another. You'll copy values in both directions.

## Certificate or key, or client secret

The page offers two ways for Allodium to authenticate to your identity
provider. Both work with Entra and with Okta.

### Certificate / key (recommended)

When someone signs in, Allodium proves itself to your identity provider by
signing a short message with its own private key, which never leaves Allodium.
Your identity provider checks the signature against a public certificate or key
that you give it. There is no secret to copy, store or renew.

- **Entra:** you download a certificate from the page and upload it to your app
  registration. The certificate is valid for ten years.
- **Okta:** you give Okta a URL where it fetches Allodium's public key. Okta
  follows changes to the key by itself.

### Client secret

Use a client secret only if your organization doesn't allow the certificate or
key method. A secret has two drawbacks:

- **It can expire.** When it does, nobody can sign in through your identity
  provider until you create a new secret and enter it on the page. Entra
  secrets always have an expiry date. Okta secrets don't, but your
  organization's policy may still require you to replace them.
- **You must track its expiry date.** The page asks for the date when you
  enter the secret, and shows it on the connected provider's summary. From 30
  days before that date, the page shows a warning. Once the date has passed,
  it shows an error.

The date counts to the end of that day, in UTC.

#### Replace a secret before it expires

Replace the secret without interrupting sign-in:

1. Create a new secret in your identity provider. Keep the old one for now.
2. On the *Identity provider* page, choose **Client secret**, paste the new
   secret, enter its expiry date, and select **Save settings**.
3. Sign in through your identity provider to check the new secret works.
4. Delete the old secret in your identity provider.

Your provider's guide has the exact steps on its side.

### Switching later

You can switch between the two methods at any time, on the same app in your
identity provider. The redirect URI stays the same, so nothing else needs to
change. Your provider's guide says in which order to make the change.

## Changing or removing the identity provider

Once connected, the page shows the provider, its issuer, the client ID and the
client authentication method. Change any of them under **Change settings**.

- **The client secret field can stay empty** when you save other changes: the
  current secret is kept. If a change needs the secret again, the page says
  so.
- **To remove the identity provider**, open the **⋯** menu at the top of the
  page and choose **Remove identity provider**. Your team can no longer sign in
  through it. Connecting it again restores their sign-in.
- **Once sign-in through it is required,** you can only replace the client
  secret and change its expiry date. Removing it, or changing anything else,
  goes through Allodium support. See
  [what you can't do yourself after requiring it](/docs/governance-and-security/single-sign-on/require-sign-in-through-your-identity-provider#what-you-cant-do-yourself-after-requiring-it).

## Signing in with an existing Allodium login

If your email address already has an Allodium login, signing in through your
identity provider shows:

> An account with this email already exists. Sign in with your password and
> use "Link your login" in account settings.

This means the connection works: your identity provider signed you in, and
Allodium found your existing login. Sign in with your password and link your
login, as in
[require sign-in through your identity provider](/docs/governance-and-security/single-sign-on/require-sign-in-through-your-identity-provider#1-link-your-login).

## Requiring sign-in through your identity provider

Connecting an identity provider doesn't turn passwords off. To make everyone
in your account sign in through it, link your own login, test it, then select
**Require sign-in through** *provider* on the *Identity provider* page. That
deletes every password in your account, and you can't undo it yourself.
[Require sign-in through your identity provider](/docs/governance-and-security/single-sign-on/require-sign-in-through-your-identity-provider)
walks through it and explains what it means for you.
