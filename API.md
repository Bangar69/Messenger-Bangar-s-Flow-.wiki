[Документ Microsoft Word.docx](https://github.com/user-attachments/files/28194039/Microsoft.Word.docx)

GET эндпоинты

1. Получить список чатов пользователя

URL: /api/chats?user_id=15&page=1&limit=20
Метод: GET

Headers

{
  "Authorization": "Bearer jwt_access_token"
}

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "pagination": {
    "page": 1,
    "limit": 20,
    "total_chats": 54,
    "total_pages": 3
  },
  "chats": [
    {
      "chat_id": 1,
      "type": "private",
      "title": "Алексей",
      "participants": [
        {
          "user_id": 15,
          "username": "alex",
          "online": true
        },
        {
          "user_id": 8,
          "username": "ivan",
          "online": false
        }
      ],
      "last_message": {
        "message_id": 501,
        "sender_id": 8,
        "text": "Привет",
        "created_at": "2026-05-12T11:00:00Z"
      },
      "unread_count": 2,
      "created_at": "2026-03-01T09:00:00Z",
      "updated_at": "2026-05-12T11:00:00Z"
    },
    {
      "chat_id": 2,
      "type": "group",
      "title": "Команда проекта",
      "participants_count": 12,
      "avatar": "group_avatar.png",
      "last_message": {
        "message_id": 620,
        "sender_id": 10,
        "text": "Созвон в 18:00",
        "created_at": "2026-05-12T11:20:00Z"
      },
      "unread_count": 5
    }
  ]
}

⸻

2. Получить сообщения чата

URL: /api/chats/2/messages?limit=50&offset=0
Метод: GET

Headers

{
  "Authorization": "Bearer jwt_access_token"
}

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "chat": {
    "chat_id": 2,
    "title": "Команда проекта",
    "type": "group",
    "participants_count": 12
  },
  "messages": [
    {
      "message_id": 501,
      "sender": {
        "user_id": 15,
        "username": "alex",
        "avatar": "alex.png"
      },
      "text": "Всем привет",
      "attachments": [],
      "reply_to": null,
      "is_edited": false,
      "is_deleted": false,
      "is_read": true,
      "created_at": "2026-05-12T11:00:00Z"
    },
    {
      "message_id": 502,
      "sender": {
        "user_id": 8,
        "username": "ivan",
        "avatar": "ivan.png"
      },
      "text": "Привет",
      "attachments": [
        {
          "type": "image",
          "url": "image.png"
        }
      ],
      "reply_to": 501,
      "is_edited": false,
      "is_deleted": false,
      "is_read": true,
      "created_at": "2026-05-12T11:02:00Z"
    }
  ]
}

⸻

3. Получить участников группового чата

URL: /api/chats/2/members
Метод: GET

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "chat_id": 2,
  "members": [
    {
      "user_id": 15,
      "username": "alex",
      "role": "owner",
      "online": true,
      "joined_at": "2026-03-01T09:00:00Z"
    },
    {
      "user_id": 8,
      "username": "ivan",
      "role": "member",
      "online": false,
      "joined_at": "2026-03-01T09:10:00Z"
    },
    {
      "user_id": 10,
      "username": "maria",
      "role": "admin",
      "online": true,
      "joined_at": "2026-03-01T09:20:00Z"
    }
  ]
}

⸻

4. Получить профиль пользователя

URL: /api/users/15
Метод: GET

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "user": {
    "user_id": 15,
    "username": "alex",
    "email": "alex@mail.com",
    "phone": "+79999999999",
    "avatar": "avatar.png",
    "bio": "Люблю программирование",
    "online": true,
    "last_seen": "2026-05-12T12:00:00Z",
    "created_at": "2026-01-10T10:00:00Z"
  }
}

⸻

POST эндпоинты

⸻

5. Регистрация пользователя

URL: /api/auth/register
Метод: POST

Тело запроса

{
  "username": "alex",
  "email": "alex@mail.com",
  "phone": "+79999999999",
  "password": "12345678",
  "confirm_password": "12345678",
  "birth_date": "2005-06-15",
  "country": "Russia",
  "agree_terms": true
}

Код состояния

201 Created

Ответ сервера

{
  "status": "success",
  "message": "Регистрация прошла успешно",
  "user": {
    "user_id": 15,
    "username": "alex",
    "email": "alex@mail.com",
    "phone": "+79999999999"
  },
  "verification_required": true
}

⸻

6. Авторизация
зователя

URL: /api/auth/login
Метод: POST

Тело запроса

{
  "email": "alex@mail.com",
  "password": "12345678",
  "device_name": "Windows PC",
  "device_ip": "192.168.0.1",
  "remember_me": true
}

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "token": "jwt_access_token",
  "refresh_token": "jwt_refresh_token",
  "expires_in": 3600,
  "session_id": "sess_1293912",
  "user": {
    "user_id": 15,
    "username": "alex",
    "online": true
  }
}

⸻

7. Создать личный чат

URL: /api/chats/private
Метод: POST

Тело запроса

{
  "creator": {
    "user_id": 15
  },
  "target_user": {
    "user_id": 8
  },
  "chat_settings": {
    "encryption": true,
    "notifications_enabled": true
  },
  "first_message": {
    "text": "Привет, как дела?",
    "attachments": []
  }
}

Код состояния

201 Created

Ответ сервера

{
  "status": "success",
  "chat": {
    "chat_id": 18,
    "type": "private",
    "participants": [
      {
        "user_id": 15,
        "username": "alex"
      },
      {
        "user_id": 8,
        "username": "ivan"
      }
    ],
    "created_at": "2026-05-12T12:00:00Z",
    "settings": {
      "encryption": true
    }
  }
}

⸻

8. Создать групповой чат

URL: /api/chats/group
Метод: POST

Тело запроса

{
  "creator_id": 15,
  "title": "Команда проекта",
  "description": "Чат для обсуждения проекта",
  "members": [
    {
      "user_id": 8,
      "role": "member"
    },
    {
      "user_id": 10,
      "role": "admin"
    },
    {
      "user_id": 12,
      "role": "member"
    }
  ],
  "settings": {
    "only_admins_can_send": false,
    "only_admins_can_invite": true
  },
  "avatar": "group_avatar.png"
}

Код состояния

201 Created

Ответ сервера

{
  "status": "success",
  "chat": {
    "chat_id": 25,
    "title": "Команда проекта",
    "type": "group",
    "members_count": 4,
    "created_at": "2026-05-12T12:10:00Z"
  }
}

⸻

9. Отправить сообщение

URL: /api/messages
Метод: POST

Тело запроса

{
  "chat_id": 25,
  "sender_id": 15,
  "text": "Встречаемся в Discord",
  "attachments": [
    {
      "type": "image",
      "file_name": "photo.png",
      "size": "2MB"
    }
  ],
  "reply_to_message_id": 500
}

Код состояния

201 Created

Ответ сервера

{
  "status": "success",
  "message": {
    "message_id": 501,
    "chat_id": 25,
    "sender_id": 15,
    "text": "Встречаемся в Discord",
    "attachments": [
      {
        "type": "image",
        "url": "uploads/photo.png"
      }
    ],
    "status_message": "delivered",
    "created_at": "2026-05-12T12:15:00Z"
  }
}

⸻

PATCH эндпоинты

⸻

10. Изменить сообщение

URL: /api/messages/501
Метод: PATCH

Тело запроса

{
  "text": "Созвон переносится на 19:00",
  "edited_reason": "Изменилось время"
}

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "message": {
    "message_id": 501,
    "updated_text": "Созвон переносится на 19:00",
    "edited_at": "2026-05-12T12:30:00Z"
  }
}
11. Обновить профиль пользователя

URL: /api/users/15
Метод: PATCH

Тело запроса

{
  "username": "alex_new",
  "bio": "Backend developer",
  "status_text": "Занят",
  "avatar": "new_avatar.png"
}

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "message": "Профиль успешно обновлен",
  "updated_fields": [
    "username",
    "bio",
    "status_text",
    "avatar"
  ]
}

⸻

DELETE эндпоинты

⸻

12. Удалить сообщение

URL: /api/messages/501
Метод: DELETE

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "deleted_message_id": 501,
  "message": "Сообщение удалено"
}

⸻

13. Удалить чат

URL: /api/chats/25
Метод: DELETE

Код состояния

200 OK

Ответ сервера

{
  "status": "success",
  "deleted_chat_id": 25,
  "message": "Чат успешно удален"
} поль

