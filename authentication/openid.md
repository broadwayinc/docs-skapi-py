# OpenID Login

Users can sign in with an account they already have at an OpenID provider, such as Google, instead of a password for your project.

## How it works

1. The project owner registers an **OpenID logger** in the project settings on skapi.com. It tells Skapi which URL returns the user's profile for a token, and which profile attribute is the user's unique username. Each logger has an ID, for example `google`.
2. Your app gets an access token from the provider, the way the provider documents it.
3. [`open_id_login()`](/api-reference/authentication#open-id-login) sends the token and the logger ID. Skapi asks the provider for the profile and checks the account, then signs the user in, creating the account on first use.

```python
from skapi import Skapi, SkapiError

skapi = Skapi("<Project ID>")

res = skapi.open_id_login(access_token, "google")
print(res["userProfile"]["user_id"])
print(res["openid"])  # the profile attributes the provider returned
```

It returns a dict with `userProfile` (the user's [profile](/authentication/profile#profile-fields)) and `openid` (the attributes from the provider).

No password reaches your program. Skapi answers with a short-lived sign-in proof, valid for 5 minutes and tied to that one account, and `open_id_login()` uses it at once to finish the sign-in, so the login tokens come straight to your program. The proof is never stored. The two exceptions, accounts with [two-step login](#two-step-login) and programs with [record encryption](#record-encryption), are below.

If the proof is refused or has expired, for example because the device clock or a slow network delayed it past 5 minutes, `open_id_login()` raises `INVALID_REQUEST` (`The OpenID sign-in could not be completed. Please try again.`). Call it again.

If the account changes while the sign-in is being completed, for example a password reset finishes at the same moment, `open_id_login()` raises `INVALID_REQUEST` (`The account changed during the OpenID sign-in. Please try again.`). Signing in again works.

If the OpenID logger identifies users by e-mail and the provider says the user's e-mail is not verified, `open_id_login()` raises `INVALID_REQUEST` (`The OpenID provider has not verified this e-mail.`). The user verifies the e-mail with the provider first. Programs made with `encryption=True` do not get this error.

Blocked, disabled and unconfirmed accounts are refused as with [`login()`](/authentication/login#handling-login-errors).

A new account that an OpenID sign-in creates gets its e-mail marked verified only when the provider says the e-mail is verified, or does not say either way. Otherwise the user can [verify it](/authentication/email-verification) once signed in.

To send one of your project's uploaded templates as the welcome e-mail for a new account, pass `template={"welcome": "<message_id>"}`.

## Two-step login

If the account has [two-step login](/authentication/mfa) on, `open_id_login()` raises `MFA_REQUIRED` and [`verify_mfa()`](/api-reference/authentication#verify-mfa) finishes the login. The sign-in proof would skip the authenticator code, so for these accounts Skapi keeps the sign-in from before 2.8.0, which asks for it.

An account that has both a password of its own and an authenticator app cannot sign in with OpenID. `open_id_login()` raises `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`): the user signs in with `login()` and the code.

## Merging with an existing account

If the user already signed up with a password using the same login ID, `open_id_login()` raises `ACCOUNT_EXISTS` (`The account already exists.`). Ask the user, then merge the OpenID login into that account with `merge`:

- `merge=True` merges the accounts and copies no attributes.
- `merge=["name"]` merges and also copies the listed OpenID attributes into the profile.

```python
try:
    res = skapi.open_id_login(access_token, "google")
except SkapiError as err:
    if err.code != "ACCOUNT_EXISTS":
        raise
    if input("An account already exists. Merge? (y/n) ") == "y":
        res = skapi.open_id_login(access_token, "google", merge=True)
```

What a merge does to the account:

- **The password is replaced.** The account's old password stops working, and the account is signed out on every device. The user signs in with OpenID from then on.
- **The authenticator app is turned off.** If the account had [two-step login](/authentication/mfa) on, it is turned off. The user can set it up again once signed in.
- **The e-mail may stop counting as verified.** If the account's e-mail is not the e-mail the OpenID provider shares, the account's e-mail is no longer verified. The user can [verify it again](/authentication/email-verification) once signed in.
- **A new password needs a password reset.** After the merge the user can give the account a password of their own with a [password reset](#a-password-of-their-own).
- **Encrypted records may need the recovery code once.** In a program with [record encryption](#record-encryption) on, if the account already had encryption set up (it had signed in with its password while encryption was on), the user's encrypted records are still locked under the old password: after the first OpenID sign-in, they unlock once with their encryption recovery code (or the old password). Otherwise that sign-in sets encryption up and no code is needed. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).

::: danger
After a merge, the old password stops working at once. This cannot be undone.
:::

An existing account that has not confirmed its signup yet cannot be merged: `open_id_login()` raises `INVALID_REQUEST` (`The account needs to be confirmed.`).

## Existing accounts

Every existing OpenID account, including one made by an earlier SDK version, moves to the new sign-in on its first OpenID sign-in from skapi 2.8.0. That one time, it is signed out on its other devices. An authenticator app the user set up stays on.

Only an account taken over through a merge (also a merge made with skapi 2.7.0 or older), or one that Skapi cannot confirm belongs to the user, gets its authenticator app turned off. In both cases an account e-mail that is not the provider's stops counting as verified.

## A password of their own

A user who signs in with OpenID can also set a password with the normal [password reset](/authentication/password#forgot-password): [`forgot_password()`](/api-reference/authentication#forgot-password) with the account's e-mail, then [`reset_password()`](/api-reference/authentication#reset-password). The reset code goes to the account's verified e-mail.

In a program with encryption off, on skapi 2.8.0, a password reset whose code went to the e-mail the OpenID provider shares keeps working next to OpenID sign-in (see below for programs with encryption on).

After a password reset whose code did not go to that e-mail, the account's existing sessions stop being renewed, so the user signs in again. In a program with encryption off, the next OpenID sign-in from skapi 2.8.0 takes the account over again: it replaces that password and signs the account out on every device. If the account's e-mail is not the one the provider shares, that sign-in first raises `ACCOUNT_EXISTS` and asks to [merge](#merging-with-an-existing-account).

If the account also has [two-step login](#two-step-login) on, it then signs in with the password and the code only.

In a program with [record encryption](#record-encryption) on, `open_id_login()` is refused for that account, usually with `ACCOUNT_EXISTS` (`The account already exists.`), and calling again with `merge` does not help. The user signs in with that password using `login()` and unlocks their encrypted records once with their encryption recovery code, as after any [password reset](/database/encryption#when-the-recovery-code-is-needed). In a program with encryption off, on skapi 2.8.0, both the password and OpenID sign-in work only when the reset code went to the e-mail the OpenID provider shares; otherwise the next OpenID sign-in replaces that password.

## Record encryption

With [record encryption](/database/encryption) on (`Skapi(..., encryption=True)`), `open_id_login()` signs in the way it did before 2.8.0, and nothing changes for these programs: a merge there replaces the password only, as before, and the other steps run on the account's first OpenID sign-in from a program without encryption. Encryption works for OpenID users out of the box: `open_id_login()` sets up and unlocks the user's encryption at sign-in, as a password login does. To unlock a restored session, call `open_id_login()` again. See [OpenID users](/database/encryption#openid-users). An account that holds [a password of its own](#a-password-of-their-own) after a password reset cannot sign in with OpenID in such a program, and the user signs in with `login()`. `open_id_login()` usually raises `ACCOUNT_EXISTS` there, and calling again with `merge` does not help. It raises `INVALID_REQUEST` (`This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.`) only when the reset code went to the e-mail the provider shares, after a 2.8.0 OpenID sign-in from a program with encryption off.

The user needs their encryption recovery code once after a password reset (at the next sign-in with the new password), once after a [merge](#merging-with-an-existing-account) with a password account that already had encryption set up, and, rarely, once after the project's OpenID logger is deleted and registered again or each time the server key Skapi uses for OpenID sign-in changes. After a merge or those rare cases, sign in with `open_id_login()`, then unlock with `unlock_encryption_with_recovery_code(code)`: the unlock in an `open_id_login()` session lets every later OpenID sign-in, on any device, open encryption by itself. A normal OpenID sign-in never needs it. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).

## Older SDK versions

Programs on skapi 2.7.0 or older keep signing in with OpenID as before, except on an account that holds [a password of its own](#a-password-of-their-own) (set with a password reset whose code went to the provider's e-mail, after a 2.8.0 OpenID sign-in from a program with encryption off). There `open_id_login()` raises `INVALID_REQUEST` (`This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.`). Upgrade with `pip install --upgrade skapi`.
