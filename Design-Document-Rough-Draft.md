# Objects:
### [DnDCampaign (Custom) ](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/DnDCampaign-(Custom-Object))
### [Campaign (standard) ](/EX-Salesforce-Training/Project-1---sinister-six-2-thistimeitspersonal/wiki/Campaign-(Standard-Object))

### User (standard)
### Custom Field List
- Email - Email
- Programming Languages - Picklist, Multi-select

### Purpose
The user object will be used both for employees and for customers, utilizing the Role Hierarchy as shown below:

* [Emperor (CEO)](#emperor)
  * [Dungeon King](#dungeon-king)
    * [Dungeon Lord](#dungeon-lord)
      * [Dungeon Master](#dungeon-master)
        * [Player](#player)
  * [High Mage](#high-mage)
    * [Black Mage (Developer)](#black-mage)
    * [White Mage (Administrator)](#white-mage)
  * [Tradesman](#tradesman)
    * [Goldsmith (Accountant)](#goldsmith)
    * [GuildMaster (HR)](#guildmaster)

### Emperor
#### Owner and CEO of the Travellers Tavern

### Dungeon King
#### Director of Operations for A realm

### Dungeon Lord
#### Regional Manager

### Dungeon Master
#### Ground-level employees, game runners

### Player
#### The customer

### High Mage
#### Head of IT

### Black Mage
#### System Developer

### White Mage
#### System Administrator

### Tradesman
#### Head of Human Resources

### Goldsmith
#### Accountant

### GuildMaster
#### Recruiter

### Character (custom)
- Character Name - Text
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





