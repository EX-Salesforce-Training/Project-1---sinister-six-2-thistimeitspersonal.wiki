# Objects:
## DnDCampaign (custom)
- Identifier - Auto Number, DnDCampaign-{0000}, start at 1
- Campaign - Lookup Relationship, Campaign standard object
- Dungeon Master - Lookup Relationship, User standard object
- Region - Lookup Relationship, Region custom object
- Party - Lookup Relationship, Party custom object
- General Notes - Text Area (255)
- Summary - Text Area (255)
- Next Session - Date/Time
- Status - Picklist
- URL - URL (255)
- Address - Text (40)

## Campaign (standard)
-

## User (standard)
- Email - Email
- Programming Languages - Picklist, Multi-select

## Character (custom)
- Name - Text(30)
- Player - Lookup relationship, User standard object
- Dead - Checkbox
- Class - Picklist
- Party - Lookup relationship, Party custom object
- Race - Picklist
- Strength - Number (2,0)
- Intelligence - Number (2,0)
- Dexterity - Number (2,0)
- Constitution - Number (2,0)
- Charisma - Number (2,0)
- Wisdom - Number (2,0)
- General Notes - Text Area (255)

## Session (custom)
- DnDCampaign - Master-Detail relationship
- Number - number (3,1)
- Scheduled - Date/Time
- Name - text (80)
- Status - Picklist
- Summary - Text Area (255)

## Realm (custom)
- Name - Text (80)
- Dungeon King - Lookup Relationship, standard user object
- Includes States - Picklist, multi-select

## Region (custom)
- City, Text(40)
- Dungeon Lord, Lookup relationship, User Standard Object
- Realm - Lookup relationship, Realm custom object
- Name - Text (80)
- State - picklist





