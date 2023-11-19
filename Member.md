# Member

Member of the organization.

### JSON Example

```json
{
  "id": 69,
  "picture": "default_picture.png",
  "name": "Ritchie",
  "pronouns": "they/them/theirs",
  "aboutMe": "I'm a Computer Science undergrad from upstate New York who loves singing, dancing, and stealing things :3 ",
  "species": "platypus bear",
  "aboutFursona": "They are a 400 ft tall purple platypus bear with pink horns and silver wings.",
  "birthday": "2000-06-21",
  "birthdayShared": "true",
  "currentResidence": "Rochester, NY",
  "hometown": "The Fire Nation",
  "dateJoined": "2020-08-15",
  "affiliation": "student",
  "major": "Computer Science",
  "startYear": "2020",
  "graduationYear": "2025",
  "role": "user",
  "verified": "true",
  "enabled": "true"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**id** | `integer<int64>` | Unique identifier for the given member. Auto-generated.<br /><br />`>= 1`<br />Example: `69` | **!**
**picture** | `String` | Profile picture filename.<br /><br />`<= 256 characters`<br />Default: `default_picture.png` | 
**name** | `String` | Preferred name to be called by other members.<br /><br />`<= 256 characters`<br />Example: `Ritchie` | **!**
**pronouns** | `String` | Preferred pronouns to be used by other members.<br /><br />`<= 256 characters`<br />Example: `they/them/theirs` |
**aboutMe** | `String` | Member-written bio about themselves.<br /><br />`<= 2048 characters`<br />Example: `I'm a Computer Science undergrad from upstate New York who loves singing, dancing, and stealing things :3` |
**species** | `String` | Member's primary fursona species.<br /><br />`<= 256 characters`<br />Example: `platypus bear` |
**aboutFursona** | `String` | Member-written bio about their primary fursona.<br /><br />`<= 2048 characters`<br />Example: `They are a 400 ft tall purple platypus bear with pink horns and silver wings.` |
**birthday** | `String<date>` | Date of birth. Used to verify age.<br /><br />Example: `2000-06-21`<br /> | **!**
**birthdayShared** | `boolean` | Whether to display this member's birthday to other members.<br /><br />Default: `true` | **!**
**currentResidence** | `String` | Where the member currently lives.<br /><br />Example: `Rochester, NY` |
**hometown** | `String` | Where the member is from originally.<br /><br />Example: `The Fire Nation` |
**dateJoined** | `String<date>` | Date this member joined the community.<br /><br />Example: `2020-08-15` | **!**
**affiliation** | `String<enum>` | Relationship role with the university.<br />Allowed values:<ul><li>`student`</li><li>`alumni`</li><li>`faculty`</li><li>`staff`</li><li>`guest`</li><li>`former`</li></ul><br />Example: `student` | **!**
**major** | `String` | Field of study or department at the university.<br /><br />Example: `Computer Science` | **!**
**startYear** | `integer<int32>` | Year started at the university.<br /><br />`>= 1965`<br />`<= 2099`<br />Example: `2020` | **!**
**graduationYear** | `integer<int32>` | Year graduated or expected to graduate from the university.<br /><br />`>= 1965`<br />`<= 2099`<br />Example: `2025` |
**role** | `String<enum>` | Permissions role the member has when using the applications.<br />Allowed values:<ul><li>`admin`</li><li>`user`</li></ul><br />Default: `user` | **!**
**verified** | `boolean` | Whether the member's university affiliation was verified.<br /><br />Default: `false` | **!**
**enabled** | `boolean` | Whether the member's account is enabled for use.<br /><br />Default: `true` | **!**

## Verification Code

University affiliation verification codes generated for members.

### JSON Example

```json
{
  "member": {"@type": "Member"},
  "code": "A3B2C",
  "dateCreated": "2023-07-01"
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**member** | [[Member]] | Member with a connected service. | **!**
**code** | `String` | 5-digit Alphanumeric verification code.<br /><br />Example:`A3B2C` | **!**
**dateCreated** | `String<date>` | Date the verification code was generated.<br /><br />Example: `2023-07-01` | **!**

## Connected Service

External services connected to the member's account.

### JSON Example

```json
{
  "member": {"@type": "Member"},
  "service": "telegram",
  "id": 123456789
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**member** | [[Member]] | Member with a connected service. | **!**
**service** | `String<enum>` | Name of the supported connected service.<br />Supported services:<ul><li>`telegram`</li><li>`discord`</li></ul> | **!**
**id** | `integer<int64>` | User ID number of the member's account on the connected service.<br /><br />`>= 1`<br />Example: `62142069` | **!**