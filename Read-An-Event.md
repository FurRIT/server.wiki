# Read An Event

Read data for the specified event.

## HTTP Request

**URI:** `/event/{event-id}`\
**Method:** `GET`

## Request Parameters

### Path Parameters

Name | Type | Description | Required
:--- | :--- | :--- | :---:
**event-id** | `integer<int64>` | Unique identifier for the specified event.<br /><br />`>= 1`<br />Example: `420` | **!**

## Responses

### Success

<details>
<summary><code>200</code>: <code>OK</code></summary><br />

Successfully read event.

**Content Type:** `application/json`

<details open>
<summary><b>Schema</b></summary>

```js
{
  status: Integer<int32>
  message: String
  data: {
    id: Integer<int64>
    summery: String
    description: String
    location: String
    organizer: Member
    attendees: Member[]
    allDay: Boolean
    dateTimeStart: String<date-time>
    dateTimeEnd: String<date-time>
  }
}
```
</details>

<details open>
<summary><b>JSON Response Example</b></summary>

```json
{
  "status": 200
  "message": "Successfully read event",
  "data": {
    "id": 420,
    "summery": "Field Day",
    "description": "An outing with friends at the park.",
    "location": "The Park",
    "organizer": {"@type": "Member"},
    "attendees": [ {"@type": "Attendee"} ]
    "allDay": false,
    "dateTimeStart": "2023-07-01 09:30:00",
    "dateTimeEnd": "2023-07-01 14:30:00`"
  }
}
```
</details>
</details>

### Failure

<details>
<summary><code>400</code>: <code>BAD REQUEST</code></summary><br />

Malformed event id provided.

**Content Type:** `application/json`

<details open>
<summary><b>Schema</b></summary>

```js
{
  status: Integer<int32>
  message: String
  data: {
    erroneousFields: [
      {
        name: String
        message: String
      }
    ]
  }
}
```
</details>

<details open>
<summary><b>JSON Response Example</b></summary>

```json
{
  "status": 400
  "message": "Malformed event id provided.",
  "data": {
    "erroneousFields": [
      {
        "name": "event-id",
        "message": "Not a valid event id number."
      }
    ]
  }
}
```
</details>
</details>

<details>
<summary><code>401</code>: <code>UNAUTHORIZED</code></summary><br />

Unauthorized attempt to read an event. Users must be authenticated, first.

**Content Type:** `application/json`

<details open>
<summary><b>Schema</b></summary>

```js
{
  status: Integer<int32>
  message: String
}
```
</details>

<details open>
<summary><b>JSON Response Example</b></summary>

```json
{
  "status": 401
  "message": "Unauthorized action. Please authenticate before trying again.",
}
```
</details>
</details>

<details>
<summary><code>404</code>: <code>NOT FOUND</code></summary><br />

Unable to find an event with the provided id.

**Content Type:** `application/json`

<details open>
<summary><b>Schema</b></summary>

```js
{
  status: Integer<int32>
  message: String
}
```
</details>

<details open>
<summary><b>JSON Response Example</b></summary>

```json
{
  "status": 404
  "message": "Event not found with the provided id.",
}
```
</details>
</details>

### Error

<details>
<summary><code>500</code>: <code>INTERNAL SERVER ERROR</code></summary><br />

A server error occurred creating the event.\
\* `data` object only returned in non-production environments.

**Content Type:** `application/json`

<details open>
<summary><b>Schema</b></summary>

```js
{
  status: Integer<int32>
  message: String
  data: [
    {
      name: String
      message: String
      cause: Error{}
    }
  ]
}
```
</details>

<details open>
<summary><b>JSON Response Example</b></summary>

```json
{
  "status": 500
  "message": "A server error occurred reading the event. Please try again.",
  "data": [
    {
      "name": "DatabaseConnectionError",
      "message": "Unable to connect to the database."
      "cause": {}
    }
  ]
}
```
</details>
</details>