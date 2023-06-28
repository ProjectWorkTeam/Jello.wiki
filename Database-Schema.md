## Schema:

### Users
* UserID: Integer, PK, Auto-Increment
* firstName:String, Not Null
* lastName: String, Not Null
* Username: String, Not Null
* UserEmail: String, Not Null, Unique
* UserPassword: String, Not Null

### Boards
* BoardID: Integer, PK, Auto-Increment
* BoardName: String, Not Null
* OwnerID: Integer, FK References Users.UserID

### Lists
* ListID: Integer, PK, Auto-Increment
* ListName: String, Not Null
* BoardID: Integer, FK References Boards.BoardID

### Cards
* CardID: Integer, PK, Auto-Increment
* CardTitle: String, Not Null
* CardText: String
* ListID: Integer, FK References Lists.ListID

### CardComments
* CommentID: Integer, PK, Auto-Increment
* Content: String, Not Null
* CardID: Integer, FK References Cards.CardID
* UserID: Integer FK References Users.UserID

### BoardMembers
* ShareID: Integer, PK, Auto-Increment
* BoardID:Integer, FK References Boards.BoardID
* UserID: Integer, FK References Users.UserID

### Labels
* LabelID: Integer, PK, Auto-Increment
* LabelName: String, Not Null
* ColorCode: String, Not Null, Unique

### CardLabels
* RelationshipID: Integer, PK, Auto-Increment
* CardID: Integer, FK References Cards.CardID
* LabelID: Integer, FK References Labels.LabelID
