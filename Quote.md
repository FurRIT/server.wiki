# Quote

A message sent in a group chat or server saved for posterity.

### JSON Example

```json
{
  "id": 621,
  "text": "The quick brown fox jumps over the lazy dog.",
  "date": "2020-03-15",
  "authoredBy": {"@type": "Member"},
  "quotedBy": {"@type": "Member"},
  "nsfw": "false",
  "messageLink": "https://t.me/c/chat_id/message_id"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**id** | `integer<int64>` | Unique identifier for the given quote. Auto-generated.<br /><br />`>= 1`<br />Example: `621` | **!**
**text** | `String` | Message text being quoted.<br /><br />`<= 4096 characters`<br />Example: `The quick brown fox jumps over the lazy dog.` | **!**
**date** | `String<date>` | Date on which the quoted message was authored.<br /><br />Example: `2020-03-15` | **!**
**authoredBy** | [[Member]] | Member who wrote the quoted message | **!**
**quotedBy** | [[Member]] | Member who quoted this message | **!**
**nsfw** | `boolean` | Whether the quote has been flagged as adult (18+) and Not Safe For Work.<br /><br />Example: `false` | **!**
**messageLink** | `String<url>` | Link to the original message in the group chat or server of origin.<br /><br />Example: `https://t.me/c/chat_id/message_id` | **!**