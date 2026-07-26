# Database Design (database.md)

# Sanctuary Database Design (V1)

**Database:** PostgreSQL  
**ORM:** Prisma  
**Cache:** Redis (Session + Frequently Accessed Data)  
**Search:** PostgreSQL Full Text Search (Upgrade to Elasticsearch/OpenSearch in V2)

---

# Database Goals

The database should be designed around:

- Emotional safety
- Privacy-first architecture
- Fast retrieval
- AI memory
- Future scalability
- Strong data relationships
- Easy analytics

---

# High Level Architecture

```
User
 │
 ├── Profile
 │
 ├── Conversations
 │      ├── Messages
 │      ├── AI Analysis
 │      ├── Emotion Timeline
 │      └── Memory References
 │
 ├── Journal Entries
 │
 ├── Mood Logs
 │
 ├── Goals
 │
 ├── Habits
 │
 ├── Daily Check-ins
 │
 ├── Saved Resources
 │
 ├── AI Memories
 │
 └── Notifications
```

---

# Entity Relationship Diagram

```
User
 │
 ├──< Conversation
 │          │
 │          ├──< Message
 │          │
 │          ├──< EmotionAnalysis
 │          │
 │          └──< MemoryReference
 │
 ├──< Journal
 │
 ├──< MoodLog
 │
 ├──< Goal
 │
 ├──< Habit
 │
 ├──< CheckIn
 │
 ├──< Notification
 │
 └──< SavedResource
```

---

# Tables

---

# Users

Stores authentication and account information.

| Column | Type |
|---------|------|
| id | UUID |
| name | varchar |
| email | varchar |
| password_hash | varchar |
| avatar_url | text |
| timezone | varchar |
| language | varchar |
| created_at | timestamp |
| updated_at | timestamp |

---

# UserProfile

Stores emotional preferences.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| age_range | varchar |
| occupation | varchar |
| preferred_ai_name | varchar |
| communication_style | varchar |
| reminder_enabled | boolean |
| onboarding_completed | boolean |

---

# Conversations

Each chat session.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| title | varchar |
| started_at | timestamp |
| ended_at | timestamp |
| archived | boolean |

---

# Messages

Every message exchanged.

| Column | Type |
|---------|------|
| id | UUID |
| conversation_id | FK |
| sender | enum(User, AI) |
| content | text |
| created_at | timestamp |

---

# Emotion Analysis

Generated after each conversation/message.

| Column | Type |
|---------|------|
| id | UUID |
| message_id | FK |
| primary_emotion | varchar |
| confidence | decimal |
| sentiment_score | decimal |
| stress_level | int |
| anxiety_level | int |
| loneliness_level | int |
| created_at | timestamp |

---

# Mood Logs

Daily mood tracker.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| mood | varchar |
| mood_score | int |
| note | text |
| created_at | timestamp |

---

# Journal Entries

Daily journaling.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| title | varchar |
| content | text |
| emotion | varchar |
| ai_summary | text |
| created_at | timestamp |

---

# Goals

Mental wellness goals.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| title | varchar |
| description | text |
| status | enum |
| progress | int |
| target_date | date |
| created_at | timestamp |

Example:

- Sleep before 11 PM
- Journal daily
- Walk every morning

---

# Habits

Habit tracking.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| title | varchar |
| frequency | varchar |
| streak | int |
| completed_today | boolean |
| created_at | timestamp |

---

# Daily Check-ins

Morning/Evening emotional check-ins.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| energy | int |
| stress | int |
| sleep_hours | decimal |
| gratitude | text |
| note | text |
| created_at | timestamp |

---

# AI Memory

Long-term memory used by the AI assistant.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| memory_type | varchar |
| content | text |
| embedding_id | varchar |
| importance | decimal |
| last_accessed | timestamp |
| created_at | timestamp |

Examples

- User prefers encouragement over advice.
- User is preparing for software interviews.
- User journals every night.
- User loves rainy weather.

---

# Memory References

Links memories to conversations.

| Column | Type |
|---------|------|
| id | UUID |
| conversation_id | FK |
| memory_id | FK |

---

# Saved Resources

Articles, meditation sessions, breathing exercises.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| resource_type | varchar |
| title | varchar |
| url | text |
| saved_at | timestamp |

---

# Notifications

Reminder system.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| title | varchar |
| body | text |
| type | varchar |
| read | boolean |
| scheduled_for | timestamp |
| created_at | timestamp |

---

# Authentication Sessions

JWT refresh sessions.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| refresh_token | text |
| expires_at | timestamp |
| created_at | timestamp |

---

# Devices

Trusted devices.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| device_name | varchar |
| os | varchar |
| last_login | timestamp |

---

# Audit Logs

Security logs.

| Column | Type |
|---------|------|
| id | UUID |
| user_id | FK |
| action | varchar |
| ip_address | varchar |
| device | varchar |
| created_at | timestamp |

---

# Indexing Strategy

## Frequently Indexed

- email
- user_id
- conversation_id
- created_at
- mood_score
- emotion
- message_id

Composite indexes:

```
(user_id, created_at)

(conversation_id, created_at)

(user_id, mood)

(user_id, progress)

(user_id, last_accessed)
```

---

# Soft Delete Strategy

Instead of deleting data:

```
deleted_at TIMESTAMP NULL
```

This allows:

- Recovery
- Analytics
- User safety
- GDPR compliance

---

# Encryption Strategy

Sensitive columns:

- journal content
- chat messages
- AI memory
- gratitude notes

Encrypted using:

- AES-256 encryption at rest
- TLS 1.3 encryption in transit

Passwords:

- Argon2id hashing

---

# Data Retention Policy

| Data | Retention |
|------|-----------|
| Chat Messages | Until user deletes |
| Journal | Until user deletes |
| Mood Logs | Forever (user controlled) |
| Notifications | 90 days |
| Audit Logs | 1 year |
| Sessions | 30 days |

---

# Future Tables (V2)

- Therapist
- Therapist Notes
- Appointments
- Community Posts
- Support Groups
- AI Voice Sessions
- Meditation History
- Crisis Detection Logs
- Emotion Embeddings
- Push Notification Tokens
- Subscription Plans
- Payments
- Family Connections
- Wearable Health Sync
- Sleep Analytics
- Heart Rate Analytics
- Emotion Prediction Models

---

# Prisma Model Relationships (Simplified)

```
User
 ├── UserProfile (1:1)
 ├── Conversations (1:N)
 ├── Journals (1:N)
 ├── MoodLogs (1:N)
 ├── Goals (1:N)
 ├── Habits (1:N)
 ├── CheckIns (1:N)
 ├── Notifications (1:N)
 ├── SavedResources (1:N)
 ├── AIMemories (1:N)

Conversation
 ├── Messages (1:N)
 ├── MemoryReferences (1:N)

Message
 └── EmotionAnalysis (1:1)

AIMemory
 └── MemoryReferences (1:N)
```

---

# Scalability Considerations

- UUID primary keys for distributed systems
- Horizontal scaling with PostgreSQL read replicas
- Redis caching for active conversations and sessions
- Vector database integration (e.g., pgvector) for semantic AI memory search
- Background workers (BullMQ/Redis) for emotion analysis and notifications
- Partition large tables (Messages, MoodLogs, JournalEntries) by creation date
- Daily backups with point-in-time recovery
- Row-Level Security (RLS) for user data isolation
- Optional multi-region deployment for lower latency

---

# V1 Database Summary

- **Database:** PostgreSQL
- **ORM:** Prisma
- **Cache:** Redis
- **Authentication:** JWT + Refresh Tokens
- **Primary Entities:** User, Conversation, Message, Journal, MoodLog, Goal, Habit
- **AI Features:** Emotion Analysis, Long-Term Memory, Memory References
- **Security:** Argon2id, AES-256, TLS 1.3, Soft Deletes
- **Designed For:** Privacy-first, scalable, AI-powered emotional wellness platform