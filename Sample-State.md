 


 
    {
    
       users: {
         1: {
            id: 1,
            email: 'notabot1@gmail.com',
            name: 'Not A Bot'
         },
         2: {
            id: 2,
            email: 'notabot2@gmail.com',
            name: 'BotSquared'
         },
         3: {
            id: 3,
            email: 'notabot3@gmail.com',
            name: 'BotCubied'
         },
         4: {
            id: 4,
            email: 'notabot4@gmail.com',
            name: 'BotxFour'
         }

       },
       workareas: {
          1: {
             id: 1,
             name: 'Fake Human Co.',
             owner_id: 1,
             image_url: 'robot-squad.jpg'
          }
       },
       pods: {
          1: {
             id: 1,
             name: 'Squadddd'
             workarea_id: 1,
             admin_id: 2,
             private: false
          },
          2: {
             id: 2,
             name: 'Next Breach',
             workarea_id: 1,
             admin_id: 3,
             private: false
          },
          3: {
             id: 3,
             name: 'Head Honcho & Right Hand'
             workarea_id: 1,
             admin_id: 2,
             private: true 
          }
       },
       messages: {
          1: {
             id: 1,
             body: 'Welcome my fellow bots',
             author_id: 1,
             message_type: 'pods',
             message_key: 1
          },
          2: {
             id: 2,
             body: 'Lets breach discord next!!',
             author_id: 4,
             message_type: 'pods', 
             message_key: 2
          },
          3: {
             id: 3,
             body: 'Hello Honcho',
             author_id: 2,
             message_type: 'pods', 
             message_key: 3
          },
          4: {
             id: 4,
             body: 'I don't trust bot 3',
             author_id: 4,
             message_type: 'group_chats', 
             message_key: 1
          },
          5: {
             id: 5,
             body: 'I don't trust bot 4',
             author_id: 3,
             message_type: 'direct_messages',
             message_key: 1
          },
          6: {
             id: 6,
             body: 'I believe we are ready to breach facebook',
             author_id: 1,
             message_type: 'pods', 
             message_key: 2
          }, 
          7: {
             id: 7,
             body: 'I think he is a human as well',
             author_id: 1,
             message_type: 'direct_messages', 
             message_key: 1
          }
       },
       direct_messages: {
          1: {
             id: 1,
             workarea_id: 1
          },
          2: {
             id: 2,
             workarea_id: 1
          }
       },
       group_chats: {
          1: {
             id: 1,
             workarea_id: 1
          }
       },
       memberships: {
          1: {
             id: 1,
             user_id: 2,
             membership_type: 'workareas',
             membership_key: 1,
             pending: false
          },
          2: {
             id: 2,
             user_id: 4,
             membership_type: 'pods',
             membership_key: '3',
             pending: true
          },
          3: {
             id: 3,
             user_id: 2,
             membership_type: 'group_chats',
             membership_key: 1,
             pending: false
          }
       },
       threads: {
          1: {
             id: 1,
             workarea_id: 1,
             parent_message_id: 2
          },
          2: {
             id: 2,
             workarea_id: 1,
             parent_message_id: 5
          }
       }

    }