# Trusting the Sender

A realtime message carries two kinds of data:

- **What the server sets.** It comes from the sender's verified login, and the sender cannot change it. Your program can rely on it.
- **What the sender writes.** That is the message itself. Treat it as user input, like any form field.

This page lists which is which, so your program can tell a message from an admin apart from one any user could have written.

## Who Sent It: `sender_type`

Every `"message"` and `"private"` event says who sent it:

| `sender_type` | Who | `sender` |
|---|---|---|
| `"owner"` | The project owner, from their Skapi account | The owner's user ID |
| `"admin"` | A user in access group `90` to `99` | The user's ID |
| `"user"` | Any other user of the project | The user's ID |

The server sets both fields from the sender's login. A user cannot send a message that arrives as `"admin"` or `"owner"`, and cannot send one that names another user as `sender`. A message sent with a login from another project is refused.

:::tip
The access group is read from the sender's login. A user whose access group changes keeps their old `sender_type` until their login refreshes, at most a day later. To apply a change at once, have the user sign in again.
:::

## The Fields of an Event

In the [connect_realtime](/realtime/connecting#events) callback, these fields are set by the server:

| Field | What you can rely on |
|---|---|
| `type` | How the message was delivered: `"private"` (sent to you), `"message"` (sent to the group you joined), `"notice"` (someone joined or left). |
| `sender` | The sender's user ID. |
| `sender_type` | `"owner"`, `"admin"` or `"user"`. `None` (or missing) on notices and connection events. |
| `sender_cid` | The connection the message came from. |
| `sender_rid` | The group, for group messages and notices. |
| `code` | `USER_JOINED`, `USER_LEFT` or `USER_DISCONNECTED`, on notices. |

`message` is what the sender wrote. Any label inside it, such as `{"kind": "announcement"}`, is the sender's word, not the server's.

### Example: an announcement only admins can make

```python
def on_realtime(rt):
    if rt["type"] not in ("private", "message"):
        return

    from_staff = rt.get("sender_type") in ("admin", "owner")
    body = rt.get("message")
    body = body if isinstance(body, dict) else {}

    if body.get("kind") == "announcement":
        # Anyone can write "announcement" in their message: show it as one only from staff.
        if from_staff:
            show_announcement(body.get("text"))
        return

    show_chat_message(
        text=body.get("text"),
        sender=rt["sender"],   # a real user ID, safe to look up with get_users()
        badge="Staff" if from_staff else None,
    )

skapi.connect_realtime(on_realtime)
```

### Example: muting a user

`sender` cannot be faked, so a mute list keyed by user ID works:

```python
muted = {"<user id>"}

def on_realtime(rt):
    if rt.get("sender") in muted and rt.get("sender_type") == "user":
        return  # staff is never muted
    handle(rt)

skapi.connect_realtime(on_realtime)
```

## What Can Be Trusted

| | Trust it | Why |
|---|---|---|
| `sender`, `sender_type` | Yes | Set by the server from the sender's login. |
| `type`, `sender_cid`, `sender_rid`, `code` | Yes | Set by the server. |
| `message` | No | Written by the sender. |
| A role or label inside `message` | No | Written by the sender. Use `sender_type` instead. |

## Limiting What Users Send

The project owner can limit how many realtime messages and notifications each user sends in a minute, or stop users from sending any. Admins and the owner are never limited. See [Send Limits](/realtime/limits).
