# Schema 

## 1. Users
| column name     | data type | details                    |
|-----------------|-----------|----------------------------|
| id              | integer   | null: false                |
| email           | string    | null: false, unique: index |                
| session_token   | string    | null: false, unique: index |
| password_digest | string    | null: false                |
| name            | string    | null: false                |
### User Model 

Validations: 
  <br />
  >   :email, :session_token,  presence: true, uniqueness: true

  > :password_digest, :name, presence: true

Associations:
 <br />
> has_many :memeberships

> has_many: :owned_workareas  

> has_many: :owned_pods

> has_many: :workareas through memberships 

> has_many: :pods through memberships 

> has_many: :direct_messages through memberships 

> has_many: :group_chats through memberships 

> has_many: :threads through memberships 


## 2. Workareas
| column name | data type | details                         |
|-------------|-----------|---------------------------------|
| id          | integer   | null: false                     |
| name        | string    | null: false                     |
| owner_id    | big int   | null: false, foreign_key: users |
| image_url   | string    |                                 |
### Workarea Model 
Validations: 
  <br />
  > :name,  presence: true

  > :owner_id, presence: true, uniqueness: true

Associations:
 <br />
> belongs_to :owner

> has_many: :pods

> has_many: :threads

> has_many: :direct_messages 

> has_many: :group_chats 

> has_many: memberships

> has_many: members through memberships 

## 3. Pods
| column name | data type | details                            |
|-------------|-----------|------------------------------------|   
| id          | integer   | null: false                        |
| name        | string    | null: false                        |
| workarea_id | big int   | null: false, foreign_key: workarea |
| admin_id    | big int   | null: false, foreign_key: users    |
| private     | boolean   | null: false                        |
### Pod Model 
Validations: 
  <br />
  > :name,  presence: true 

  > :private, inclusion: [true, false]

  > :admin_id, workarea_id, presence: true, uniqueness: true

Associations:
 <br />
> belongs_to :workarea 

> belongs_to: :admin 

> has_many: :memberships 

> has_many: :members through memberships 

> has_many: :messages 


## 4. Messages
| column name  | data type | details                                             |
|--------------|-----------|-----------------------------------------------------|
| id           | integer   | null: false                                         |
| body         | text      | null: false                                         |
| author_id    | big int   | null: false, foreign_key: users                     |
| message_type | string    | null: false                                         |
| message_key  | string    | null: false, foreign_key: dependent on message_type |

### Message Model 
Validations: 
  <br />
  > :body, :message_type,  presence: true

  > :author_id, presence: true, uniqueness: true

  > :message_key, presence: true, polymorphic: true

Associations:
 <br />
> belongs_to :author

> belongs_to :message_key #can be pods, direct_message, group_chat, or thread


## 5. Direct Messages
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | null: false                         |
| workarea_id | big int   | null: false, foreign_key: workareas |

### Direct Message Model 
Validations 
<br />
> workarea_id, presence: true, uniqueness: true

Associations 
<br />
> belongs_to :workarea 

> has_many :messages 

> has_many :memberships 

> has_many :users through memberships #ensure users query is a length of two 



## 6. Group chats
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | null: false                         |
| workarea_id | big int   | null: false, foreign_key: workareas |

### Group Chat Model 
Validations 
<br />
> workarea_id, presence: true, uniqueness: true

Associations 
<br />
> belongs_to :workarea 

> has_many :messages 

> has_many :memberships 

> has_many :users through memberships 

## 7. Memberships
| column name     | data type | details                                                |
|-----------------|-----------|--------------------------------------------------------|
| id              | integer   | null: false                                            |
| user_id         | big int   | null: false, foreign_key: users                        |
| membership_type | string    | null: false                                            |
| membership_key  | string    | null: false, foreign_key: dependent on membership_type |
| pending         | boolean   | null: false                                            |

### Membership Model 
Validations 
<br />
> user_id, membership_type, membership_key, presence: true

> user_id, uniqueness: true 

> membership_key, polymorphic: true 

Associations 
<br />
> belongs_to :user 

> belongs_to :membership_key #can be workarea, pod, direct_message, group_chat, or thread

## 8. Threads
| column name       | data type | details                             |
|-------------------|-----------|-------------------------------------|
| id                | integer   | null: false                         |
| workarea_id       | big int   | null: false, foreign_key: workareas |
| parent_message_id | big int   | null: false, foreign_key: messages  |

### Thread Model
Validations 
<br />
> user_id, parent_message_id, presence: true, uniqueness: true 

Associations 
<br />
> belongs_to :workarea 

> belongs_to :parent_message 

> has_many :child_messages 

> has_many :messages 

> has_many :memberships 

> has_many : users through memberships 