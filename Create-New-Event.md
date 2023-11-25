# Create a New Event

Create a new event with the provided details.

## HTTP Request

**URI:** `/event`\
**Method:** `POST`

## Request Parameters

### Body Parameters

**Content Type:** `application/x-www-form-urlencoded`

Name | Type | Description | Required
:--- | :--- | :--- | :---:
**summery** | `String` | A short title or subject for the event.<br /><br />`<= 256 characters`<br />Example: `Field Day` | **!**
**description** | `String` | A more complete description of the event.<br /><br />`<= 2048 characters`<br />Example: `An outing with friends at the park.` | **!**
**location** | `String` | The intended venue for the event.<br /><br />`<= 256 characters`<br />Example: `The Park` | **!**
**organizer** | `Integer<int64>` | ID number of [[Member]] putting together the event. | **!**
**allDay** | `Boolean` | Whether the event is scheduled for full days without specific start or end times.<br /><br />Example: `false` | **!**
**dateTimeStart** | `String<date-time>` | Date and time when the event is scheduled to commence. For all-day events, the time portion is set to `00:00:00`.<br /><br />Example: `2023-07-01 09:30:00` | **!**
**dateTimeEnd** | `String<date-time>` | Date and time when the event is scheduled to conclude. For all-day events, the time portion is set to `00:00:00`.<br /><br />Example: `2023-07-01 14:30:00` | **!**

## Responses

### Success

<details>
<summary><code>201</code>: <code>CREATED</code></summary><br />

Successfully created a new event.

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
    organizer: Integer<int32>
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
  "status": 201
  "message": "Successfully created event",
  "data": {
    "id": 420,
    "summery": "Field Day",
    "description": "An outing with friends at the park.",
    "location": "The Park",
    "organizer": 69,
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

Unable to create an event with the provided details.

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
  "message": "Failed to create event",
  "data": {
    "erroneousFields": [
      {
        "name": "description",
        "message": "Description too long."
      }, {
        "name": "startDate",
        "message": "Not a valid date-time string."
      }
    ]
  }
}
```
</details>
</details>

<details>
<summary><code>401</code>: <code>UNAUTHORIZED</code></summary><br />

Unauthorized attempt to create an event. Users must be authenticated, first.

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
  "message": "A server error occurred creating the event. Please try again.",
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