# Schema 

## 1. Users
| column name     | data type | details                    |
|-----------------|-----------|----------------------------|
| id              | integer   | null: false                |
| email           | string    | null: false                |
| session_token   | string    | null: false, unique: index |
| password_digest | string    | null: false                |
| name            | string    | null: false                |
### User Model Associations & Validations


## 2. Workareas
| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id          | integer   | null: false                     |
| name        | string    | null: false                     |
| owner_id    | big int   | null: false, foreign_key: users |
| image_url   | string    |                                 |
### Workarea Model Associations & Validations

## 3. Pods

### Pod Model Associations & Validations
| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id          | integer   | null: false                     |
| name        | string    | null: false                     |
| admin_id    | big int   | null: false, foreign_key: users |
| private     | boolean   | null: false                     |

## 4. Messages: all the user messages 
| column name  | data type | details                                             |
|--------------|-----------|-----------------------------------------------------|
| id           | integer   | null: false                                         |
| body         | text      | null: false                                         |
| author_id    | big int   | null: false, foreign_key: users                     |
| message_type | string    | null: false                                         |
| message_key  | string    | null: false, foreign_key: dependent on message_type |

### Message Model Associations & Validations


## 5. Direct Messages
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | null: false                         |
| workarea_id | big int   | null: false, foreign_key: workareas |

### Direct Message Model Associations & Validations

## 6. Group chats
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | null: false                         |
| workarea_id | big int   | null: false, foreign_key: workareas |

### Group Chat Model Associations & Validations

## 7. Memberships
| column name     | data type | details                                                |
|-----------------|-----------|--------------------------------------------------------|
| id              | integer   | null: false                                            |
| user_id         | big int   | null: false, foreign_key: users                        |
| membership_type | string    | null: false                                            |
| membership_key  | string    | null: false, foreign_key: dependent on membership_type |
| pending         | boolean   | null: false                                            |

### Membership Model Associations & Validations

## 8. Threads
| column name       | data type | details                             |
|-------------------|-----------|-------------------------------------|
| id                | integer   | null: false                         |
| workarea_id       | big int   | null: false, foreign_key: workareas |
| parent_message_id | big int   | null: false, foreign_key: messages  |

### Thread Model Associations & Validations