# Database Schema

## Tables

### `exercises`
Stores unique exercises per user.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| user_id | uuid | Foreign key to auth.users |
| name | text | Exercise name (e.g., "Bench Press") |
| created_at | timestamp | When created |

**Indexes:** user_id, name  
**RLS:** Users can only see/insert their own exercises

---

### `workout_sessions`
Represents a single workout (all sets done on one day).

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| user_id | uuid | Foreign key to auth.users |
| date | date | Workout date |
| notes | text | Optional session notes (not used yet) |
| created_at | timestamp | When created |

**Indexes:** user_id, date  
**RLS:** Users can only see their own sessions

---

### `sets`
Individual sets within a workout session.

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| workout_session_id | uuid | Foreign key to workout_sessions |
| exercise_id | uuid | Foreign key to exercises |
| reps | integer | Number of repetitions |
| weight | decimal(10,2) | Weight in lbs |
| set_number | integer | Which set (1, 2, 3, etc.) |
| rpe | integer | Rate of Perceived Exertion (not used yet) |
| notes | text | Optional set notes (not used yet) |
| created_at | timestamp | When created |

**Indexes:** workout_session_id, exercise_id  
**RLS:** Users can see/delete sets from their own sessions

---

### `daily_checkins`
Daily recovery check-ins (Oura + soreness).

| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| user_id | uuid | Foreign key to auth.users |
| date | date | Check-in date |
| oura_readiness | integer | Oura score (0-100) |
| soreness_score | integer | Subjective soreness (0-100) |
| recovery_score | decimal(5,2) | Calculated score |
| created_at | timestamp | When created |

**Constraints:** 
- unique(user_id, date) - one check-in per day
- oura_readiness between 0-100
- soreness_score between 0-100

**Indexes:** user_id, date  
**RLS:** Users can see/update their own check-ins

---

## Relationships
```
users (auth.users)
  ├── exercises (one-to-many)
  ├── workout_sessions (one-to-many)
  └── daily_checkins (one-to-many)

workout_sessions
  └── sets (one-to-many)

exercises
  └── sets (one-to-many)
```

## Volume Calculation
```sql
-- Total volume for a workout session
SELECT 
  SUM(reps * weight) as total_volume
FROM sets
WHERE workout_session_id = ?;

-- Weekly volume
SELECT 
  SUM(s.reps * s.weight) as weekly_volume
FROM sets s
JOIN workout_sessions ws ON s.workout_session_id = ws.id
WHERE ws.user_id = ?
  AND ws.date >= ?
  AND ws.date < ?;
```

## Future Schema Additions

Potential new tables:
- `workout_templates` - Save routine templates
- `body_metrics` - Track bodyweight, measurements
- `rest_timers` - Log rest periods between sets
- `exercise_library` - Pre-populated exercise database with muscle groups