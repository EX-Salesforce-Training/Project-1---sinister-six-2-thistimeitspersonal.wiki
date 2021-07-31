# Objects:
### [DnDCampaign (Custom) ](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/DnDCampaign-(Custom-Object))
### [Campaign (standard) ](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Campaign-(Standard-Object))
### [User (standard)](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/User-(Standard-Object))
### [Character (custom)](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Character-(Custom-Object))

### Session (custom)
- Session Name - text
- DnDCampaign - Master-Detail relationship
- Number - number (3,1)
- Scheduled - Date/Time
- Status - Picklist
- Summary - Text Area (255)

### Realm (custom)
- Realm Name - Text
- Dungeon King - Lookup Relationship, standard user object
- Includes States - Picklist, multi-select

### Region (custom)
- Region Name - Text
- City, Text(40)
- Dungeon Lord, Lookup relationship, User Standard Object
- Realm - Lookup relationship, Realm custom object
- State - picklist





