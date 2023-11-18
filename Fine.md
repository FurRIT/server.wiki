# Fine

Members are fined $350 for saying "awoo" or some derivative in an affiliated group chat / server.

### JSON Example

```json
{
  "member": {"@type": "Member"},
  "fines": 1750
}
```

### Properties

Property | Type | Description | Required |
:--- | :--- | :--- | :---:
**member** | [[Member]] | Member being fined. | **!**
**fines** | `integer<int64>` | Running total of fines accrued. | **!**