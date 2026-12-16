# Tables and Access Groups

Every record lives in a **table**, in one **access group**. There is no schema to set up: a table is created by its first record and goes away when its last record is deleted.

A table is always written as a dict with its name and its access group:

```python
{"name": "posts", "access_group": "public"}
```

Table names are 1 to 256 characters long, with no control characters. `/`, `!`, `*`, `#` and `%` count as 3 characters each.

::: warning
Writing the table as a plain string, `"table": "posts"`, is deprecated in [get_records](/api-reference/database#get-records) and [delete_records](/api-reference/database#delete-records). It still means the `public` records of that table and raises a `DeprecationWarning` once. Always write `{"name", "access_group"}`.
:::

## Access groups

| `access_group` | Same as | Who can read the records |
|---|---|---|
| `"public"` | `0` | Anyone, signed in or not. |
| `"authorized"` | `1` | Any signed-in user. |
| `2` to `98` | | Users whose own access group is that number or higher. |
| `"admin"` | `99` | Admins and the project owner. |
| `"private"` | `"*"` | The uploader, and the users they [grant access](/database/private) to. |

A user reads records in access groups up to their own, which is the `access_group` in their profile (`skapi.user["access_group"]`). The project owner sets it on skapi.com. Records come back with `"public"`, `"authorized"`, `"admin"`, `"private"` or the number.

One table can hold records in several access groups. A query reads one table in one access group at a time:

```python
from skapi import Skapi, SkapiError

skapi = Skapi("<Project ID>")

public_notes = skapi.get_records({"table": {"name": "notes", "access_group": "public"}})
member_notes = skapi.get_records({"table": {"name": "notes", "access_group": "authorized"}})
```

## Who can write

**Signed-out callers** can create records in `"public"` only, and must write `"access_group": "public"` (or `0`). Otherwise:

| They try to | code | message |
|---|---|---|
| name another access group | `INVALID_PARAMETER` | `Unsigned users have no access to records with access group.` |
| leave `access_group` out | `INVALID_REQUEST` | `Public users can only post records to public tables.` |
| update a record | `INVALID_REQUEST` | `Public users cannot update existing records.` |
| set a `unique_id` | `INVALID_REQUEST` | `Public users cannot set unique_id for records.` |
| remove files | `INVALID_REQUEST` | `Public users cannot remove files from records.` |

They cannot delete records either: [delete_records](/api-reference/database#delete-records) needs a signed-in user. A record they create has a `user_id` that starts with `anonymous:`. It is temporary and names no user.

**Signed-in users** can post records to any access group up to their own, and to `"private"`. Above their own access group, a record must reference a record they were [granted private access](/database/private) to, and go no higher than that record's access group: see [References](/database/reference). They can update and delete only their own records, and not [read-only](/database/create#read-only-records) ones. Admins can delete any record.

## Reading while signed out

**Public records are for everyone, signed in or not.** Your users need an account to save their own data, not to read what is public:

```python
posts = skapi.get_records({"table": {"name": "posts", "access_group": "public"}})
```

Every other access group is refused to a signed-out caller, with `INVALID_PARAMETER`: `Unsigned users have no access to records with access group.`

::: warning
Public means public. Anyone who knows your Project ID can read every public record in full, also without your app. Never save personal or secret data in a public record.
:::

### Require Login

The server serves public records to everyone. This SDK looks at one project setting first, **Require Login**, and a project that has never set it counts as on. While it is on, [get_records](/api-reference/database#get-records) raises `REQUIRE_LOGIN` for a signed-out caller before anything is sent.

To read public records without asking for an account, sign in with [anonymous_login](/authentication/anonymous) when that happens. It makes a temporary account and needs no e-mail or password:

```python
try:
    posts = skapi.get_records({"table": {"name": "posts", "access_group": "public"}})
except SkapiError as err:
    if err.code != "REQUIRE_LOGIN":
        raise
    skapi.anonymous_login()
    posts = skapi.get_records({"table": {"name": "posts", "access_group": "public"}})
```

The message is `This project requires users to sign in before reading its database, so "get_records" is not available to a signed-out visitor.` Signed-in users are not affected, and neither are [get_tables, get_tags, get_indexes and get_unique_id](/database/index-tags#table-tag-and-index-information).

## Next

- [Creating Records](/database/create)
- [Fetching Records](/database/fetch)
- [Private Records](/database/private)
