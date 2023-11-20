# Summons

Members can be summoned to a group chat / server channel when a specified word is said within it. Inspired by the film Beetlejuice.

### JSON Example

```json
{
  "id": 3,
  "title": "Paw Lovers",
  "keywords": ["paws", "pawbs", "beans"],
  "summonOn": 3,
  "cooldown": 900,
  "timeLimit": 3600,
  "members": [ {"@type": "Member"} ]
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**id** | `integer<int64>` | Unique identifier for the given summon. Auto-generated.<br /><br />`>= 1`<br />Example: `3` | **!**
**title** | `String` | Descriptive title of the summon.<br /><br />`<= 256 characters`<br />Example: `Paw Lovers` | **!**
**keywords** | `String[]` | String array of words that will trigger a summons<br /><br />`<= 256 characters`<br />Example: `["paws", "pawbs", "beans"]` | **!**
**summonOn** | `integer<int32>` | Number of times a keyword needs to be mentioned to trigger a summons.<br /><br />`>= 1`<br />Default: `3` | **!**
**cooldown** | `integer<int32>` | Minimum time in seconds between summonings. Default is 15 minutes.<br /><br />Default: `900` | **!**
**timeLimit** | `integer<int32>` | Time limit in seconds within which a keyword must be mentioned the number of times specified by `summonOn`. Default is 1 hour.<br /><br />Default: `3600` | **!**
**members** | Array[ [[Member]] ] | List of members from which one is randomly selected to summon. |
