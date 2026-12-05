# Two-Step Login (MFA)

Users can protect their account with an authenticator app. Once it is on, logging in takes the password and then a 6 digit code from the app. Someone who learns the password still cannot log in without the phone.

Each user turns it on for their own account. Any app that shows 6 digit codes changing every 30 seconds works. Codes are never sent by SMS.

`setup_mfa()`, `enable_mfa()`, `get_mfa_status()` and `disable_mfa()` need a signed-in user (`INVALID_REQUEST`: `User login is required.`) and refuse [anonymous accounts](/authentication/anonymous).

## Turning it on

### Step 1: show the key

[`setup_mfa()`](/api-reference/authentication#setup-mfa) returns a dict with:

- `uri`: an `otpauth://` link. Show it as a QR code (any QR code library can draw one) for the user to scan.
- `secret`: the same key as text, for users who type it into the app.

```python
from skapi import Skapi, SkapiError

skapi = Skapi("<Project ID>")
skapi.login("user@example.com", "password")

mfa = skapi.setup_mfa()
print(mfa["secret"])  # type this into the authenticator app
```

The app lists the account under your project name and the user's e-mail. Pass `issuer` and `account_name` to show other names: `skapi.setup_mfa(issuer="My App", account_name="ana")`.

### Step 2: confirm a code

The user enters the code the app now shows. [`enable_mfa()`](/api-reference/authentication#enable-mfa) checks it and turns two-step login on.

```python
print(skapi.enable_mfa("123456"))  # SUCCESS: MFA has been enabled.
```

A wrong code raises `INVALID_CODE` and changes nothing, so the user can try the next code. Calling `enable_mfa()` before `setup_mfa()` raises `INVALID_REQUEST` (`Call setup_mfa() first.`).

### Signing out other devices

Turning two-step login on is a good moment to make sure nobody else is still signed in: a phone, computer or program that was signed in before can still be. Pass the account's `password` with the code, and `enable_mfa()` signs the account out on every other device while this `Skapi` object stays signed in:

```python
skapi.enable_mfa("123456", password="the account password")
```

- The password is checked first. A wrong password raises `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`) and nothing changes.
- Other devices can no longer renew their login, so they are signed out when their current login runs out at the latest.
- This object stays signed in as the same user with a new login (saved in `storage` when you gave one).
- Without `password`, other devices stay signed in.
- A session signed in with `open_id_login()` has no password of the account to give: turn two-step login on without `password` (with one, it raises `INVALID_REQUEST`).
- An account that already has two-step login on (setting up a new phone, for example) keeps its other devices signed in.
- If this object cannot sign in again after the others were signed out, it is signed out too and `enable_mfa()` raises `INVALID_REQUEST` (`Every session was signed out, but this one could not sign in again. MFA is still off: sign in and turn it on again.`).

## Logging in with a code

When two-step login is on, [`login()`](/api-reference/authentication#login) checks the password and raises `MFA_REQUIRED`. The user is not signed in yet. Pass the code to [`verify_mfa()`](/api-reference/authentication#verify-mfa), which finishes the login and returns the profile like `login()` does.

```python
def log_in(email, password):
    try:
        return skapi.login(email, password)
    except SkapiError as err:
        if err.code != "MFA_REQUIRED":
            raise
        code = input("Code from your authenticator app: ")
        return skapi.verify_mfa(code)
```

- **3 minutes.** Call `verify_mfa()` within 3 minutes of `login()`. After that it raises `INVALID_REQUEST` (`The sign-in has expired. Call login() again.`).
- **Same object.** The waiting login is kept in memory on this `Skapi` object only, never in `storage`. A new object or a new run must call `login()` again.
- **Wrong code.** `INVALID_CODE` (`Incorrect authenticator code.`) can be retried with the next code. A code that was already used raises `INVALID_CODE` too: wait for the app to show a new one.
- **OpenID sign-in.** [`open_id_login()`](/api-reference/authentication#open-id-login) can ask for the code too. See [Two-step login and OpenID accounts](#two-step-login-and-openid-accounts) below for every case.

## Checking and turning it off

[`get_mfa_status()`](/api-reference/authentication#get-mfa-status) tells whether the signed-in user has it on.

```python
print(skapi.get_mfa_status())  # {'enabled': True}
```

[`disable_mfa()`](/api-reference/authentication#disable-mfa) turns it off. The next login takes the password alone.

Turning it off needs proof, so that a computer left signed in cannot switch the second step off: give a current code from the authenticator app (`code`) or the account's password (`password`).

```python
# with a code from the app:
print(skapi.disable_mfa(code="123456"))  # SUCCESS: MFA has been disabled.

# or with the password:
skapi.disable_mfa(password="the account password")
```

- A wrong code raises `INVALID_CODE` (`Incorrect authenticator code.`) and a wrong password `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`). Two-step login stays on, and the user can try again.
- Neither given: `INVALID_PARAMETER`. When both are given, the code is used.
- The password is checked without touching the current login: the user stays signed in.
- In a session signed in with `open_id_login()` the app has no password of the account to give, so the user gives a code. A password there is refused, with `INVALID_REQUEST` or `INCORRECT_USERNAME_OR_PASSWORD`.
- An account that has two-step login off already returns `SUCCESS: MFA has been disabled.` without a check.

## Two-step login and OpenID accounts

An OpenID account (one that signs in with [`open_id_login()`](/authentication/openid), for example with Google) can use two-step login too. The OpenID provider already checks that sign-in, so if your app signs users in only through a provider, offering it to those accounts is optional. When it is on, this is what happens:

| The account | What `open_id_login()` does |
|---|---|
| No authenticator app | Signs the user in. No code is asked for. |
| Authenticator app on, no password of its own | Raises `MFA_REQUIRED`. Ask for the code and call [`verify_mfa()`](/api-reference/authentication#verify-mfa), which finishes the sign-in and returns the profile alone, without the `openid` values. |
| Authenticator app on and a password of its own | Raises `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`). The user signs in with [`login()`](/api-reference/authentication#login), the password and the code. |

Why the code is asked for: from skapi 2.8.0, `open_id_login()` signs in without a password (see [How it works](/authentication/openid#how-it-works)), and that sign-in never asks for a code. For an account with an authenticator app, Skapi keeps the previous sign-in, where the code is asked for.

More cases:

- **A password of its own.** An OpenID account gets one with a password reset (see [A password of their own](/authentication/openid#a-password-of-their-own)). From then on, while its authenticator app is on, it signs in with the password and the code, not with `open_id_login()` (the last row above).
- **Record encryption.** In a program made with `encryption=True`, `open_id_login()` always uses the previous sign-in, so an account with an authenticator app is asked for the code as in the second row. See [Record encryption](/authentication/openid#record-encryption).
- **Merging.** A [merge](/authentication/openid#merging-with-an-existing-account) from skapi 2.8.0 into an account that has an authenticator app signs that account out everywhere and turns its authenticator app off, unless the account was already proven to belong to this OpenID user. The user can set one up again once signed in. With record encryption on, or with an SDK older than 2.8.0, the app stays on and `open_id_login()` asks for the code.
- **Moving to the 2.8.0 sign-in.** An existing OpenID account's first sign-in from skapi 2.8.0 keeps its authenticator app on. It only signs the account out on its other devices once (see [Existing accounts](/authentication/openid#existing-accounts)).
- **Turning it off.** In a session `open_id_login()` signed in, [`disable_mfa()`](/api-reference/authentication#disable-mfa) takes a code from the app, not a password.
- **Staying signed in.** Renewing a login (the SDK does it by itself) never asks for a code, for any account.
- **Lost phone.** The same as for any account: see below.

## Lost phone

[Resetting the password](/authentication/password#forgot-password) does not turn two-step login off, so a user who lost their phone cannot log in on their own. An admin of your project can turn it off for them. The user then logs in with their password and can set it up again.
