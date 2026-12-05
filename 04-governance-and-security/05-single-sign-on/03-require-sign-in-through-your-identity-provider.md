---
title: Require Sign-In Through Your Identity Provider
description: Link your own login to Microsoft Entra ID or Okta, test it, then turn passwords off so everyone in your account signs in through your identity provider.
order: 3
---

# Require Sign-In Through Your Identity Provider

This guide is for the account admin who connected Microsoft Entra ID or Okta.
When you've finished it, everyone in your Allodium account signs in only
through your identity provider, and no password works any more. It takes about
five minutes.

Connecting an identity provider adds a way to sign in. It doesn't take the
password away. Until you require sign-in through your identity provider, a
password still gets past the multi-factor authentication, device rules and
offboarding you set up there.

## Before you begin

You need:

- an account admin login to the Allodium accounts portal;
- your identity provider connected, following the
  [Microsoft Entra ID](/docs/governance-and-security/single-sign-on/microsoft-entra-id)
  or [Okta](/docs/governance-and-security/single-sign-on/okta) guide;
- an account in your identity provider for yourself. With Okta, it must be
  assigned to the Allodium app.

Sign in to the accounts portal with your password and open **Settings →
Identity provider**. Below the connected provider, the **Require sign-in
through** *provider* card shows **Passwords allowed** and three steps. Do them
in order.

## 1. Link your login

Linking tells Allodium that your account in your identity provider and your
Allodium login are the same person. Do it while you're signed in with your
password.

1. Under **Link your** *provider* **login**, select **Link your** *provider*
   **login**.
2. If Allodium asks "Do you want to link your account with" *provider*,
   confirm.
3. Sign in at your identity provider as yourself. Whichever account you sign in
   with here is the one that signs you in to Allodium from now on.

You come back to the *Identity provider* page, which says: "Your *provider*
login is linked. Sign out and sign in through *provider* to test it."

If it says the link was cancelled or couldn't be made, nothing has changed.
Select the button again.

### If you signed in through your identity provider first

If you try your identity provider's button on the sign-in page before you've
linked your login, you see:

> An account with this email already exists. Sign in with your password and
> use "Link your login" in account settings.

This means the connection works: your identity provider signed you in, and
Allodium found your existing login. It doesn't link the two by itself, so that
nobody can take over a login just by having the same email address in your
identity provider. Sign in with your password and do step 1.

Allodium creates a password login only for the person who signed up for the
account, so this is normally only you. Everyone else in your team signs in
through your identity provider the first time and never has a password.

## 2. Test it

Under **Test it**, select **Sign out**. On the sign-in page, select your
identity provider's button, such as **Okta**, and sign in.

If you're still signed in at your identity provider from step 1, it signs you
straight back in to Allodium without asking.

Open **Settings → Identity provider** again. Step 2 now says "You signed in
through *provider*", and the **Require sign-in through** *provider* button is
enabled.

If you change the provider's settings after you signed in, sign out and sign in
through it again. That shows the settings as they are now let people in.

## 3. Require sign-in through your identity provider

Read the list under the step first. Then:

1. Select **Require sign-in through** *provider*.
2. The dialog lists what will happen. Select **Require sign-in through**
   *provider* to confirm.

Everyone is signed out, including you, and you see "You're signed out". Select
**Sign in again**. You sign in through your identity provider.

The *Identity provider* page now shows **Sign-in through** *provider*
**required**, marked **Required**, with the date and time it was turned on.

The button only works for a session that signed in through your identity
provider. If you signed in with your password, it stays disabled and the page
says: "You signed in with a password. Sign in through *provider* to turn this
on." So you can't lock yourself out with an identity provider you haven't
tested.

## What requiring it does

- **Every password in your account is deleted.** Yours included.
- **From then on, everyone signs in only through your identity provider.** The
  sign-in page no longer offers a password, and passwords can't be set again.
- **Your identity provider's controls now apply to Allodium.** Multi-factor
  authentication, device and conditional access rules, and offboarding all
  apply to every sign-in, because there is no other way in.
- **Someone you disable in your identity provider can no longer sign in to
  Allodium.** Disabling them stops their next sign-in. It doesn't end an
  Allodium session they already have open.

## What it means for you

**If your identity provider is down or misconfigured, nobody in your account
can sign in.** Not even you, since there are no passwords left. The sign-in page
says:

> Sign-in through your company's identity provider is unavailable right now.
> Contact your IT department. If it doesn't come back, your Allodium account
> admin can contact Allodium support.

Fix it in your identity provider if you can. If you can't, ask Allodium support
to restore access.

### Ask support to restore access

Allodium support can let one named account admin sign in with a password again,
for up to 24 hours. Only support can do this, and only when you ask.

Send the request through the contact form at
[allodium.co/contact](/contact), which works without signing in. Include:

- your company and your Allodium account;
- the email address of the account admin who should sign in;
- what stopped working, and since when.

Allodium support gives that account admin a temporary password. Until it runs
out, or support ends it earlier:

- the sign-in page shows a password form again, for that account admin only;
- everyone else still signs in through your identity provider;
- on the *Identity provider* page, the account admin can replace the client
  secret and its expiry date. Other changes go through support (see below).

When the time is up, the password is deleted and everyone is signed out.
Sign-in through your identity provider is required again, with nothing for you
to do.

## What you can't do yourself after requiring it

The *Identity provider* page no longer offers these:

- **Turn passwords back on.** Only Allodium support can, for one account admin
  at a time, as above.
- **Remove the identity provider.** The **Remove identity provider** menu item
  is gone.
- **Switch to another identity provider,** or change where your users sign in:
  the Okta domain or Entra tenant ID, the client ID, or the client
  authentication method. Contact Allodium support for any of these.

You can still replace the client secret and change its expiry date, under
**Change settings**. Before saving a new secret, Allodium checks it with your
identity provider. If your identity provider refuses it, the page says so, the
secret isn't saved, and the current one keeps working. See
[replace a secret before it expires](/docs/governance-and-security/single-sign-on#replace-a-secret-before-it-expires).

## Troubleshooting

**"Requiring sign-in through your identity provider needs a sign-in through it
first."** You signed in with your password. Sign out, sign in through your
identity provider, and try again.

**"Your identity provider's settings changed after you signed in through
it."** Sign out, sign in through your identity provider again, and try again.

**"Sign-in through your identity provider cannot be required until Allodium
support corrects your tenant's sign-in settings."** Contact Allodium support.
Your account's sign-in settings need a correction on Allodium's side first.

**"Sign-in through your identity provider is required, so its domain or tenant
ID, client ID and authentication method cannot be changed here."** You tried to
change a locked setting. Replace only the client secret, or contact Allodium
support.

**"Your identity provider refused this client secret, so it was not saved."**
Copy the secret again. In Entra, copy the secret's **Value**, not its **Secret
ID**.
