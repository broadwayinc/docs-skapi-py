# Version History

### Current version: 2.9.12

```
pip install --upgrade skapi
```

**2.9.12**

- **`get_tables()` tells when a table last changed.** `last_updated` is the time a record in the table was last added, edited, moved to another access group, or deleted. See [get_tables](/database/index-tags#get-tables).
- **`get_tags()` can list the least used tags first**, with `{"ascending": True}` in `fetch_options`. Without a table and a tag it was ignored and the most used tags always came first.

**2.9.11**

- **`get_indexes()` works without a `table`.** It then lists the indexes of every table, and `index` and `order` search all of them: `get_indexes({"index": "price"})` gives the index `price` of each table that has one, `get_indexes({"index": "price."})` what is nested under it. An index of the same name in two tables is two entries, each with its own `table` and numbers. See [Tags and indexes](/database/index-tags).
- **`get_tags()` and `get_indexes()` give the numbers of each access group.** A tag has `number_of_records_in_access_group_*`, like a table in `get_tables()`. An index has `access_groups` with all its numbers for each group.

Backend (ships with the API, not the SDK):

- **`get_tags()` and `get_indexes()` list and count only the records the caller may read**: the access groups the caller may read and the private records that are the caller's own or shared with them. The project owner still gets every record.
- **`get_tags()` with a `tag` and the condition `>=` and no `table` is a 'starts with' search** in every table. It returned the exact tag only.
- **A private listing can be searched.** `get_records()` on a table's `private` group finds the user's own private records and those shared with them by `tag`, by `index` and by both. For anyone but the project owner and admins these searches returned an empty list.
- **`>` and `<` on an index leave out the value itself, and nothing else**, in `get_records()` and `delete_records()`. With a whole number they skipped decimals next to it (`> 5` missed `5.5`), and with a decimal number or text they found the value itself.
- **Counts stay exact.** The counts of tables, tags, indexes and references no longer change when the server handles the same change twice or in another order.
- **A record can have as many tags as fit into it.** All data and tags of a record together can take 400 KB.
- **A record moved to another table no longer leaves its tags counted in the old one.**

**2.9.9**

Fix:

- **A list that is started over while a page is still loading is whole.** When the same query was read from its first page again (`fetchMore` off) before the answer to an earlier `fetchMore` call had arrived, that late answer moved the new list's place: pages were skipped, or the same page came back on every call and the list never ended. A late answer now stays with the list it was asked for.

**2.9.8**

Fix:

- **A long-running app no longer slows down as it saves records.** The SDK remembers which record each unique ID belongs to. It kept every one it had seen and went through all of them for each record posted or deleted, so an app that saves tens of thousands of records with a unique ID, such as one that imports files for days, became slower with every record. It now finds a record's unique IDs at once, however many it remembers.
- **The remembered unique IDs take a limited part of the memory.** The SDK estimates how much memory is free and uses at most about 1% of it for them, forgetting the oldest first. A forgotten unique ID still works: the server looks it up.

**2.9.7**

Fix:

- **A finished request settles its poll sooner.** When a status message said that a request was over but the read right after it still found it running, the poll went back to its once-a-minute read, so the result could be up to a minute late. It now reads at your interval until it has the result. See [Status push](/api-bridge/forward-request#status-push-with-notify).
- **The last piece of a streamed answer is waited for.** A poll with `on_stream` that reads right when the stream ends checks that it has every piece, and reads up to two more times when one is still missing.

**2.9.6**

Changed:

- **Status push is on by default.** A queued request of a signed-in user (one with a `queue`, or with `poll` or `stream`, which make one) is now sent with `"notify": True` unless you pass `notify` yourself, so its poll reads the request when its status changes, plus once a minute, instead of at every interval. While such a poll runs, the SDK opens a realtime connection if your app has none, and closes it 10 minutes after nothing uses it. `"notify": False` keeps it off. With no user signed in nothing is sent, and when the reply does not say `"notify": True` the poll runs at its interval as before. See [Status push](/api-bridge/forward-request#status-push-with-notify).

New for tickets. These run on the server, so your app uses them through `consume_ticket()` with any version of the SDK:

- A `request` can wait up to 300 seconds for a slow API, can read a form-encoded webhook body, and `calculate` can count the items of a list. See [Actions](https://docs.skapi.com/tickets/actions.html).
- `send_email` can set the Reply-To, no longer trims its address, and marks every e-mail as sent by a program. See [send_email](https://docs.skapi.com/tickets/actions.html#mail-send-an-e-mail).
- An e-mail run reads the sender checks (`spf`, `dkim`, `dmarc`, `envelope_from`). See [An e-mail to your project](https://docs.skapi.com/tickets/conditions.html#an-e-mail-to-your-project).

**2.9.5**

The version number now follows skapi-js: 2.9.1 to 2.9.4 were not released for this SDK, and everything in them that concerns it is here.

Fix:

- **Public records are readable by everyone, as the docs say.** [get_records](/api-reference/database#get-records) raised `REQUIRE_LOGIN` for a caller who was not signed in unless the project had turned Require Login off, and a project that never set it counted as on. The SDK no longer looks at the setting. Records in any other access group are protected by the server as before. See [Reading while signed out](/database/introduction#reading-while-signed-out).

New for tickets. These run on the server, so your app uses them through `consume_ticket()` with any version of the SDK:

- A ticket can read records, send a push notification, convert a value (base64, JSON text) and calculate with numbers. See [Actions](https://docs.skapi.com/tickets/actions.html).
- A ticket can run by itself when a record is created, when a user signs up, or when an e-mail arrives at the project's email alias. Such a ticket answers a call with `EVENT_ONLY`. See [Event](https://docs.skapi.com/tickets/conditions.html#event).
- `${ticket[now]}` is the time at which an action runs.

**2.9.0**

Changes:

- **`disable_mfa()` needs proof.** Turning two-step login off now takes a current code from the authenticator app or the account's password: `disable_mfa(code="123456")` or `disable_mfa(password=...)`, so a computer left signed in cannot switch the second step off. A wrong code raises `INVALID_CODE`, a wrong password `INCORRECT_USERNAME_OR_PASSWORD`, and two-step login stays on. The password is checked without touching the current login. In a session signed in with `open_id_login()` the user gives a code (a password is refused). An account with two-step login off already returns `"SUCCESS: MFA has been disabled."` without a check. **Breaking:** `disable_mfa()` with neither raises `INVALID_PARAMETER`; add the user's code or password to the call. See [Checking and turning it off](/authentication/mfa#checking-and-turning-it-off).
- **`enable_mfa()` can sign out other devices.** Pass the account's `password` with the code, `enable_mfa(code, password=...)`, and the account is signed out on every other device while this `Skapi` object stays signed in, so a phone, computer or program signed in before two-step login was on cannot carry on without the code. A wrong password raises `INCORRECT_USERNAME_OR_PASSWORD` and nothing changes. Without `password` it works as before. See [Signing out other devices](/authentication/mfa#signing-out-other-devices).
- **An authenticator code that was already used** now raises `INVALID_CODE` (`This authenticator code was already used. Wait for the next code.`) in [enable_mfa](/api-reference/authentication#enable-mfa) and `disable_mfa()`, as in `verify_mfa()`.
- **Docs: two-step login and OpenID accounts.** Every case of an OpenID account with an authenticator app is now on one page: when `open_id_login()` asks for the code, when it refuses and the user signs in with the password, and what record encryption, merging and turning it off change. See [Two-step login and OpenID accounts](/authentication/mfa#two-step-login-and-openid-accounts).
- `skapi.version` reads `"2.9.0"`.

**2.8.0**

New:

- **`sender_type` on realtime messages.** The [connect_realtime](/api-reference/realtime#connect-realtime) callback now receives `"sender_type"`: `"owner"` (the project owner), `"admin"` (access group `90` to `99`) or `"user"`, on `"private"` and `"message"` events (`None` on notices and connection events). It is set by the server from the sender's login, so a program can show an admin's message as official and know no user can imitate it. See [Trusting the Sender](/realtime/trust).
- **A changed access applies at once.** When an admin lowers a user's access group, blocks or disables them, the server refuses the user's old login at once (blocked: `INVALID_REQUEST` "The account has been blacklisted."); for a lowered access group the SDK refreshes the login and sends the request again by itself, so the user carries on with the new access group.
- **No password reaches the program in OpenID sign-in.** Before, the server sent [open_id_login](/api-reference/authentication#open-id-login) a password made for the account, and that password never changed, so anyone who saw it once could sign in as the user without the provider. Now the server checks the provider's token and the account, then sends a sign-in proof that lives 5 minutes and works for that one account only; the SDK finishes the sign-in with it and the login tokens come straight to the program. Parameters and return value are unchanged. A refused or expired proof raises `INVALID_REQUEST` (`The OpenID sign-in could not be completed. Please try again.`). If the account changes while the sign-in is being completed, for example a password reset finishes at the same moment, it raises `INVALID_REQUEST` (`The account changed during the OpenID sign-in. Please try again.`); signing in again works. `ACCOUNT_EXISTS` (`The account already exists.`) still means: ask the user, then call again with `merge`; the server now sends it itself. Accounts with an authenticator app, and objects made with `encryption=True`, sign in as before. See [OpenID Login](/authentication/openid).
- **`open_id_login()` works against a server not yet updated.** When the server does not know the 2.8.0 sign-in and refuses it, the SDK tries once more the older way, so the user still signs in.
- **OpenID users can set a password of their own** with [forgot_password](/api-reference/authentication#forgot-password) and [reset_password](/api-reference/authentication#reset-password). It works next to OpenID sign-in only when the reset code went to the e-mail the OpenID provider shares. Otherwise the account's existing sessions stop being renewed, so the user signs in again, and in a program with encryption off the next OpenID sign-in takes the account over again: it replaces that password and signs the account out on every device. If the account's e-mail is not the one the provider shares, that sign-in first raises `ACCOUNT_EXISTS`. With `encryption=True`, OpenID sign-in is refused for that account (usually `ACCOUNT_EXISTS`, and calling again with `merge` does not help) and the user signs in with the password. See [A password of their own](/authentication/openid#a-password-of-their-own).
- **A new OpenID account's e-mail is verified only when the provider says so.** An account created by `open_id_login()` gets its e-mail marked verified when the provider says the e-mail is verified, or does not say either way.
- **An e-mail the provider has not verified is refused.** When the OpenID logger identifies users by e-mail and the provider says the user's e-mail is not verified, `open_id_login()` raises `INVALID_REQUEST` (`The OpenID provider has not verified this e-mail.`). Not with `encryption=True`.
- **An account with its own password and an authenticator app signs in with the password.** `open_id_login()` raises `INVALID_REQUEST` (`This account signs in with its password and an authenticator app code. Sign in with the password.`). Other accounts with an authenticator app still get `MFA_REQUIRED`, then [verify_mfa](/api-reference/authentication#verify-mfa).
- **What a merge does.** A merge with `merge` replaces the account's password, as before, signs the account out on every device and turns off its authenticator app (the user can set one up again once signed in). If the account's e-mail is not the e-mail the OpenID provider shares, it stops counting as verified; the user can verify it again once signed in. Afterwards the user can give the account a password of their own with a password reset. See [Merging](/authentication/openid#merging-with-an-existing-account).
- **Existing OpenID accounts move to the new sign-in.** On its first OpenID sign-in from 2.8.0, every existing OpenID account, including one made by an earlier SDK version, is signed out on its other devices once. An authenticator app the user set up stays on. Only an account taken over through a merge (also one merged with skapi 2.7.0 or older), or one that Skapi cannot confirm belongs to the user, gets its authenticator app turned off. See [Existing accounts](/authentication/openid#existing-accounts).
- **Encryption works for OpenID users, with nothing extra to do.** In an object made with `encryption=True`, `open_id_login()` sets up and unlocks the user's encryption at sign-in, as a password login does, and calling it again unlocks a restored session. Earlier pages said OpenID users could not use encryption and listed an `"OPENID_UNSUPPORTED"` reason in [get_encryption_status](/api-reference/encryption#get-encryption-status). That was never what happened: the check behind that reason never ran. The check is removed, and the reason never appears. See [OpenID users](/database/encryption#openid-users).
- **[unlock_encryption_with_recovery_code](/api-reference/encryption#unlock-encryption-with-recovery-code) checks the password first.** The keyring's old password wraps are replaced by one under the given `password`, so a mistyped password used to leave the data openable by the new encryption recovery code only. Now the password is checked with the server before anything changes. A password that is not the account's current one raises `INCORRECT_USERNAME_OR_PASSWORD` (`The password is not this account's current password.`), too many tries raise `REQUEST_EXCEED`, and the keyring and the saved code stay as they were. The check leaves the signed-in session as it is. In a session that `open_id_login()` signed in, the password is not checked, as before.
- **Keyring changes from two devices keep each other's wraps.** A password change, the cleanup after it, an encryption recovery code used or made again: each reads the keyring again right before it writes and changes only its own wraps. Before, a change from one device could remove a wrap another device had just added, for example the new password's wrap from [change_password](/api-reference/authentication#change-password). See [Changing a password](/database/encryption#changing-a-password).
- **An OpenID user needs the encryption recovery code only once.** After a password account that already had encryption set up is merged with OpenID, or after the project's OpenID logger is deleted and registered again or the server key changes, `open_id_login()` signs in with encryption locked. Unlocking it in that session with [unlock_encryption_with_recovery_code](/api-reference/encryption#unlock-encryption-with-recovery-code) (or, after a merge, [unlock_encryption](/api-reference/encryption#unlock-encryption) with the old password) now also locks the key under the password OpenID sign-in uses, so every later `open_id_login()`, on any device, opens encryption by itself. Before, the next OpenID sign-in was locked again and asked for the new code. The SDK keeps that password in memory for the session only and forgets it at `logout()` or any other sign-in. See [When the recovery code is needed](/database/encryption#when-the-recovery-code-is-needed).
- `skapi.version` reads `"2.8.0"`.

**Server changes, for every SDK version**

- **OpenID sign-in on an account with its own password needs 2.8.0.** skapi 2.7.0 and older keep signing in with OpenID as before, except on an account that holds a password of its own (set with a password reset whose code went to the provider's e-mail, after a 2.8.0 OpenID sign-in from a program with encryption off): there the server answers `INVALID_REQUEST` (`This account has its own password. Update the app to the latest Skapi SDK to sign in with OpenID, or sign in with the password.`). Blocked, disabled and unconfirmed accounts are refused as before.
- **Realtime send limits.** The project owner can limit how many realtime messages and how many notifications each user sends in a minute, on the **Users** page of the dashboard. Empty means no limit (the default) and `0` stops users from sending any. Admins and the owner are never limited. A refused message reaches the sender's realtime callback as an `"error"` event. See [Send Limits](/realtime/limits).
- **A realtime message must come from a login of the same project.** The server used to accept a valid login of another project in the same region, so its user could message this project's users. Such a message is now refused with `Invalid token.`

**Server changes of 2026-11-25, for every SDK version**

- **A record above your access group needs a grant.** A record may sit in an access group above its user's own only when it references a record the user was granted with `grantPrivateRecordAccess`, and at most at that record's access group. Being able to read the referenced record, or having uploaded it, is no longer enough: a reference to a public record used to let any signed-in user post into any access group. Refused with `User has no access to this group. A record above your access group must reference a record you were granted, and stay at or below that record's access group.`, or `User has no access to this group. A private record lends no access group: a record that references it can be at most your own access group, or private.` when the referenced record is private. The same check runs on an update that keeps such a record's reference. Admins and the project owner are not checked. See [References](/database/reference).
- **Private access keys through a reference check the link.** A key asked for with a reference is given only when the private record references that record directly, and you uploaded it or were granted it (a grant on the private record itself is enough too). Before, any record of your own could be named, which gave a key to any private record. See [Private records](/database/private).
- **Listing private access grants needs access to the data.** A record's grants are listed only for its uploader, the users it was shared with, the users with private access to the record it references, the project owner and admins in access group `99`; a user's grants only for that user, the project owner and admins in access group `99`. Anyone else gets `User has no access to list the private access of this record.` (or `of this user.`). See [Listing grants](/database/private#listing-grants).
- **A record read through the record it references comes with a key for its own files.** It used to come with the referenced record's key, so its files failed to load for up to an hour.

**2.7.0**

skapi-py 2.7.0 is aligned with skapi-js 2.7.0 (and brings skapi-js 2.5.0's status push). There was no skapi-py 2.6.0.

New:

- **[`forward_request_status(requests)`](/api-reference/api-bridge#forward-request-status)** reads where many forwarded requests stand in one call per 100: status, stream position (`final_seq`), whether an answer is stored (`has_body`), timestamps and `cref`, with no bodies. A request you cannot see comes back as `"missing"` instead of failing the call. See [Reading many requests at once](/api-bridge/forward-request#reading-many-requests-at-once).
- **[`forward_request_read(request_id)`](/api-reference/api-bridge#forward-request-read)** reads one request and always answers `{"id", "status", "body"?, "error"?, "chunks"?, ...}`, so the status is there even for a resolved request, and with `since` a failed stream comes back with the text it got before it failed.
- **[`forward_request_queue_counters(queues)`](/api-reference/api-bridge#forward-request-queue-counters)** reads the counters of up to 20 queues (`cnt`, `rct`, `seq`, `in_queue`), so a program can check often and read the requests only when a counter moved.
- **`cref` on [`forward_request()`](/api-reference/api-bridge#forward-request)**: your own reference for the request (1 to 64 letters, digits, `_` or `-`), stored on it and handed back by the reply, `forward_request_history()`, `forward_request_status()` and `forward_request_read()`, so a send whose reply was lost can be found instead of sent twice. See [Finding a request whose reply was lost](/api-bridge/forward-request#finding-a-request-whose-reply-was-lost).
- **`notify` on [`forward_request()`](/api-reference/api-bridge#forward-request)**: status push for a queued request of a signed-in user. Each status change arrives over the realtime connection, and the poll reads the request when one arrives and otherwise once a minute, instead of at every interval. [`forward_request_poll()`](/api-reference/api-bridge#forward-request-poll) takes `notify=True` for such a request. **[`on_request_status(callback)`](/api-reference/api-bridge#on-request-status)** listens to these changes, also for requests this program holds no poll for, and **[`is_request_status_live()`](/api-reference/api-bridge#is-request-status-live)** says whether they are arriving. See [Status push with notify](/api-bridge/forward-request#status-push-with-notify).
- **[`forward_request_history()`](/api-reference/api-bridge#forward-request-history)** takes `fields: "ids"` (only id, status, times, queue and `cref`, no bodies) and `after: "<stamp>:<entropy>"` (only newer requests), and each item now has `cref`.
- **[`forward_request_finalize(request_id, data, {"if_absent": True})`](/api-reference/api-bridge#forward-request-finalize)** stores the answer only when none is stored yet, and otherwise answers `{"finalized": False, "reason": "exists"}`.
- **`deadline` and `signal` on the reads.** `forward_request_status()`, `forward_request_read()`, `forward_request_queue_counters()` and `forward_request_history()` take `deadline` (milliseconds the call may take in all, then `TIMEOUT`) and `signal` (a `threading.Event`; once set, the call raises `ABORTED`). `fresh` is accepted for skapi-js code; every skapi-py read is already fresh.

Fixes and changes:

- **A passing failure no longer says the project does not exist.** The first call of a Skapi object reads the project's endpoint list from the CDN, and any failed read of it raised `NOT_EXISTS` ("The project ID does not exist"), so a sign-in could fail once with `NOT_EXISTS` and work when tried again. Now only a missing list (the CDN answers 403 or 404) raises `NOT_EXISTS`; a server fault raises `SERVER_ERROR`, a rate limit `RATE_LIMITED`, a cut-off answer `NETWORK_ERROR`, and no answer in time `TIMEOUT`, all safe to try again.
- **A wait for a forwarded request ends only with the server's answer.** A check that failed on the way (no network, `TIMEOUT`, a `429`, a server fault, a sign-in token refresh that got no answer) used to raise at once, so a machine that slept or lost the network turned a request that was still running into an error. Such a check is now tried again, at the next interval after the first failure and then twice as long each time, up to 30 seconds. A `401` refreshes the sign-in token once and the wait goes on; with no user signed in it waits for a sign in. A refusal from the server still raises, and a request that no longer exists raises `NOT_EXISTS`. This covers [`forward_request_poll()`](/api-reference/api-bridge#forward-request-poll), [`forward_request_stream()`](/api-reference/api-bridge#forward-request-stream) and `forward_request()` with `poll` or `stream`. See [When a read fails](/api-bridge/forward-request#when-a-read-fails).
- **Request status messages no longer reach your realtime callback.** When the same user sends requests with `notify` from another app (skapi-js 2.5.0 or later), the server sends status changes to all of that user's realtime connections. skapi-py handed them to your [`connect_realtime()`](/api-reference/realtime#connect-realtime) callback as `"private"` events with no sender and `"code": "CSR_STATUS"`. They now go to [`on_request_status()`](/api-reference/api-bridge#on-request-status) only.
- **New error codes for failures on the way.** A `5xx` answer (except `501`) raises `SERVER_ERROR` whatever its body says (before: the status number or the body's code), with the body on `cause`. A `429` without `Retry-After` raises `RATE_LIMITED` (before: `ERROR`), and in a file upload `TOO_MANY_REQUESTS`. The messages are the same words as before. See [Errors](/introduction/errors).
- **A sign-in token refresh that does not answer within 15 seconds raises `TIMEOUT`.** It used to wait as long as the connection stayed open (`timeout`, 120 seconds by default), holding every call that needed a token. The user stays signed in and the next call tries the refresh again. A refresh that answers late is still kept, unless a later refresh was already kept or was started for a profile change (then its older tokens are dropped).
- **`queue_exact` reads only the named queue on the server.** Requests queued before 2026-06-05 were stored under an older queue format and are not listed with `queue_exact: True`; list the queue without it to see those. `queue_exclude` pages can still come back short.
- `skapi.version` reads `"2.7.0"`.

skapi-js changes that need nothing here: the realtime stream relay and its end message (2.4.5; skapi-py reads streams by polling), and the 2.7.0 poll registry changes (one poll per request, stopping a poll, poll order within a queue, clock changes), because a skapi-py wait is a blocking call your code owns and its timers already use a clock that never goes back.

**2.5.0**

skapi-py 2.5.0 matches skapi-js 2.6.0.

New:

- **`source.can_modify_referencing_records`.** Post a record with `"source": {"can_modify_referencing_records": True}` and its uploader can change the `data`, `tags` and `index` of records other users post under it, or unlink them with `"reference": None`, through an ordinary [`post_record()`](/api-reference/database#post-record) with the other record's `record_id`. Nothing else of those records can change: not their table, access group, `readonly`, `unique_id`, `source`, subscription settings or files, and `reference` only to `None`. Private and read-only records cannot be edited this way. The setting can only be turned on when the record is created (the project owner and admins in access group 99 can turn it on later), and turned off at any time. Every record's `source` now has `can_modify_referencing_records` (`False` by default). See [Editing records that reference yours](/database/reference#editing-records-that-reference-yours).
- **`record["updated_by"]`.** When someone other than a record's uploader made its last update (the uploader of the record it references, the project owner or an admin), the record has `updated_by`, that user's ID. It goes away once the uploader updates the record again. It is not a `source` setting. See [The record](/database/fetch#the-record).

Fixes and changes:

- **`ip` is only for the uploader, the project owner and access group 99 admins.** Records read by anyone but their uploader, the project owner and admins in access group 99 come back with `"ip": ""` (`"0.0.0.0"` for a record a signed-out user posted from an IPv4 address, whose `user_id` still starts with `anonymous:`). `readonly` and `unique_id` are read as before. skapi-py reads such a record, and one with no `ip` at all, without errors.
- **`"reference": None` no longer lets a record into a higher access group.** A user can post a record in an access group above their own only when the request references a record in that group (a reply). Unlinking with `"reference": None`, or an update that keeps the record's reference but moves it to another access group, now raises `INVALID_REQUEST` with `User has no access to this group.`, like any other post above the user's access group.
- On the server, with no change needed in your code: removing or changing a record's `reference` no longer leaves it in reads by the old reference or in the old parent owner's feed, and uploaded HTML, SVG and other files a browser could run are served so that they cannot run as pages on the file address.
- `skapi.version` reads `"2.5.0"`.

**2.4.5**

Fixes and changes:

- **`NETWORK_ERROR` says why the connection failed.** The message was always just `Network error`, and the reason was only in `cause`. It is now `Network error: <reason>`, for example `Network error: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate`, so the reason shows on the last line of a traceback. That one is a Python setup problem on macOS: see [macOS: CERTIFICATE_VERIFY_FAILED](/introduction/getting-started#macos-certificate-verify-failed-on-the-first-call). The code is still `NETWORK_ERROR`.
- `skapi.version` reads `"2.4.5"`.

**2.4.4**

skapi-py 2.4.4 matches skapi-js 2.4.4. There was no skapi-py 2.4.2 or 2.4.3.

Fixes and changes:

- **Uploads are no longer cut off while they are still moving.** Python sends a request body in one piece and the socket limit covered all of it, so a file had to be fully sent within `timeout` (120 seconds by default): a large file on a slow connection failed partway through with `NETWORK_ERROR`. `upload_files()` now sends the file in small blocks, and `timeout` is how long an upload may go with nothing sent. Once the whole file is sent, its answer may take 5 × `timeout`. A stalled upload is listed in `errors` with the code `TIMEOUT` (`Upload timeout: ...`).
- **A request that stops moving fails with `TIMEOUT`.** When nothing is sent or received for `timeout` seconds, a call now raises `TIMEOUT` (`No response for 120 seconds.` with the default) instead of `NETWORK_ERROR`, so you can tell a dead connection from no connection. See [Errors](/introduction/errors).
- **Polling intervals under 1 second are refused.** The `poll` option of [`forward_request()`](/api-reference/api-bridge#forward-request), the `poll` of [`forward_request_poll()`](/api-reference/api-bridge#forward-request-poll) and the `poll` option of [`forward_request_stream()`](/api-reference/api-bridge#forward-request-stream) now raise `INVALID_PARAMETER` (`"poll" should be a number of milliseconds, 1000 or more.`) for a value under `1000`; before, any number of 0 or more was accepted. `poll: 0` on [`forward_request()`](/api-reference/api-bridge#forward-request) still means "do not poll", and `0` on [`forward_request_poll()`](/api-reference/api-bridge#forward-request-poll) still means the default, 1000. The same rule as skapi-js 2.4.4.
- `skapi.version` reads `"2.4.4"` (it read `"2.4.0"` in 2.4.1).

skapi-js 2.4.3 (signed-out reads no longer sign out) and the 2.4.4 request queue change need nothing here: skapi-py never signed out on a read, and it sends each request on its own instead of through a page-wide queue.

**2.4.0**

skapi-py 2.4.0 matches skapi-js 2.4.0.

Breaking changes (removed or renamed):

- **Removed: `secure_request()`.** Call your own API with [`forward_request()`](/api-bridge/forward-request) instead: store a key as a client secret on skapi.com, put `"$CLIENT_SECRET"` in a header your API checks, and send `"skapiHeaders": True` to tell your API who is calling. See [Telling the destination who is calling](/api-bridge/forward-request#telling-the-destination-who-is-calling).
- **Removed: `take_recovery_code()`.** The encryption recovery code is now shown once, in [`get_connection_info()`](/api-reference/connection#get-connection-info) as `"encryption_recovery"`: the first call after the code was created returns it in `"code"`, and every later call returns `"code": None` with a `"message"` saying what to do. See [Encryption recovery codes](/database/encryption#encryption-recovery-codes).
- **Renamed: `regenerate_recovery_code()` is now [`regenerate_encryption_recovery_code()`](/api-reference/encryption#regenerate-encryption-recovery-code)**, and it returns `{"encryptionRecoveryCode": ...}` instead of `{"recoveryCode": ...}`.
- **Renamed: `unlock_with_recovery_code()` is now [`unlock_encryption_with_recovery_code()`](/api-reference/encryption#unlock-encryption-with-recovery-code)**, and it returns `{"status", "repaired", "encryptionRecoveryCode"}` instead of `{"status", "repaired", "recoveryCode"}`.
- **Removed: the `minPasswordLength` encryption option.** It is no longer read. Encryption is as strong as the user's password, so ask your users for longer passwords in your own forms.
- **`unlock_encryption()` no longer sets up encryption.** It only opens encryption that was set up at the user's first login with their password. For an account that never did that (for example one only ever restored from saved tokens) it raises `NOT_EXISTS`, so data is never encrypted under a mistyped password. See [Unlocking](/database/encryption#unlocking).

Fixes and changes:

- **Private access keys expire after 1 hour**, and skapi-py gets a new one on its own before the old one runs out. A user who loses access to a private record loses it within the hour.
- **[`delete_files()`](/api-reference/database#delete-files) and `remove_bin` work for any file name**, including names with spaces or non-English characters, and with the `?t=` token URLs of files that are not public. They used to delete nothing for such names. See [Deleting files by URL](/database/files#deleting-files-by-url).
- **The remembered `unique_id`s are cleaned up.** After a record's `unique_id` changed, or the record was deleted (by ID, by `unique_id`, or by a query), the old `unique_id` still pointed at it in this object, so reading or writing by it reached the wrong record.
- **Reading the next page of a read by `reference` no longer starts over at page 1.**
- **Signing out or signing in as someone else clears what the previous user was handed**: private access keys and remembered `unique_id`s.
- **An expired session is kept when the network is down while it is restored.** Signed-in calls raise `NETWORK_ERROR` until the network is back; the session is not signed out.
- **One token refresh at a time.** Threads that need a fresh token at the same moment share one refresh, and `get_profile(refresh_token=True)` right after restoring a session whose saved tokens had expired asks the server once instead of twice.
- **A logout always wins over a token refresh that is still running.** The refresh no longer signs the user back in, and the call that waited for it raises `User login is required.`
- **The profile includes `phone_number_public`** when the account has a phone number. It was always left out.
- **[`forward_request()`](/api-bridge/forward-request) leaves a destination's own `status`, `chunks` or `more` alone.** A finished request whose answer has fields with those names (an API that replies `{"status": "pending"}`, for example) is returned as it is, instead of being polled forever or handed to `on_stream` as streamed text. An `on_stream` callback that raises does not stop the read: a warning is shown and the read goes on.
- **Removing access to an encrypted record re-encrypts its attached files instead of losing them.** Replacing the record's key used to leave the files encrypted under the old key, so nobody could open them, the owner included.
- **[`remove_private_record_access()`](/api-reference/database#remove-private-record-access) on an encrypted record replaces the key first, then removes the access**, so a failure leaves the access as it was. If the write that replaces the key fails, the newly encrypted file copies are deleted again.
- **A key replaced on another device is no longer used.** A grant, an update or `upload_files()` checks the record's key held in this session against the stored record first, so files and data are never encrypted under an old key.
- **An update that does not state the `table` no longer trusts a remembered access group** when it writes data: it reads the record's real group, so a record another device made non-private is not encrypted again.
- **Large encrypted records**: the newest payload file is read (older ones are tried only if it does not open), and the old ones are removed on the next update, also when the record becomes small enough not to need one.
- **Changing the access group of an encrypted record is all or nothing.** If a converted file fails to upload, the copies that did upload are removed, the change is refused, and the record keeps its original files.
- **Two devices logging in for the first time at once** no longer leave a second public key that nobody holds. Unlocking repairs an account left that way: it publishes the user's real public key again and removes the stray one. A user who pinned the stray fingerprint gets `ENCRYPTION_PEER_KEY_CHANGED` and must pin the new one.
- **`lock_encryption()` keeps an encryption recovery code that was not collected yet**: the next `get_connection_info()` still returns it, once. A logout drops it.
- **Reads made by other threads during a grant or a revoke get decrypted data.** They could receive the raw encrypted data.

**2.3.0**

- First release of skapi-py, the Python version of skapi-js 2.3.0.
