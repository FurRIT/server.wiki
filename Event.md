# Event
Social activities hosted for members of the organization to attend.

### JSON Example

```json
{
  "id": "420",
  "summery": "Field Day",
  "description": "An outing with friends at the park.",
  "location": "The Park",
  "organizer": {"@type": "Member"},
  "attendees": [ {"@type": "Attendee"} ],
  "allDay": "false",
  "dateTimeStart": "2023-07-01 09:30:00",
  "dateTimeEnd": "2023-07-01 14:30:00`"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**id** | `integer<int64>` | Unique identifier for the given event. Auto-generated.<br /><br />`>= 1`<br />Example: `420` | **!**
**summery** | `String` | A short title or subject for the event.<br /><br />`<= 256 characters`<br />Example: `Field Day` | **!**
**description** | `String` | A more complete description of the event.<br /><br />`<= 2048 characters`<br />Example: `An outing with friends at the park.` | **!**
**location** | `String` | The intended venue for the event.<br /><br />`<= 256 characters`<br />Example: `The Park` | **!**
**organizer** | [[Member]] | Member putting together the event. | **!**
**attendees** | Array[[Attendee](#attendee)] | List of attendees and their respective participation status. |
**allDay** | `boolean` | Whether the event is scheduled for full days without specific start or end times.<br /><br />Example: `false` | **!**
**dateTimeStart** | `String<date-time>` | Date and time when the event is scheduled to commence. For all-day events, the time portion is set to `00:00:00`.<br /><br />Example: `2023-07-01 09:30:00` | **!**
**dateTimeEnd** | `String<date-time>` | Date and time when the event is scheduled to conclude. For all-day events, the time portion is set to `00:00:00`.<br /><br />Example: `2023-07-01 14:30:00` | **!**

## Attendee
A member and their respective participation status for an event.

### JSON Example
```json
{
  "attendee": {"@type": "Member"},
  "participationStatus": "accepted"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**attendee** | [[Member]] | Member reporting their attendance for an event. | **!**
**participationStatus** | `String<enum>` | Status of the member's participation at an event. RSVP.<br />Allowed values:<ul><li>`accepted`</li><li>`declined`</li><li>`tentative`</li></ul> | **!**
