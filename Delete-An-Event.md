# Delete An Event

Delete the specified event.

## HTTP Request

**URI:** `/event/{event-id}`\
**Method:** `DELETE`

## Request Parameters

### Path Parameters

Name | Type | Description | Required
:--- | :--- | :--- | :---:
**event-id** | `integer<int64>` | Unique identifier for the specified event.<br /><br />`>= 1`<br />Example: `420` | **!**

## Responses

### Success

<details open>
<summary><code>204</code>: <code>NO CONTENT</code></summary><br />
Successfully deleted the specified event.
</details>

### Failure

<details>
<summary><code>400</code>: <code>BAD REQUEST</code></summary><br />

Unable to delete the specified event with the provided id.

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
  "message": "Failed to delete event",
  "data": {
    "erroneousFields": [
      {
        "name": "event-id",
        "message": "Malformed event id number."
      }
    ]
  }
}
```
</details>
</details>

<details>
<summary><code>401</code>: <code>UNAUTHORIZED</code></summary><br />

Unauthorized attempt to delete an event. Users must be authenticated, first.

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

A server error occurred deleting the specified event.\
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
  "message": "A server error occurred deleting the event. Please try again.",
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