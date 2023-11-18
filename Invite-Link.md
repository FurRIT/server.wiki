# Invite Link

Links to join group chats, servers, and other platforms are centrally managed.

### JSON Example

```json
{
  "id": 42,
  "title": "Physics Nerds",
  "description": "A group chat for those who love discussing physics.",
  "url": "https://t.me/invite_code",
  "affiliation": "member",
  "nsfw": "false"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**id** | `integer<int64>` | Unique identifier for the given invite link. Auto-generated.<br /><br />`>= 1`<br />Example: `42` | **!**
**title** | `String` | Title of the group or server to which the invite leads.<br /><br />`<= 256 characters`<br />Example: `Physics Nerds` | **!**
**description** | `String` | Description of the linked group or server.<br /><br />`<= 256 characters`<br />Example: `A group chat for those who love discussing physics.` | **!**
**url** | `String<url>` | Invite link url.<br /><br />`<= 256 characters`<br />Example: `https://t.me/invite_code` | **!**
**affiliation** | `String<enum>` | How the linked group or server is affiliated with the organization. Whether it be a part of the organization, owned by a member of the organization, or a 3rd party external link.<br />Allowed values:<ul><li>`organization`</li><li>`member`</li><li>`external`</li></ul><br />Example: `member` | **!**
**nsfw** | `boolean` | Whether the linked group or server is 18+ and Not Safe For Work.<br /><br />Example: `false` | **!**