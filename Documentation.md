# API Documentation


- [Users](#users)
  - [Create a new user](#post-users)
  - [Get information about a user](#get-usersuserid)
  - [Update user info](#put-usersuserid)
  - [Delete a user](#delete-usersuserid)

- [Boards](#boards)
  - [Create a new board](#post-boards)
  - [Get all boards owned by user](#get-boardsuserid)
  - [Get a specific board](#get-boardsboardid)
  - [Update a board](#put-boardsboardid)
  - [Delete a board](#delete-boardsboardid)
  - [Get members of a board](#get-boardsboardidmembers)
  - [Update members of a board](#post-boardsboardidmembers)
  - [Get all boards](#get-boards)

- [Lists](#lists)
  - [Create a new list](#post-lists)
  - [Get all lists for specific board](#get-listsboardid)
  - [Update a specific list](#put-listslistid)
  - [Delete a specific list](#delete-listslistid)

- [Cards](#cards)
  - [Create a new card](#post-cards)
  - [Update a card](#put-cardscardid)
  - [Get a specific card](#get-cardscardid)
  - [Get all cards for a specific list](#get-cardslistid)
  - [Delete a specific card](#delete-cardscardid)

- [Card Comments](#card-comments)
  - [Create a new comment](#post-cardcomments)
  - [Get all comments for a specific card](#get-cardcommentscardid)

- [Board Members](#board-members)
  - [Add a member to a board](#post-boardmembers)
  - [Get all members of a board](#get-boardmembersboardid)

- [Labels](#labels)
  - [Create a new label](#post-labels)
  - [Get a specific label](#get-labelslabelid)
  - [Update a label](#put-labelslabelid)
  - [Delete a label](#delete-labelslabelid)

## Users

### POST /users

**Description:** Create a new user

**Require Authentication:** False

**Request:**
- Method: POST
- URL: /api/users
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

**Error response: User already exists with the specified email**
- Status Code: 500
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

**Error response: User already exists with the specified username**
- Status Code: 500
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

**Error response: Body validation errors**
- Status Code: 400
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "Bad Request", 
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

### GET /users/{UserID}

**Description:** Get Information about a user

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/users/{UserID}
- Headers: 
    - Content-Type: application/json
- Body: None

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

**Error response: User not found**
- Status Code: 404
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "User not found"
    }
    ```

### PUT /users/{UserID}

**Description:** Update a user's information

**Require Authentication:** True

**Request:**
- Method: PUT
- URL: /api/users/{UserID}
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "firstName": "UpdatedFirstName",
      "lastName": "UpdatedLastName",
      "email": "updated.email@gmail.com",
      "username": "UpdatedUsername"
    }
    ```

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "User information updated successfully"
    }
    ```

**Error response: User not found**
- Status Code: 404
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "User not found"
    }
    ```

### DELETE /users/{UserID}

**Description:** Delete a specific user

**Require Authentication:** True

**Request:**
- Method: DELETE
- URL: /api/users/{UserID}
- Headers: 
    - Content-Type: application/json
- Body: None

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "User deleted successfully"
    }
    ```

**Error response: User not found**
- Status Code: 404
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "User not found"
    }
    ```
## Boards

### POST /boards

**Description:** Create a new board

**Require Authentication:** True

**Request:**
- Method: POST
- URL: /api/boards
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "boardName": "New Board",
      "ownerId": 1
    }
    ```

**Successful Response:**
- Status Code: 201
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "board": {
        "id": 1,
        "boardName": "New Board",
        "ownerId": 1
      }
    }
    ```

**Error response: Invalid owner ID**
- Status Code: 400
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "Invalid owner ID"
    }
    ```

### GET /boards/{UserID}

**Description:** Get all boards owned by a user

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/boards/{UserID}
- Headers: 
    - Content-Type: application/json
- Body: None

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "boards": [
        {
          "id": 1,
          "boardName": "Board 1",
          "ownerId": {UserID}
        },
        {
          "id": 2,
          "boardName": "Board 2",
          "ownerId": {UserID}
        }
      ]
    }
    ```

**Error response: No boards found**
- Status Code: 404
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "No boards found"
    }
    ```

### GET /boards/{BoardID}

**Description:** Get a specific board

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/boards/{BoardID}
- Headers: 
    - Content-Type: application/json
- Body: None

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "board": {
        "id": {BoardID},
        "boardName": "Board Name",
        "ownerId": 1
      }
    }
    ```

**Error response: Board not found**
- Status Code: 404
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "Board not found"
    }
    ```

### PUT /boards/{BoardID}

**Description:** Update a board

**Require Authentication:** True

**Request:**
- Method: PUT
- URL: /api/boards/{BoardID}
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "boardName": "Updated Board Name"
    }
    ```

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "Board updated successfully",
      "board": {
        "id": {BoardID},
        "boardName": "Updated Board Name",
        "ownerId": 1
      }
    }
    ```

**Error response: Board not found**
- Status Code: 404
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "Board not found"
    }
    ```

### DELETE /boards/{BoardID}

**Description:** Delete a specific board

**Require Authentication:** True

**Request:**
- Method: DELETE
- URL: /api/boards/{BoardID}
- Headers: 
    - Content-Type: application/json
- Body: None

**Successful Response:**
- Status Code: 200
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "Board deleted successfully"
    }
    ```

**Error response: Board not found**
- Status Code: 404
- Headers: 
    - Content-Type: application/json
- Body:
    ```
    {
      "message": "Board not found"
    }
    ```
## Lists

### POST /lists

**Description:** Create a new list

**Require Authentication:** True

**Request:**
- Method: POST
- URL: /api/lists
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "ListName": "My First List",
      "BoardID": 1
    }
    ```

**Successful Response:**
- Status Code: 201
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "list": {
        "ListID": 1,
        "ListName": "My First List",
        "BoardID": 1
      }
    }
    ```

**Error response: Board not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Board not found"
    }
    ```

### GET /lists/{boardID}

**Description:** Get all lists for a specific board

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/lists/{boardID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "lists": [
        {
          "ListID": 1,
          "ListName": "List 1",
          "BoardID": 1
        },
        {
          "ListID": 2,
          "ListName": "List 2",
          "BoardID": 1
        }
      ]
    }
    ```

**Error response: No lists found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "No lists found"
    }
    ```

### PUT /lists/{listID}

**Description:** Update a specific list

**Require Authentication:** True

**Request:**
- Method: PUT
- URL: /api/lists/{listID}
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "ListName": "Updated List Name"
    }
    ```

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "List updated successfully",
      "list": {
        "ListID": 1,
        "ListName": "Updated List Name",
        "BoardID": 1
      }
    }
    ```

**Error response: List not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "List not found"
    }
    ```

### DELETE /lists/{listID}

**Description:** Delete a specific list

**Require Authentication:** True

**Request:**
- Method: DELETE
- URL: /api/lists/{listID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "List deleted successfully"
    }
    ```

**Error response: List not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "List not found"
    }
    ```
## Cards

### POST /cards

**Description:** Create a new card

**Require Authentication:** True

**Request:**
- Method: POST
- URL: /api/cards
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "CardTitle": "My First Card",
      "CardText": "This is my first card",
      "ListID": 1
    }
    ```

**Successful Response:**
- Status Code: 201
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "card": {
        "CardID": 1,
        "CardTitle": "My First Card",
        "CardText": "This is my first card",
        "ListID": 1
      }
    }
    ```

**Error response: List not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "List not found"
    }
    ```

### GET /cards/{cardID}

**Description:** Get a specific card

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/cards/{cardID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "card": {
        "CardID": 1,
        "CardTitle": "My First Card",
        "CardText": "This is my first card",
        "ListID": 1
      }
    }
    ```

**Error response: Card not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Card not found"
    }
    ```

### GET /cards/{listID}

**Description:** Get all cards for a specific list

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/cards/{listID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "cards": [
        {
          "CardID": 1,
          "CardTitle": "Card 1",
          "CardText": "This is Card 1",
          "ListID": 1
        },
        {
          "CardID": 2,
          "CardTitle": "Card 2",
          "CardText": "This is Card 2",
          "ListID": 1
        }
      ]
    }
    ```

**Error response: No cards found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "No cards found"
    }
    ```
    
## CardComments

### POST /cardComments

**Description:** Create a new card comment

**Require Authentication:** True

**Request:**
- Method: POST
- URL: /api/cardComments
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "Content": "This is my comment",
      "CardID": 1
    }
    ```

**Successful Response:**
- Status Code: 201
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "comment": {
        "CommentID": 1,
        "Content": "This is my comment",
        "CardID": 1
      }
    }
    ```

**Error response: Card not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Card not found"
    }
    ```

### GET /cardComments/{cardID}

**Description:** Get all comments for a specific card

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/cardComments/{cardID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "comments": [
        {
          "CommentID": 1,
          "Content": "Comment 1",
          "CardID": 1
        },
        {
          "CommentID": 2,
          "Content": "Comment 2",
          "CardID": 1
        }
      ]
    }
    ```

**Error response: No comments found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "No comments found"
    }
    ```
## BoardMembers

### POST /boardMembers

**Description:** Add a member to a board

**Require Authentication:** True

**Request:**
- Method: POST
- URL: /api/boardMembers
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "BoardID": 1,
      "UserID": 1
    }
    ```

**Successful Response:**
- Status Code: 201
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "member": {
        "ShareID": 1,
        "BoardID": 1,
        "UserID": 1
      }
    }
    ```

**Error response: Board not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Board not found"
    }
    ```

### GET /boardMembers/{boardID}

**Description:** Get all members of a board

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/boardMembers/{boardID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "members": [
        {
          "ShareID": 1,
          "BoardID": 1,
          "UserID": 1
        },
        {
          "ShareID": 2,
          "BoardID": 1,
          "UserID": 2
        }
      ]
    }
    ```

**Error response: No members found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "No members found"
    }
    ```
## Labels

### POST /labels

**Description:** Create a new label

**Require Authentication:** True

**Request:**
- Method: POST
- URL: /api/labels
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "LabelName": "Label 1",
      "ColorCode": "#FF0000"
    }
    ```

**Successful Response:**
- Status Code: 201
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "label": {
        "LabelID": 1,
        "LabelName": "Label 1",
        "ColorCode": "#FF0000"
      }
    }
    ```

**Error response: Label name already exists**
- Status Code: 500
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Label name already exists"
    }
    ```

**Error response: Maximum limit reached**
- Status Code: 400
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Maximum limit reached. You can only create 30 labels."
    }
    ```

### GET /labels/{labelID}

**Description:** Get a specific label by ID

**Require Authentication:** True

**Request:**
- Method: GET
- URL: /api/labels/{labelID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "label": {
        "LabelID": 1,
        "LabelName": "Label 1",
        "ColorCode": "#FF0000"
      }
    }
    ```

**Error response: Label not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Label not found"
    }
    ```

### PUT /labels/{labelID}

**Description:** Update a label

**Require Authentication:** True

**Request:**
- Method: PUT
- URL: /api/labels/{labelID}
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "LabelName": "Updated Label",
      "ColorCode": "#00FF00"
    }
    ```

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Label updated successfully",
      "label": {
        "LabelID": 1,
        "LabelName": "Updated Label",
        "ColorCode": "#00FF00"
      }
    }
    ```

**Error response: Label not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Label not found"
    }
    ```

### DELETE /labels/{labelID}

**Description:** Delete a label

**Require Authentication:** True

**Request:**
- Method: DELETE
- URL: /api/labels/{labelID}

**Successful Response:**
- Status Code: 200
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Label deleted successfully"
    }
    ```

**Error response: Label not found**
- Status Code: 404
- Headers:
  - Content-Type: application/json
- Body:

    ```json
    {
      "message": "Label not found"
    }
    ```