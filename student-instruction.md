# Student API Instructions

This document lists **read-only endpoints a student needs** to browse curriculums, academic structures, subjects, courses, lessons, and play lesson videos.

---

## 1. Authentication (optional)

All student-facing endpoints work **without authentication**. If you send a valid Bearer token, the API may return user-specific data where applicable; otherwise, you’ll get public content.

- **Header (optional):** `Authorization: Bearer <token>`

---

## 2. Curriculums

### `GET /api/v1/curriculums`

- **Auth:** Optional
- **Purpose:** List all curriculums (e.g., national curricula)
- **Query (not currently enforced, but you can send):**
  - `includeHierarchy` (boolean) – include nested levels/classes if supported
- **Key response fields:** `name`, `description`, `country`, `slug`, `createdAt`, `updatedAt`

### `GET /api/v1/curriculums/:curriculumId`

- **Auth:** Optional
- **Purpose:** Get details of a single curriculum
- **Params:** `curriculumId` (MongoDB ObjectId)
- **Query (not currently enforced):** `includeHierarchy` (boolean)

---

## 3. Academic Levels

### `GET /api/v1/academic-levels`

- **Auth:** Optional
- **Purpose:** List academic levels (e.g., Primary, Lower Secondary) within a curriculum
- **Query (not currently enforced, but you can send):**
  - `curriculumId` (ObjectId) – filter by curriculum
  - `includeClasses` (boolean) – include related classes
- **Key fields:** `name`, `description`, `stage`, `curriculumId`, `order`

### `GET /api/v1/academic-levels/:levelId`

- **Auth:** Optional
- **Params:** `levelId` (ObjectId)
- **Query ([].** `include .includeClasses 权力的 boolean) – include related . . .

---

. .

---

## 4. Academic Classes

### `GET /api/v1/academic-classes`

- **Auth:** Optional
- **Purpose:** List classes (e.g., Grade 1, Grade 2) within a level
- **Query (validated):**
  - `levelId` (ObjectId, optional) – filter by level
  - `includeCombinations` (boolean, optional) – include related combinations
- **Key fields:** `name`, `code`, `levelId`, `order`, `combinationIds[]`

### `GET /api/v1/academic-classes/:classId`

- **Auth:** Optional
- **Params:** `classId` (ObjectId)
- **Query (validated):** `includeCombinations` (boolean, optional)

---

## 5. Class Combinations

### `GET /api/v1/class-combinations`

- **Auth:** Optional
- **Purpose:** List combinations (e.g., Science, Arts) and their subjects
- **Query (validated):**
  - `type` (enum, optional) – filter by combination type
  - `includeSubjects` (boolean, optional) – include related subjects
- **Key fields:** `name`, `code`, `type`, `subjects[]`

### `GET /api/v1/class-combinations/:combinationId`

- **Auth:** Optional
- **Params:** `combinationId` (ObjectId)
- **Query (validated):** `includeSubjects` (boolean, optional)

---

## 6. Subjects

### `GET /api/v1/subjects/all/:curriculumId`

- **Auth:** None (no auth middleware on this route)
- **Purpose:** List subjects within a curriculum
- **Params:** `curriculumId` (ObjectId)
- **Key fields:** `title`, `description`, `curriculumId`, `targetLevelIds[]`, `targetClassIds[]`, `targetCombinationIds[]`

### `GET /api/v1/subjects/:subjectId`

- **Auth:** Optional
- **Params:** `subjectId` (ObjectId)

---

## 7. Courses

### `GET /api/v1/courses`

- **Auth:** Optional
- **Purpose:** List courses (grouped by subject/teacher)
- **Query (not currently enforced, but you can send):**
  - `subjectId` (ObjectId, optional)
  - `teacherId` (ObjectId, optional)
- **Key fields:** `title`, `description`, `subjectId`, `teacherId`, `isPublished`, `createdAt`

### `GET /api/v1/courses/:courseId`

- **Auth:** Optional
- **Params:** `courseId` (ObjectId)

---

## 8. Lessons

### `GET /api/v1/lessons`

- **Auth:** Optional
- **Purpose:** List lessons within a course
- **Query (not currently enforced, but you can send):**
  - `courseId` (ObjectId) – filter by course
- **Key fields:** `title`, `description`, `courseId`, `order`, `resources[]`, `createdAt`

### `GET /api/v1/lessons/:lessonId/video`

- **Auth:** Optional
- **Purpose:** Get lesson video status and playback URLs
- **Params:** `lessonId` (ObjectId)
- **Key response fields:**
  - `video.status` (`uploaded`, `processing`, `ready`, `failed`)
  - `video.hlsMasterPlaylistPath` – public path under `/storage/...` (when `ready`)
  - `video.variants[]` – each with `publicPlaylistPath` (when `ready`)
  - `video.thumbnailUrl` – public path under `/storage/...` (if uploaded)

---

## 9. Static Assets (media)

All media files (videos, thumbnails, profile pictures) are served under `/storage/*`. Append these paths to your API base URL.

- **HLS master playlist:** `/storage/hls/<videoId>/master.m3u8`
- **Lesson thumbnail:** `/storage/thumbnails/<videoId>/thumbnail.jpg`
- **User profile picture:** `/storage/profile-pictures/<userId>/profile.jpg`

---

## 10. Typical Student Flow

1. **Browse curriculums** → `GET /api/v1/curriculums`
2. **Select curriculum** → `GET /api/v1/academic-levels?curriculumId=…`
3. **Browse levels/classes** → `GET /api/v1/academic-classes?levelId=…`
4. **View subjects** → `GET /api/v1/subjects/all/:curriculumId`
5. **List courses** → `GET /api/v1/courses?subjectId=…`
6. **View lessons** → `GET /api/v1/lessons?courseId=…`
7. **Play video** → `GET /api/v1/lessons/:lessonId/video` → read `hlsMasterPlaylistPath` and load HLS player

---

## 11. Notes

- All endpoints return JSON with a `data` wrapper.
- Pagination is not currently implemented; you’ll receive the full list.
- If you send a valid Bearer token, the API may include user-specific details where applicable.
- Video processing is asynchronous; poll `GET /api/v1/lessons/:lessonId/video` until `status === "ready"`.

---

_Prepared for frontend engineers building the student-facing UI._
