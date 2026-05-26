# 🐦 BirdDex Updated Database Architecture

## 📖 Overview

BirdDex uses **Firebase Cloud Firestore** (NoSQL). This document provides a structured reference of all collections and their fields, including Primary Keys (PK) and Foreign Keys (FK).

---

## 👤 Users System

### `users`
- **PK**: `uid` (Firebase Auth UID)
- **Fields**:
    - `email`: String
    - `username`: String (FK -> `usernames.id`)
    - `displayName`: String
    - `bio`: String
    - `profilePictureUrl`: String
    - `createdAt`: Timestamp
    - `totalBirds`: Integer (Count of unique birds)
    - `duplicateBirds`: Integer (Count of total captures - unique captures)
    - `totalPoints`: Integer
    - `openAiRequestsRemaining`: Integer
    - `pfpChangesToday`: Integer
    - `warningCount`: Integer
    - `strikeCount`: Integer
    - `forumSuspendedUntil`: Timestamp
    - `permanentForumBan`: Boolean
    - `lastViolationAt`: Timestamp

### `users/{uid}/collectionSlot`
- **PK**: `slotId` (Typically `userId_birdId`)
- **Fields**:
    - `userBirdId`: String (FK -> `userBirds.id`)
    - `birdId`: String (FK -> `birds.id`)
    - `timestamp`: Timestamp
    - `state`: String
    - `locality`: String
    - `imageUrl`: String
    - `rarity`: String
    - `slotIndex`: Integer
    - `commonName`: String
    - `scientificName`: String
    - `isFavorite`: Boolean

### `users/{uid}/settings`
- **PK**: `id` (e.g., `heatmapCooldowns`, `general`)

### `users/{uid}/userBirdImage`
- **PK**: `userBirdImageId`
- **Fields**:
    - `userId`: String (FK -> `users.uid`)
    - `birdId`: String (FK -> `birds.id`)
    - `imageUrl`: String
    - `timestamp`: Timestamp
    - `userBirdRefId`: String (FK -> `userBirds.id`)

### `users/{uid}/following` / `followers`
- **PK**: `uid` of the other user

### `users/{uid}/savedPosts`
- **PK**: `postId` (FK -> `forumThreads.id`)

### `users/{uid}/trackedBirds`
- **PK**: `birdId` (FK -> `birds.id`)

### `users/{uid}/rateLimits`
- **PK**: `limitKey`

### `users/{uid}/feedbackEntries`
- **PK**: `identificationId` (FK -> `identifications.id`)

---

## 🤖 Identification Pipeline

### `identifications`
- **PK**: `id` (Unique identification ID)
- **Fields**:
    - `userId`: String (FK -> `users.uid`)
    - `timestamp`: Timestamp
    - `imageUrl`: String
    - `locationId`: String (FK -> `locations.id`)
    - `pipelineVersion`: String
    - `modelVersion`: String
    - `localModel`: Map
        - `top1Common`, `top1BirdId` (FK), `top1Scientific`, `top1Confidence`
        - `top2Common`, `top2BirdId` (FK), `top2Scientific`, `top2Confidence`
        - `top3Common`, `top3BirdId` (FK), `top3Scientific`, `top3Confidence`
    - `decision`: Map
        - `usedOpenAi`: Boolean
        - `decisionReason`: String
        - `confidenceThreshold`: Double
        - `marginThreshold`: Double
        - `tieBreakMarginThreshold`: Double
        - `lowConfidenceThreshold`: Double
    - `openAi`: Map
        - `used`: Boolean
        - `mode`: String
        - `candidate1BirdId` (FK), `candidate1Common`, `candidate1Scientific`
        - `candidate2BirdId` (FK), `candidate2Common`, `candidate2Scientific`
        - `responseText`: String
        - `reviewRequestedAt`: Timestamp
        - `reviewCandidates`: Array
        - `reviewResponseText`: String
        - `excludedBirdIds`: Array
        - `excludedCommonNames`: Array
        - `reviewCachedResponse`: Boolean
        - `reviewRetryCount`: Integer
        - `reviewHadJsonRetry`: Boolean
        - `reviewParseSucceeded`: Boolean
        - `reviewParseErrorMessage`: String
    - `modelAlternatives`: Map
    - `captureGuard`: Map
        - `captureSource`: String
        - `analyzerVersion`: String
        - `suspicionScore`: Double
        - `suspicious`: Boolean
        - `burstFrameCount`: Integer
        - `burstSpanMs`: Integer
        - `selectedFrameIndex`: Integer
        - `frameSimilarity`: Double
        - `aliasingScore`: Double
        - `screenArtifactScore`: Double
        - `borderScore`: Double
        - `glareScore`: Double
        - `selectedFrameSharpness`: Double
        - `reasons`: Array (Suspicion tags)
    - `pointAwardDecision`: Map
        - `allowPointAward`: Boolean
        - `reason`: String
        - `userMessage`: String
        - `captureSource`: String
        - `suspicionScore`: Double
        - `screenArtifactScore`: Double
        - `suspicionThreshold`: Double
        - `strongSecondarySignal`: Boolean
    - `finalResult`: Map
        - `birdId`: String (FK -> `birds.id`)
        - `commonName`: String
        - `scientificName`: String
        - `family`: String
        - `species`: String
        - `source`: String
        - `verified`: Boolean
    - `userFeedback`: Map
        - `status`: String
        - `confirmedCorrect`: Boolean
        - `correctedBirdId`: String (FK -> `birds.id`)
        - `correctedCommonName`: String
        - `correctedScientificName`: String
        - `correctedSpecies`: String
        - `correctedFamily`: String
        - `correctedSource`: String
        - `feedbackTimestamp`: Timestamp
        - `initialResultRejectedAt`: Timestamp
        - `modelAlternativesRejectedAt`: Timestamp
        - `lastSelectionAt`: Timestamp
        - `finalConfirmedAt`: Timestamp
        - `lastAction`: String
        - `note`: String
        - `correctedIsSupportedInDatabase`: Boolean
        - `notMyBirdBlockedPressCount`: Integer
        - `notMyBirdBlockedLastPressedAt`: Timestamp
        - `notMyBirdBlockedCurrentBirdId`: String
        - `notMyBirdBlockedCurrentSource`: String
        - `notMyBirdBlockedCurrentCommonName`: String
        - `notMyBirdBlockedCurrentScientificName`: String
        - `notMyBirdBlockedCurrentSpecies`: String
        - `notMyBirdBlockedCurrentFamily`: String
        - `feedbackSubmissionCount`: Integer
        - `lastSubmittedFeedback`: String
        - `lastSubmittedFeedbackStage`: String
        - `lastSubmittedFeedbackAt`: Timestamp
        - `feedbackStorageMode`: String
        - `couldntFindBirdCount`: Integer
        - `couldntFindBirdLastPressedAt`: Timestamp
        - `couldntFindBirdLastStage`: String
    - `training`: Map
        - `eligibleForTraining`: Boolean
        - `labelQuality`: String
        - `finalConfirmedBirdId`: String (FK)
        - `finalConfirmedSource`: String
        - `finalConfirmedCommonName`: String
        - `finalConfirmedScientificName`: String
        - `finalConfirmedSpecies`: String
        - `finalConfirmedFamily`: String
        - `finalConfirmedIsSupportedInDatabase`: Boolean

### `identificationLogs`
- **PK**: `id` (Matches `identifications.id`)

### `identificationMetrics`
- **PK**: Document ID

---

## 🐦 Birds & Facts

### `birds`
- **PK**: `birdId` (Species code, e.g., `acafly`)
- **Fields**:
    - `commonName`: String
    - `scientificName`: String
    - `family`: String
    - `order`: String

### `birdFacts`
- **PK**: `birdId` (FK -> `birds.id`)
- **Fields**:
    - `description`: String
    - `funFact`: String

### `birdFacts/{birdId}/hunterFacts`
- **PK**: `birdId` (FK -> `birds.id`)

---

## 📸 Collections & Sightings

### `userBirds`
- **PK**: `id` (e.g., `UB_...`)
- **Fields**:
    - `userId`: String (FK -> `users.uid`)
    - `birdSpeciesId`: String (FK -> `birds.id`)
    - `timeSpotted`: Timestamp
    - `locationId`: String (FK -> `locations.id`)
    - `imageUrl`: String
    - `imageCount`: Integer
    - `awardPoints`: Boolean
    - `identificationId`: String (FK -> `identifications.id`)
    - `identificationLogId`: String (FK -> `identificationLogs.id`)

### `userBirdSightings`
- **PK**: `id` (Sighting ID)
- **Fields**:
    - `userId`: String (FK -> `users.uid`)
    - `birdId`: String (FK -> `birds.id`)
    - `locationId`: String (FK -> `locations.id`)
    - `hotspotId`: String (FK -> `locations.id` or bucket ID)
    - `timestamp`: Timestamp
    - `userBirdId`: String (FK -> `userBirds.id`)
    - `identificationId`: String (FK -> `identifications.id`)
    - `commonName`: String
    - `scientificName`: String
    - `birdKey`: String
    - `suspicious`: Boolean

---

## 💬 Forum & Community

### `forumThreads`
- **PK**: `postId`
- **Fields**:
    - `userId`: String (FK -> `users.uid`)
    - `username`: String
    - `message`: String
    - `imageUrl`: String
    - `timestamp`: Timestamp
    - `likeCount`: Integer
    - `commentCount`: Integer
    - `showLocation`: Boolean
    - `latitude`: Double
    - `longitude`: Double
    - `hunted`: Boolean
    - `spotted`: Boolean

### `forumThreads/{postId}/comments`
- **PK**: `commentId`
- **Fields**:
    - `userId`: String (FK -> `users.uid`)
    - `username`: String
    - `text`: String
    - `timestamp`: Timestamp
    - `parentCommentId`: String (FK -> `comments.id` for replies)

### `usernames`
- **PK**: `username`
- **Fields**:
    - `uid`: String (FK -> `users.uid`)

---

## 🗺 Locations & Hotspots

### `locations`
- **PK**: `locationId`
- **Fields**:
    - `latitude`: Double
    - `longitude`: Double
    - `locality`: String
    - `state`: String
    - `country`: String
    - `createdBy`: String (FK -> `users.uid`)
    - `updatedAt`: Timestamp

### `hotspotVotes`
- **PK**: `hotspotId`
- **Structure**: `hotspotVotes/{hotspotId}/birds/{birdKey}/votes/{userId}`

### `hotspotVoteSummaries`
- **PK**: `hotspotId`
- **Structure**: `hotspotVoteSummaries/{hotspotId}/birds/{birdKey}`

---

## 🛡 Moderation & Audit

### `reports`
- **PK**: `reportId` (Typically `reporterId_targetType_targetId`)
- **Fields**:
    - `reporterId`: String (FK -> `users.uid`)
    - `targetId`: String (FK -> `forumThreads.id` or `comments.id` etc)
    - `targetType`: String
    - `threadId`: String (FK -> `forumThreads.id`)
    - `targetOwnerId`: String (FK -> `users.uid`)
    - `reasonCode`: String
    - `reasonText`: String
    - `status`: String
    - `timestamp`: Timestamp
    - `targetTextSnapshot`: String

### `moderationEvents`
- **PK**: `eventId`
- **Fields**:
    - `userId`: String (FK -> `users.uid`)
    - `type`: String (Warning/Strike)
    - `reason`: String
    - `timestamp`: Timestamp

### `moderationAppeals`
- **PK**: `appealId`
- **Fields**:
    - `userId`: String (FK -> `users.uid`)

### `filteredContentLogs`
- **PK**: Document ID

### `privateAuditLogs`
- **PK**: Document ID

---

## 🗂 Archive & Processing

- `deletedforum_backlog`: (FK -> `forumThreads`)
- `usersdeletedAccounts`: (FK -> `users`)
- `userBirdSightings_backlog`: (FK -> `userBirdSightings`)
- `eBirdApiSightings`
- `eBirdApiSightingsSync`
- `eBirdApiSightings_backlog`
- `ebird_ga_cache`
- `missing_hybrid_birds`
- `still_missing_birds`
- `nuthatch_images`
- `inaturalist_images`
- `processedEvents`
- `processedAIEvents`
- `images_fecthed_Identifications`: (Note: Typo from screenshot)

---

## 📦 Storage Paths

- `identificationImages/{uid}/{uuid}.jpg`: Images processed for ID
- `user_images/{uid}/...`: General uploads
- `userCollectionImages/{uid}/...`: Grid/Collection images
- `profile_pictures/{uid}/...`: User PFPs
- `forum_post_images/{uid}/{id}.jpg`: Social media
- `archive/forum_post_images/{uid}/...`: Deleted forum media
