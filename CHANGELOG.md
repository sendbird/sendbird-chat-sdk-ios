# Changelog

## 4.39.17 (Dec 21, 2026)

### Bug Fixes
- Fixed an issue where the local cache could remove cached messages or return incorrect results for certain values

## 4.39.16 (Dec 10, 2026)

### New Interfaces
- Added `estimatedAgentJoinAt` and `firstAgentAssignedAt` to `ConversationHandoff`, which hold the estimated agent join time and the first agent assignment time of a Desk handoff
- Added `ConversationAssignedAgent` and `assignedAgent` to `ConversationHandoff`, which returns the human agent currently assigned to the conversation
- Added `ConversationSendbirdDesk` and `sendbirdDesk` to `ConversationHandoff`, which holds the estimated wait messages set on the Desk dashboard

### Bug Fixes
- Fixed `BaseChannel.sendFileMessages(params:progressHandler:sentMessageHandler:completionHandler:)` sometimes not calling `completionHandler` when the completion handler queue is a concurrent queue
- Fixed `SendbirdChat.sendUserMessage(channelType:channelURL:params:completionHandler:)` calling `completionHandler` off the completion handler queue
- Fixed crashes from a `suggested_replies` value that is not a list, from copying `GroupChannelCreateParams` for a private channel, and from a message params `payload` key that matches an SDK key with a different type
- Fixed a crash when the message list changed while a message collection checked whether an event message belongs in view
- Fixed crashes from very large query limits, `created_at` overflow, and invalid sync call limits
- Fixed an issue where a failed local database transaction could leave a partial write, and where reaction, poll, and thread info updates could overwrite newer data
- Fixed an issue where deleted messages and channels could come back through a late changelog
- Fixed an issue where a previous session's late message writes were saved after logout, and where data of a different user was left in the local cache
- Stopped huge-gap filling after a collection is disposed, and dropped late gap-check callbacks
- Fixed the connection-state queue waiting on the database while pending messages were converted during connecting and reconnecting
- Fixed rare crashes when copying or decoding malformed data, when a dictionary that cannot be written as JSON was decoded, and when the session key was cleared during a failed connect

### Improvements
- `GroupChannelCreateParams` now decodes JSON without `is_discoverable`
- Capped stores that could grow without limit, deleted temporary upload files, and checked limits received from the server
- Updated `SendbirdAuth` to 1.2.4

## 4.39.15 (Nov 19, 2026)

### Bug Fixes
- Fixed crashes caused by duplicated keys or longer lists, such as a message meta array key added twice to the message params, a pinned channel URL listed twice, the same channel URL appearing twice in one page of synced channels, or a `latestUploadableFileInfos` longer than the files of a `MultipleFilesMessage`
- Fixed a crash that could occur when an app kept `User` or `Member` objects in a `Set` or as dictionary keys while the SDK updated their nickname or profile. The `hash` of `User` is now computed from `userId` only
- Fixed a crash that could occur when a push token was registered before connecting, because the completion handler was called twice. The completion handler is now called only once, with `.pending`, and the SDK registers the token after login without calling it again
- Fixed an issue where calling `SendbirdChat.initialize` with different `InitParams`, such as another Application ID, left the previous instance's WebSocket open and never completed its connection in progress. The previous instance is now logged out first: its connection is closed, a connection in progress completes with `connectionCanceled`, and the local cache it opened is cleared. If its local cache setup is still running, `initialize` waits for it to finish
- Fixed an issue where canceling a file message upload removed the other pending and failed messages of the same channel from the local cache
- Fixed an issue where a canceled file message stayed in `MessageCollection.pendingMessages`
- Fixed a possible crash when a pending file message cell is redrawn at the moment its upload finishes. The `FileMessageCreateParams` passed to `sendFileMessage` is no longer changed after the upload
- Fixed an issue where changing a params object right after sending or updating a message, creating or updating a scheduled message, or creating or updating a poll, could change the request that was already queued or crash the app while the request was being encoded
- Fixed an issue where creating or updating a scheduled file message with file data cleared the file data in the params object passed by the app
- Fixed an issue where auto-resend could send the same message twice when the connection was restored while a resent message was waiting for its result
- Fixed an issue where auto-resend could resend the same message endlessly when the resend finished without a message
- Fixed an issue where pending and failed multiple files messages could hold another file's data when two files had the same name, or no file data when file names were not set
- Fixed an issue where a failed file upload could finish its queued work before the queue started it
- Fixed an issue where syncing poll changelogs could block the main thread and repeat requests endlessly
- Fixed an issue where `ConversationListQuery` could keep loading pages when the server returned a token it had already used
- Fixed an issue where the previous user's channel sync could continue after logout or a user switch and skip the new user's sync
- Fixed a crash that could occur when connecting as a different user while local cache setup from initialization was still running
- Fixed an issue where calling `connectIfNeeded` or authenticate twice before SDK initialization finished never called the first completion handler
- Fixed rare crashes when list queries, group channel collections or SDK re-initialization overlapped with responses on other threads
- Fixed an issue where a push token registration, push token list or unregister response that arrived after logout or a reconnect left stale push token data in the local cache, causing the next push token registration to be skipped
- Fixed an issue where a `connect()` call still waiting to start was not answered, or opened a connection, after the user logged out. It now fails once with `connectionCanceled`
- Fixed an issue where `connect()` never called its completion handler when the WebSocket URL could not be parsed. It now fails with an error
- Fixed an issue where requests waiting in the queue when the user logged out never received a response. They now fail with `connectionCanceled`
- Fixed an issue where cleanup from a previous logout could close the connection of the next login
- Fixed a possible crash when the SDK was initialized again while commands were being dispatched
- Fixed an issue where retrying after a server BUSY response reconnected immediately and without limit, or logged the user out. Retries now use the reconnection backoff and retry limit
- Fixed an issue where all requests could stop responding when a session refresh never finished, such as when a session token arrived after the refresh timeout
- Fixed concurrency issues in session refresh and connection handling
- Fixed an issue where a file upload succeeded on the server but was reported as failed when the server response arrived in multiple parts
- Fixed an issue where a request that had already failed with a timeout could still be sent, so retrying it sent the same message twice
- Fixed a crash that could occur when sending several file messages in a row to the same channel and one of the uploads failed
- Fixed an issue where file messages in a channel could stop being sent

### Improvements
- Changed the `hash` of `BaseMessage` to match `isEqual(_:)`, so two objects of the same message have the same hash value and can be used safely in a `Set` or as dictionary keys
- Changed `isEqual(_:)` of `BaseMessage` to no longer treat two different messages as equal only because both have no `requestId` or both have a `messageId` of 0, such as two admin messages or two pending messages created in the same millisecond. A scheduled message is still matched by its `scheduledMessageId`, so it stays equal to itself after an update
- Reduced memory use when sending a large file, which could cause the app to be terminated for using too much memory
- Updated `SendbirdAuth` to 1.2.3

## 4.39.14 (Nov 13, 2026)

### Bug Fixes
- Fixed an issue where a message sent while disconnected could stay pending after reconnecting, because the network monitor still reported the device as offline while the connection was already open
- Fixed an issue where pending auto-resend messages whose resend period had expired kept showing as sending after the app relaunched, including when auto resend was turned off
- Fixed an issue where calling `initialize` again with a different app ID while local cache setup was still in progress could clear or misconfigure the local cache of the new instance
- Fixed an issue where a channel metadata key that was deleted and then created again did not appear in the local cache
- Fixed a crash, and a left channel reappearing in the list, when the current user left or was banned from a channel while a group channel collection was loading the next page
- Fixed data races when `startCollection` was called again on the same message collection, and stopped a disposed message collection from applying the result of an initialization that was still in progress
- Fixed a deadlock that could occur when user information was saved to the local cache while messages were being written to it

### Improvements
- Reduced memory use when reading large files from the file cache
- Updated `SendbirdAuth` to 1.2.2 for improved stability

## 4.39.13 (Nov 09, 2026)

### Bug Fixes
- Fixed crashes and inconsistent data when channel events, such as mute, reaction, poll, or metadata updates, overlapped with saving the channel to the local cache
- Fixed an issue where values bound to the local cache database could be read from released memory
- Fixed an issue where a deleted channel metadata key could reappear in the cache when its create and delete events arrived close together
- Fixed an issue where a message collection could wait forever for its initial load when message sync was stopped
- Fixed a repeated completion call when a batched message sync request failed
- Fixed data races when logging out or connecting as another user
- Fixed a crash that could occur when debug logs converted a channel or a pending or failed message list to a string while another thread was updating it
- Fixed crashes caused by out of range numeric values, such as a negative error code, an invalid typing indicator timeout, duplicated reaction user IDs, or unread counts that did not fit the target integer type

### Improvements
- Changed the `description` of `GroupChannel`, `OpenChannel`, and `FeedChannel` to leave out values that other threads can change, such as metadata values and the details of the last message and the latest pinned message
- Stopped the WebSocket receive log and the push notification log from printing the session key and the device push token
- Updated `SendbirdAuth` to 1.2.1 for improved stability

## 4.39.12 (Nov 03, 2026)

### New Interfaces
- Added `CSATFollowUp`, which holds the answer to a single CSAT follow-up question
- Added `followUp` to `CSATSubmitParams` to submit the answer to each CSAT follow-up question
- Added `followUp` to `Conversation`, which returns the submitted CSAT follow-up answers

### Bug Fixes
- Fixed a crash that could occur when a channel was updated while its fields were being read
- Fixed the duplicate `SendbirdChatWrapper` class warning shown when the app links other Sendbird SDKs

## 4.39.11 (Sep 15, 2026)

### New Interfaces
- Added `initialUserMessage` to `InitConversationParams`, which sets the given text as the user's first message when `GroupChannel.initConversation(params:)` creates a conversation (#1801)

## 4.39.10 (Sep 01, 2026)

### Bug Fixes
- Fixed a hang that could briefly block the main thread while the SDK was initializing.
- Improved the internal handling of the auto resend queue.
- Updated `SendbirdAuth` to 1.2.0 for improved stability.

## 4.39.9 (Jul 31, 2026)

### Bug Fixes
- Fixed a crash that could occur when a message collection received channel events concurrently or after it had been disposed.
- Fixed a race condition in group channel caching that could occur during concurrent channel updates.
- Improved thread safety when accessing cached messages in a message collection.
- Fixed a crash caused by a request completing more than once and improved the stability of internal statistics flushing.

## 4.39.8 (Jul 20, 2026)

### Bug Fixes
- Updated `SendbirdAuth` to 1.1.4, fixing a duplicate connection that could remain after changing the host and improving stability during connection recovery.

## 4.39.7 (Jul 02, 2026)

### Bug Fixes
- Fixed a frozen group channel momentarily reporting `isFrozen` as `false` through the `markAsRead` callback in `MessageCollection` (#1767)

## 4.39.6 (Jun 25, 2026)

### Bug Fixes
- Fixed file upload to send the channel identifier as `channel_url` (#1761)

## 4.39.5 (Jun 08, 2026)

### New Interfaces
- Added `SendbirdChat.registerDevicePushTokenForMultiDevicePush(_:completionHandler:)` method that registers the device token with multi-device push enabled (equivalent to calling `registerDevicePushToken(_:unique:completionHandler:)` with `unique: false`)

## 4.39.4 (May 14, 2026)

### Added
- Chat logging is now routed through the shared `SendbirdLogger` and emitted in the unified Sendbird log format (#1727)
- New `Log.info(...)` / `Log.warn(...)` / `Log.error(...)` helpers used throughout Chat internals (#1727)

### Deprecated
- `SendbirdChat.setLogLevel(_:)` and `InitParams.logLevel` — use `SendbirdLogger.setLevel(_:)` or `SendbirdLogger.setLevel(_:for: .chat)` instead. Existing call sites continue to work and are forwarded to a compatibility setter; legacy `LogLevel` maps 1:1 to `AuthLogLevel` (#1727)

### Changed
- `SendbirdChatMain.logLevel` is now a computed property backed by `SendbirdLogger.level(for: .chat)` — `SendbirdLogger` is the single source of truth for the effective Chat log level (#1727)
- If the host app sets a `SendbirdLogger` level before `SendbirdChat.initialize(...)`, that level is no longer overwritten by the legacy `InitParams.logLevel` default (#1727)
- Once `SendbirdLogger.setLevel(...)` has been called, `SendbirdChat.setLogLevel(_:)` and `InitParams.logLevel` are ignored (#1727)

## 4.39.3 (Apr 29, 2026)

### Bug Fix
- Fixed a cold-start changelog delivery bug where the memory cache retained stale `GroupChannel` data after DB upsert, causing `GroupChannelCollection` to surface outdated `lastMessage` values (#1732)

## 4.39.2 (Apr 24, 2026)

### Improvements
- Guaranteed message resend ordering

## 4.39.1 (Apr 17, 2026)

### New Interfaces
- Made `aiAgentChannelFilter` and `deskChannelFilter` publicly accessible on `GroupChannelListQueryParams`, `GroupChannelListQuery`, and `GroupChannelChangeLogsParams` (#1722)

### Bug Fixes
- Fixed an issue where newly received messages could be missing from the local cache after a `MessageCollection` is disposed and re-initialized (#1723)

## 4.39.0 (Apr 09, 2026)

### Build Environment

- Rebuilt with **Xcode 26** to comply with Apple's App Store submission requirement,
  effective late April 2026, which mandates that all apps be built using Xcode 26 or later.
- No functional changes or API modifications are included in this release.

> **Note for Xcode 16 users:** This release is compiled with Xcode 26 and may not be
> compatible with Xcode 16 build environments. If you are still on Xcode 16, please
> continue using the previous version.

## 4.38.2 (Apr 08, 2026)

### Build Environment

- Rebuilt with **Xcode 26** to comply with Apple's App Store submission requirement,
  effective late April 2026, which mandates that all apps be built using Xcode 26 or later.
- No functional changes or API modifications are included in this release.

> **Note for Xcode 16 users:** This release is compiled with Xcode 26 and may not be
> compatible with Xcode 16 build environments. If you are still on Xcode 16, please
> continue using the previous version.

## 4.38.1 (Mar 26, 2026)

## New Interfaces

- Added `Member.joinedAt` property that provides the timestamp of when the member joined the channel, in seconds
- Added `ConversationHandoff.requestedAt` property that provides the timestamp of when the handoff was requested

## New Feature

### Weekly Do Not Disturb (Weekly DND)

- Users can now set weekly do not disturb schedules.
- Users can set different DND time windows for each day of the week, that is to be repeated weekly.
- This new feature replaces the legacy daily DND interfaces, which are now deprecated (see deprecated interfaces below).
  - `setWeeklyDoNotDisturb(schedules:timezone:completionHandler:)` — set per-day DND schedules with multiple time windows per day
  - `getWeeklyDoNotDisturb(completionHandler:)` — retrieve the current weekly DND schedules
  - `clearWeeklyDoNotDisturb(completionHandler:)` — clear all weekly DND schedules
  - `DndSchedule` as a typealias for `[DayOfWeek: [DndTimeWindow]]`

```swift
// USAGE EXAMPLE:

// Using a factory method
let schedule: DndSchedule = .weekdays([
    DndTimeWindow(startHour: 22, startMinute: 0, endHour: 23, endMinute: 59)
])

// Using a dictionary literal
let schedule: DndSchedule = [
    .monday: [DndTimeWindow(startHour: 9, startMinute: 0, endHour: 17, endMinute: 0)],
    .saturday: [DndTimeWindow(startHour: 0, startMinute: 0, endHour: 12, endMinute: 0)]
]

// Pass to setWeeklyDoNotDisturb
SendbirdChat.setWeeklyDoNotDisturb(schedules: schedule, timezone: .current) { error in
    // Handle error
}
```

## 4.38.0 (Mar 18, 2026)

## Improvement

- Improved stability

## 4.37.2 (Mar 10, 2026)

### New Features
- AI Agent Context Management API
  - Added `AIAgent.updateContext(channelURL:context:completionHandler:)` to fully replace AI Agent context for a channel (PUT)
  - Added `AIAgent.patchContext(channelURL:context:completionHandler:)` to partially update AI Agent context for a channel (PATCH)

## 4.37.1 (Feb 20, 2026)

### New Features
- Add `message` property to `MultipleFilesMessageCreateParams`
  - Allows including a text message when sending multiple files in a single message

## 4.37.0 (Feb 11, 2026)

### New Features
- **AI Agent Conversation Initialization API**
  - Added `initConversation(params:completionHandler:)` method to `GroupChannel` for initializing conversations with AI agents
  - Added `InitConversationParams` class to specify initialization parameters (AI agent ID)
  - Added `setShouldSendFirstMessage(_:)` method to `MessengerSettingsParams` to control automatic welcome message behavior

### Improvements
- Added `context` property to `Conversation` class to expose AI Agent context data as a raw JSON string
- Updated default `aiAgentConversationStatusFilter` to include both `.open` and `.closed` states in `AIAgent.GroupChannelListQueryParams` and `AIAgent.GroupChannelUnreadMessageCountParams`

## 4.36.0 (Jan 29, 2026)

## Fixed

- Poll voterCount is now updated in real-time when vote events are received
- Fixed an issue where `GroupChannel.memberCount`, `GroupChannel.`joinedMemberCount, and `OpenChannel.participantCount` were not updated correctly when receiving member count update events from the server

### Deprecations

- **Chatbot Feedback APIs**
  - Deprecated `FeedbackHandler` typealias
  - Deprecated `Feedback` model class and related properties
  - Deprecated `BaseMessage.myFeedback` and `BaseMessage.myFeedbackStatus` properties
  - Deprecated feedback methods: `submitFeedback()`, `updateFeedback()`, `deleteFeedback()`
  - All deprecated feedback methods now return `ChatError.notSupported` error

- **Message Form APIs**
  - Deprecated `MessageForm` and `MessageFormItem` classes
  - Deprecated `BaseMessage.messageForm` property
  - Deprecated `submitMessageForm()` method now returns `ChatError.notSupported` error

- **Event Handling**
  - Deprecated `EventDetail.UpdateFeedbackMessage` event class
  - Deprecated `CollectionEventSource.eventFeedbackMessageUpdated` enum case

## 4.35.0 (Dec 18, 2025)

## Changed

- Refactor internal authentication layer into a standalone Swift Package (SendbirdAuthSDK)


## 4.34.2 (Dec 12, 2025)

## Bugfix

- Fixed a crash caused by double-resume of continuation in `StatAPIClient`

## Interface Changes

- Deprecated `BaseMessage` function `isResendable()`
  - Renamed to `isResendable(in:)`
## 4.34.1 (Nov 19, 2025)

## Bugfix

- Fixed NSMapTable race condition and double-free crashes in EventBroadcaster
- Fixed symbol recognition issues caused by conflicting names between the framework and internal classes.
## 4.34.0 (Nov 13, 2025)

## Features

- Added `didDelayConnection(retryAfter:)` delegate method to `ConnectionDelegate`.
  - A new callback method that is invoked when the server is overloaded. This callback provides information about the delay time before automatic reconnection. After the delayed time period, the SDK automatically initiates reconnection and triggers the callback sequence: `didStartReconnection()` → `didSucceedReconnection()`
- You can also handle the error after attempting to connect to Sendbird server via the completionHandler of `SendbirdChat.connect(userId: completionHandler:)`.

  ```
  SendbirdChat.connect(userId: {USER_ID}) { user, error in
      if let error {
          if error.errorCode == .serverOverloaded {
              let retryAfter = error.userInfo["retry_after"] as? UInt
              let reasonCode = error.userInfo["reason_code"] as? Int
              let errorMessage = error.userInfo["message"] as? String

              // The SDK will automatically retry after the specified delay time
              // and the result will be notified through `ConnectionDelegate.didSucceedReconnection()`.

              // Any custom handling

              return
          }
      }
  }
  ```

## Improvements

- Fix an issue that the UI could freeze when attempting to reconnect after going offline.
- Fix an issue that resending message could fail when attempting to reconnect after going offline.

## 4.33.0 (Nov 05, 2025)

## Features

- **AIAgent Message Feedback API**
  - Added `AIAgent.createMessagesFeedback()` method to create feedback for AI agent messages
  - Added `AIAgent.updateMessagesFeedback()` method to update existing feedback
  - Added `AIAgent.deleteMessagesFeedback()` method to delete feedback
  - Introduced `AIAgent.MessagesFeedbackRating` enum with `.good` and `.bad` rating options
  - Added parameter classes for feedback operations:
    - `AIAgent.BaseMessagesFeedbackParams` - Base parameters with channel URL and message ID
    - `AIAgent.CreateMessagesFeedbackParams` - Parameters for creating feedback with rating and optional comment
    - `AIAgent.UpdateMessagesFeedbackParams` - Parameters for updating feedback
    - `AIAgent.DeleteMessagesFeedbackParams` - Parameters for deleting feedback

## 4.32.0 (Oct 30, 2025)

## Features

* Added `closeConversation(completionHandler:)` publicly available for closing AI Agent conversations
## 4.31.1 (Oct 24, 2025)

* Improved stability of Auth module
* Improved message chunk local caching logic
* Added configurable timeout for invalidating typing indicator in group channels.
  * **Public Interface Changes:**
    * Added `SendbirdChatOptions.getTypingIndicatorInvalidateTimeout()` to get the current timeout value.
    * Added `SendbirdChatOptions.setTypingIndicatorInvalidateTimeout(_:)` to set the timeout value.

#### Note

* Removed v4.31.0 from distribution due to critical issues
* If you're experiencing runtime crashes in v4.31.0, please update to v4.31.1.
* If encode/decode methods of certain SendbirdChat classes or structs (e.g., `make` functions) are not working properly in v4.31.0, please update to v4.31.1.

## 4.31.0 (Oct 13, 2025)

## Features
- Network and authentication features have been separated into the `SendbirdAuth` library.
## 4.30.0 (Sep 24, 2025)

## Features
- Added the `helpdeskInfo` property to `GroupChannel`, representing customer support information for agent channel lists.
- Added the `handedOverAt` property to `Conversation`, indicating when the handoff to an agent occurred.

## Bug Fixes
- Fixed a bug where the participant count in an open channel could be displayed incorrectly.
- Fixed a memory leak issue related to Database resource management
- Fixed URLSession invalidation crash in APIClient.clear() method
- Fixed a bug where a specific value was missing during message serialization/deserialization.

## 4.29.3 (Sep 02, 2025)

## Improvements
- Resolved a bug in the API call logic that could lead to a crash in certain edge cases

## 4.29.2 (Aug 04, 2025)

## Improvements
- Fixed `completionHandler` not being called in `loadNextPage(completionHandler:)` in `PreviousMessageListQuery` when the query is declared as a local variable
- Fixed an issue where incorrect stat log were generated during WebSocket reconnection attempts
## 4.29.1 (Aug 01, 2025)

### Improvements
- Improved stability in real-time event handling

## 4.29.0 (Jul 23, 2025)

### New Features
- **Context Object Management API**: Added new public methods for managing AI Agent context objects
  - `GroupChannel.getContextObject(aiAgentId:completionHandler:)` - Retrieve context object for an AI agent
  - `GroupChannel.updateContext(_:aiAgentId:completionHandler:)` - Replace entire context data (PUT operation)  
  - `GroupChannel.patchContext(_:aiAgentId:completionHandler:)` - Merge context data with existing data (PATCH operation)

- **AIAgent**: Added a new class for AI Agent channel list management
  - Added `AIAgent.getGroupChannelCount(params:completionHandler:)` for getting AI Agent channel count
  - Added `AIAgent.getMyGroupChannelChangeLogs(token:params:completionHandler:)` for AI Agent channel change logs
  - Added `AIAgent.getMyGroupChannelChangeLogs(timestamp:params:completionHandler:)` for AI Agent channel change logs by timestamp
  - Added `AIAgent.getUnreadItemCount(params:completionHandler:)` for AI Agent channel unread count
  - Added `isAIAgent` property to `GroupChannel`
  - Added `isDesk` property to `GroupChannel`
  - Added `aiAgentChannelFilter` and `deskChannelFilter` to `GroupChannelListQueryParams`
  - Added `AIAgentGroupChannelListQueryParams` for AI Agent channel list queries
  - Added `AIAgentMyGroupChannelChangeLogsParams` for AI Agent channel change logs
  - Added `AIAgentUnreadItemCountParams` for AI Agent unread count queries

## 4.28.1 (Jul 21, 2025)

### Improvements

- Fixed a potential deadlock issue that could occur during stat log processing
- Improved stability of API request handling


## 4.28.0 (Jun 25, 2025)

### New Interfaces

- The below delegate methods have been added to `GroupChannelDelegate`

  - `func channelDidMarkAsRead(_ channel: GroupChannel, userIds: [String])`: called when a member in a Group Channel marks the channel as read
  - `func channelDidMarkAsUnread(_ channel: GroupChannel, userIds: [String])`: called when a member in a Group Channel marks a message as unread

- Accordingly, the below `GroupChannelDelegate` method has been deprecated. The above new delegate methods replace the below method

  - `func channelDidUpdateReadStatus(_ channel: GroupChannel, userIds: [String])`

- Added `knownActiveChannelURL` in `MessengerSettingsParams` for AIAgent channel reuse

## 4.27.3 (Jun 20, 2025)

### Improvements

- Fixed exposed database error message when running after initial installation
- Resolved an issue where some channels were missing when loading the channel list using GroupChannelCollection
- Fixed a crash that could occur during repeated WebSocket reconnection attempts

## 4.27.2 (Jun 10, 2025)

### Improvements

- Improved performance of real-time event handling to prevent possible delays

## 4.27.1 (May 30, 2025)

### Improvements

- Improved internal channel sync logic

## 4.27.0 (May 26, 2025)

### New Feature
- Added `markAsUnread(message: BaseMessage, completionHandler: SBErrorHandler?)` to `GroupChannel`. This new feature changes the read status of messages in the channel to `unread`, starting from the specified message.
```swift
groupChannel.markAsUnread(message) { error in 
  // Handle error if any.
}

// Listen to updates in the current user's `myLastRead` of the channel in the below `GroupChannelDelegate`.
// Also use this delegate method to listen to updates in the read status by other channel members.
func channelDidUpdateReadStatus(_ channel: BaseChannel, userIds: [String]) {
    // ...
}

// Listen to updates in the current user's unread message count in the below `UserEventDelegate`.
func didUpdateTotalUnreadMessageCount(unreadMessageCount:) {
    let totalUnreadCount = unreadMessageCount.groupChannelCount 
}
```

### New Interfaces 
- A new delegate method is added in `GroupChannelDelegate`.
  - This delegate method is called when the `readReceipts` of group channel is updated or when the current user's `myLastRead` of group channel is updated.  
```swift 
optional func channelDidUpdateReadStatus(_ channel: GroupChannel, userIds: [String])
```
- The below `GroupChannelDelegate` is deprecated. 
```swift
optional func channelDidUpdateReadStatus(_ channel: GroupChannel)
```

- Added `apiHost` and `wsHost` parameters to the InitParams initialization method
  - This allows custom API and WebSocket hosts to be set during initialization.


### Improvements
- Added `isAIAgent` and `isDesk` flags to `GroupChannel` class to indicate whether a channel is an AI Agent or Desk channel.

## 4.26.1 (May 21, 2025)

## Improvements
- Fixed an issue where the `apiResultHandler` was invoked 20 seconds after calling `MessageCollection.startCollection()`
- Fixed a bug where the `isPinnedMessage` property in `UserMessageCreateParams` was not applied when sending a `UserMessage`
## 4.26.0 (May 17, 2025)

## New Feature: AI Agent Now Available in Sendbird Chat SDK  
Let your chats talk smarter.

We’re thrilled to introduce a **brand-new AI Agent feature** in the Sendbird Chat SDK!  
Now, without requiring a separate integration, you can power your existing chat experience with intelligent AI-driven interactions, message templates, satisfaction surveys, and seamless agent handoff — **natively inside the Chat SDK.**

---

### What’s New?

#### 🤖 AI Agent Core Classes
Brand-new APIs and models to manage and interact with AI agents:
- `AIAgent` – The main entry point for all AI Agent operations.
- `AIAgent.Info` – Metadata and info about the agent.
- `AIAgent.MessengerSettingsParams` – Messenger UI and behavior configuration.
- `RawResponse` – Raw JSON wrapper for extensibility.

#### 🧠 AI Message Templates
Build smart, reusable message flows:
- **New classes**:  
  - `AIAgent.MessageTemplateListParams`  
  - `AIAgent.MessageTemplateResult`
- **New function**:  
  - `SendbirdChat.getAIAgentMessageTemplateList(...)`

#### 🛠️ AI Messenger Settings
Let the SDK fetch and apply dynamic widget/messenger configurations:
- `SendbirdChat.requestAIAgentMessengerSettings(...)`

#### 💬 Conversation Management
Manage and monitor AI-related conversation states and metadata:
- **New models**:  
  - `Conversation`, `ConversationChannelInfo`  
  - `ConversationHandoff`, `ConversationResolution`
- **Query API**:  
  - `SendbirdChat.createConversationListQuery(...)`
- **Enums**:  
  - `ConversationStatus` (.open / .closed)  
  - `ConversationListOrder` (.updatedAt / .createdAt)

#### 📊 Built-in CSAT (Customer Satisfaction) Surveys
Collect feedback natively from conversations:
- `GroupChannel.submitCSAT(...)`
- `GroupChannel.markConversationAsHandoff(...)`
- With resolution status enums: `.positive`, `.negative`, `.unresponsive`

#### 📂 File Message Enhancements
- `FileMessageCreateParams.message` now supports text alongside files.

---

### 🧪 Additional Enhancements
- `AppInfo` now includes `aiAgentInfo` for direct metadata access.
- Template variable parsing improved: primitive types are now auto-converted to `String`.

---

With this release, **AI-powered messaging is now a built-in capability** of the Sendbird Chat SDK.  
No need for a separate SDK or custom logic — just update, configure, and launch.

---

📘 [Explore the AIAgent Documentation](https://github.com/sendbird/sendbird-ai-agent/tree/main/ios)  
💬 Ready to build smarter chat? This update is your first step.

## 4.25.8 (May 16, 2025)

## Improvements
- Fixed a crash that could occur when updating an Atomic property in certain cases (e.g., when calling  `SendbirdChat.setAppVersion()`)

## 4.25.7 (May 13, 2025)

## Improvements
- Fixed a bug where sending a message with `UserMessageCreateParams.translationTargetLanguages` failed when using the API
- Fixed an occasional crash in `SBTimer.expire()`

## 4.25.6 (Apr 28, 2025)

## Improvements
- Fixed bug where `MessageCollection.succeededMessages` included failed messages from `MessageCollection.startCollection()`


## 4.25.5 (Apr 24, 2025)

## Improvements
- Fixed issue where WS command is not sent after API host changes
## 4.25.4 (Apr 10, 2025)

## Improvements
- Fixed a bug where calling `markAsRead()` multiple times in quick succession caused an `Exceeded acknowledgement timeout` error.
- Fixed a bug where the latest messages were not loaded when the app entered the foreground, if messages were filtered by `MessageListParams` in `MessageCollection`.

## 4.25.3 (Apr 08, 2025)

## Improvements
- Fixed a crash that could occur from updating `AtomicProperty` values

## 4.25.2 (Mar 14, 2025)

## Improvements
- Improved stability to resolve crashes when registering push device token or using device token cache.

## 4.25.1 (Mar 06, 2025)

## Improvements
- Fixed a bug where an `apiHost`'s trailing path gets cut off when set from `SendbirdChat.connect` and `SendbirdChat.authenticate`

## 4.25.0 (Feb 27, 2025)

## Improvements
### Minimum iOS Version Requirement Updated
- The minimum supported iOS version has been raised from iOS 12 to **iOS 13**.
- No changes to functionality—just ensuring compatibility with modern iOS environments.

## Features
- Added `BaseChannel.messageDeletionTimestamp representing the message deletion timestamp from the message archive.

## 4.24.3 (Feb 11, 2025)

## Improvements
- Improved logic to prevent crashes in `SessionWebSocketEngine`
- Added `AuthTokenType`
- Added `authTokenType` parameter to `authenticate()` (Default Value: `.sessionToken`)
    ```swift
    // using AccessToken
    SendbirdChat.authenticate(userId: USER_ID, authToken: ACCESS_TOKEN, authTokenType: .accessToken) { user, error in
    }

    // using SessionToken
    SendbirdChat.authenticate(userId: USER_ID, authToken: SESSION_TOKEN) { user, error in
    }
    SendbirdChat.authenticate(userId: USER_ID, authToken: SESSION_TOKEN, authTokenType: .sessionToken) { user, error in
    }
    ```
- Fixed a bug where `MessageCollectionDelegate` is not being called when a message is translated using `BaseChannel.translateUserMessage(_:targetLanguages:completionHandler:)`
- Fixed empty channels to be fetched later than non-empty channels, when fetching channels in `.latestLastMessage` order from local database
## 4.24.2 (Jan 16, 2025)

## Improvements
- Fixed Group Channel Change Logs to always show delivery receipts
- Improved speed of `GroupChannelCollection.loadMore()` when the `GroupChannelListQuery` is set with filters

## 4.24.1 (Dec 30, 2024)

### Improvement
  - Fixes an issue where changes to a user’s information(nickname, profile imge) were not reflected in `SuperGroupChannel`.
## 4.24.0 (Dec 19, 2024)

### Features
#### Reaction
  - Added `sampledUserInfoList` in `Reaction`
  - Added `ReactedUserInfo` representing each reacted user

#### Poll
  - Added support for `poll` in `BaseMessage`
  - Added `pollId` in `FileMessageCreateParams` and `MultipleFilesMessageCreateParams`

### Improvement
  - Improved logic to prevent crashes in `SessionWebSocketEngine`

## 4.23.2 (Dec 05, 2024)

### Improvement
- MessageCollection channel related delegates are deprecated
  - `messageCollection(_:context:updatedChannel:)` method is deprecated, use `messageCollection(_:channelContext:updatedChannel:)` instead
  - `messageCollection(_:context:deletedChannel:)` method is deprecated, use `messageCollection(_:channelContext:deletedChannel:)` instead

## 4.23.1 (Nov 22, 2024)

### Improvement
- Fixed an issue where the `GroupChannelListQuery` intermittently failed to pass results to the closure when calling `loadNextPage`.

## 4.23.0 (Nov 20, 2024)

### **Features**
SDK now supports `Custom Report Categories` configured through Sendbird Dashboard, which takes effect after restarting the app.
Previous report categories will remain until app restart.

- Added `SendbirdChat.getReportCategoryInfoList(completionHandler:)`
- Added `ReportCategoryInfo`
    - Added new `report()` methods with using `ReportCategoryInfo`

        ```swift
        class SendbirdChat {
            // Fetch list of `ReportCategoryInfo`
            public static func getReportCategoryInfoList(completionHandler: ReportCategoryInfoListHandler? = nil)
        }

        class BaseChannel {
            public func report(
                reportCategoryInfo: ReportCategoryInfo,
                reportDescription: String?,
                completionHandler: SBErrorHandler?
            )
            public func reportUser(
                _ offendingUser: User,
                reportCategoryInfo: ReportCategoryInfo,
                reportDescription: String?,
                completionHandler: SBErrorHandler?
            )
            public func reportMessage(
                _ message: BaseMessage,
                reportCategoryInfo: ReportCategoryInfo,
                reportDescription: String?,
                completionHandler: SBErrorHandler?
            )
        }
        ```
- Deprecated `ReportCategory`
    - Deprecated `BaseChannel.report(category:reportDescription:completionHandler:)`
    - Deprecated `BaseChannel.report(offendingUser:reportCategory:reportDescription:completionHandler)`
    - Deprecated `BaseChannel.report(message:reportCategory:reportDescription:completionHandler)`

### Improvement
- Improved SDK's memory cache management.

## 4.22.1 (Nov 08, 2024)

### Improvements
- Fixed bug where `Reaction.hasCurrentUserReacted` doesn’t give correct value in some cases
- Fixed bug where `GroupChannelCollection.loadMore` gives incorrect channels when created with `GroupChannelListQuery` with `latestLastMessage` order


## <strike>4.22.0 (Nov 07, 2024)</strike> *DEPRECATED*
**Deprecated as this version causes wrong ordering of channels from `GroupChannelCollection.loadMore()` when the collection is created by `GroupChannelListQuery` with `.latestLastMessage` order.**
#### Features
- Added new properties in `Reaction` to support more users
    ```swift
    class Reaction {
        
        /// A list of sampled userIds that have reacted to this Reaction.
        public var sampledUserIds: [String]
        
        /// A count of the number of users who have reacted to this.
        public var count: UInt
        
        /// A flag indicating whether the current user has reacted to this.
        public var hasCurrentUserReacted: Bool
    }
    ```
- Added a property and classes for representing template messages.
    - Introduced `ContainerOptions` class
    - Introduced `SimpleTemplateData` class
    - Introduced `TemplateMessageData` class
    - Added `templateMessageData` property of type `TemplateMessageData` to `BaseMessage` class
- Added `BaseChannel.deleteMessage(messageId:hardDelete:completionHandler:)` to hard delete the message


## 4.21.10 (Oct 28, 2024)

## Improvements 
- Disabled read/unread member count for `AdminMessage`

## 4.21.9 (Oct 21, 2024)


## Improvements
- Improved logic to prevent crashes in `SessionWebSocketEngine`

## 4.21.8 (Oct 08, 2024)


## Improvements
- Fixed a crash in `ChunkRange.contains(_:)` logic

## 4.21.7 (Oct 03, 2024)


## Improvements
- Fixed occasional crash in `SessionWebSocketEngine.listen()` when reconnecting.

## 4.21.6 (Sep 26, 2024)


## Improvements
- Improved `SendbirdChat.initialize()` and `SendbirdChat.connect()` speed when `isLocalCachingEnabled` is true
- Improved handling events related to reactions
- Fixed a bug where a channel gets unexpectedly unhidden upon receiving a new message

## 4.21.5 (Sep 23, 2024)


## Improvements
- Fixed a crash in range check logic

## 4.21.4 (Sep 23, 2024)


## Improvements
- Added timeout in `GroupChannelCollection.loadMore()` to prevent long delay during fetching channels
- Fixed a bug where non-operator's message affects the last message and the unread message count for exclusive channels
- Modified `GroupChannel.markAsRead` behavior when called multiple times so that `GroupChannelDelegate.channelWasChanged(channel)` gets called when the unread count gets cleared

## 4.21.3 (Sep 11, 2024)


## Improvements
- Fixed bug where `requestId` is not being set properly when sending a user message

## 4.21.2 (Sep 10, 2024)


## Improvements
- Fixed internal `messageChangeLog` in `MessageCollection` not updating to correct next token.

## 4.21.0 (Aug 29, 2024)


## New Interfaces
- Supports customTypes filtering on gets unreadItemCount
  - Added `getUnreadItemCount(params:completionHandler:)` method in `SendbirdChat` class
  - Added `GroupChannelUnreadItemCountParams` class
  - Deprecated `getUnreadItemCount(key:completionHandler:)` method in `SendbirdChat` class
- Added `EventDetail` in `ChannelContext` to hold detailed information of channel events
  - i.e. Getting an inviter/invitees information when a channel has been added from receiving an invitation:
       ```swift
       func addedChannels( _ collection: GroupChannelCollection, context: ChannelContext, addedChannels: [GroupChannel]) {
           if let detail = context.eventDetail as? EventDetail.UserReceivedInvitation {
               let inviter = detail.inviter
               let invitees = detail.invitees
           }
       }
       ```
- Added interfaces for `MessageForm` to work with Sendbird dashboard  
(`Form` interfaces have been deprecated)
  - Added `submitMessageForm(completionHandler:)` method in `BaseMessage` class
  - Added `messageForm` property in `BaseMessage` class
  - Added `MessageForm` class
  - Added `MessageFormItem` class
  - Added `MessageFormItem.Style` class
  - Added `MessageFormItem.LayoutType` enum
  - Added `MessageFormItem.ResultCount` enum
  - Deprecated `submitForm(form:completionHandler)` method in `BaseMessage` class
  - Deprecated `forms` property in `BaseMessage` class
  - Deprecated `Form` class and interfaces
  - Deprecated `FormField` class and interfaces
  - Deprecated `FormFieldAnswer` class and interfaces

## Improvements
- Fix invalid query parameter value in `getTotalScheduledMessageCount` request

## 4.20.0 (Aug 07, 2024)

## New Interfaces
- Support pinned message in `OpenChannel`
    - Added `pinnedMessageIds` property in `BaseChannel`
    - Added `lastPinnedMessage` property in `BaseChannel`
    - Added `pinMessage` method in `BaseChannel`
    - Added `unpinMessage` method in `BaseChannel`
    - Added `channelDidUpdatePinnedMessages` in `OpenChannelDelegate`
    - Improved `SendbirdChat.createPinnedMessageListQuery` to use in `OpenChannel`

## Improvements
- Added `hasBot` and `hasAIBot` properties in `GroupChannel`

## 4.19.9 (Jul 26, 2024)

## Improvements
- Fixed an issue with apiResult of the handler of `MessageCollection` receiving messages from a point in time before `resetMyHistory()` call
- Fixed to remove messages before resetMyHistory time from database when calling resetMyHistory
- Fixed for freeze status not updating
- Fixed timing for updating the count of participants

## 4.19.8 (Jul 09, 2024)

## Improvements
- Deprecated `SendbirdChat.authenticateFeed`; Please use `SendbirdChat.authenticate` instead. 
- Added `SendbirdChat.getTotalUnreadNotificationsCount` to get the total unread notification count of the user.
- Renamed `markAsViewed(messages:)` to `logViewed(messages:)`.
- Added push notification handling methods to accept the API host as a parameter for sending delivered and clicked requests.
    - `SendbirdChat.markPushNotificationAsDelivered(apiHost:remoteNotificationPayload:completionHandler:)`
    - `SendbirdChat.markPushNotificationAsClicked(apiHost:remoteNotificationPayload:completionHandler:)`
- Fixed an issue where `RequestHeadersContext` crashes due to `_swift_release_dealloc`. 

## 4.19.7 (Jun 13, 2024)

## Improvements
- Add macOS support.
- Add static library SDK.
- Fixed `Reaction` `hash` and `isEqual` to reflect same properties.

## 4.19.6 (May 30, 2024)

## Improvements
- Fixed an arithmetic overflow issue when entering a GroupChannel.  

## 4.19.5 (May 21, 2024)

## Improvements
- Fixed `reportUsers` request failure issue
- Fixed integer overflow when trying to access `Reaction.hash`
- Improved stability

## 4.19.4 (May 17, 2024)

## Improvements
- Fixed `reportUsers` request failure issue
- Fixed an issue with submitform request not working correctly
- Reduced the network traffic for the stats
- Improved stability

## 4.19.3 (May 02, 2024)

## Improvements
- Improved huge gap checking and message fill logic
- Fixed a bug where the API host setting is not applied to `authenticateFeed()`

## 4.19.2 (Apr 12, 2024)

## Improvements
- Fixed feedback status changing when feedback payload is encoded
- Removed `v` from Sendbird ChatSDK tags
- SwiftLint integration and warning fixes
- Improved stability 

## v4.19.1 (Apr 05, 2024)

- Improved stability.
- Fixed feedback status changing when feedback payload is encoded.

## v4.19.0 (Apr 04, 2024)

- Updated iOS deployment target to 12.0
- Updated Xcode version to 15.0 for building SendbirdChatSDK framework
- Added `PrivacyInfo.xcprivacy` for [Apple Privacy Manifest](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files)

## v4.18.0 (Mar 28, 2024)

### New Interfaces
- Added `keys` filter to `MessageTemplateListParams`
- Added `markPushNotificationAsClicked(remoteNotificationPayload:completionHandler:)` to `SendbirdChat`
- Added `markAsViewed(messages:)` to `FeedChannel`
  - Deprecated `logImpression(messages:)` in `FeedChannel`
- Added `logClicked(message:)` to `FeedChannel`

### Improvements
- Fixed a bug where the `myLastRead` was updated with the improper timestamp
- Improved stability

## v4.17.0 (Feb 28, 2024)

### New Interfaces
- Added message template interfaces
    - Added classes
        - `MessageTemplateListParams` class
        - `MessageTemplate` class
        - `MessageTemplateInfo` class
        - `MessageTemplateList` class
    - Added functions
        - `getMessageTemplateList(token:params:completionHandler:)` function in `SendbirdChat` class
        - `getMessageTemplate(key:completionHandler:)` function in `SendbirdChat` class
    - Added handlers 
        - `MessageTemplateHandler` in `Handlers` class
        - `MessageTemplateListHandler` in `Handlers` class
    - Added `messageTemplateInfo` property in `AppInfo` class

### Improvements
- Fixed negative value setting case when backsync progress
- Improved stability

## v4.16.1 (Feb 21, 2024)

### Improvements
- Fix an issue where the `completionHandler` of `sendFileMessage` would be called multiple times. 

## v4.16.0 (Feb 16, 2024)

### New Interfaces 
- Added the `notificationPriority` property to `BaseMessage` class

### Improvements
- Fixed `.data` of `MultipleFilesMessage`
- Fixed `UploadedFileInfo.thumbnail.url` returning a `plainURL` without `eKey` when file encryption attribute is ON 

## v4.15.4 (Feb 14, 2024)

- Fixed a bug where the stat collector is not enabled when the `authenticateFeed()` is used
- Fixed a bug where the unread message count of feed channel becomes zero when the SDK receives a message from the chat notification channel
## v4.15.3 (Feb 02, 2024)

- Improved unread message count logic

## v4.15.2 (Jan 31, 2024)

- Improved stability

## v4.15.1 (Jan 12, 2024)

- Initialization improving
  - Added `needsSynchronous` property in `InitParams` class
  - Added `init(applicationId:isLocalCachingEnabled:localCacheConfig:logLevel:appVersion:needsSynchronous:)` method in `InitParams` class
  - Added `InitializationState` enum
  - Added `executeOrWaitForInitialization(executeHandler:)` method in SendbirdChat
  - Deprecated `initializeSynchronously(params: InitParams)` method in `SendbirdChat`.
    - Set `needsSynchronous` in `InitParams` to `true` and use `initialize(params:migrationStartHandler:completionHandler:)` instead.
  - Modified qos priority of local caching migration queue
- Added `inMemoryUserInfo` property in `BaseMessage`
- Fixed feedback not working correctly
- Added localizedFailureReason for `ChatError.connectionCanceled` error when the app moved to background while connecting
- Improved stability

## v4.15.0 (Jan 12, 2024)

### **Improvements**

- Improved stability

## v4.14.2 (Dec 28, 2023)

### **Improvements**

- Improved stability

## v4.14.1 (Dec 21, 2023)

### **Improvements**

- Added `Form`, `FormField` and `FormFieldAnswer` model classes.
- Added `submitForm(form:completionHandler:)` public interface.
- Added `forms` and `suggestedReplies` properties in `BaseMessage`.

## v4.14.0 (Dec 19, 2023)

### **Improvements**

- Added `Feedback` and `Feedback.Status` model classes
- Added public interfaces methods in `BaseMessage` 
   - Added `submitFeedback(rating:comment:completionHandler:)`
   - Added `updateFeedback(rating:comment:completionHandler:)`
   - Added `deleteFeedback(completionHandler:)`
- Fixed a bug where the `messageCollection(_:context:channel:addedMessages:)` is not invoked after reconnecting if the `MessageCollection` object was created for an empty group channel

## v4.13.2 (Dec 14, 2023)

### **Improvements**

- Fixed group channel's metadata being overwritten by group channel changelog when using local caching without turning on the app attribute `enable_changelog_metadata`
- Updated SendbirdChatSDK licenses
- improve Stability

## v4.13.1 (Dec 01, 2023)

### **Improvements**
- Fixed a bug where the order of the messages from the `messageCollection(_:context:channel:addedMessages:)` delegate was not sequential

## v4.13.0 (Nov 24, 2023)

### **Improvements**
- Added `logCustom()` in `FeedChannel` to log custom stat
- Added `NotificationMessageStatus` to represent whether the message was read or not
- Changed to not change channel's `isDirty` property when app switches from background to foreground
- Removed rate limit from markAsRead
- Improved logic to call the API in unnecessary situations in the `getChannel` while using local caching
- Improved stability

## v4.12.3 (Oct 31, 2023)

- Improved stability

## v4.12.2 (Oct 27, 2023)

- Added methods on `GroupChannel`
  - `getDeliveryStatus(includeAllMembers:)`
  - `getDeliveryStatusAsObjects(includeAllMembers:)`
  - `getReadStatusAsObjects(includeAllMembers:)`
- Added `DeliveryStatus`, `ReadStatus`
- Fixed Syntax error in SQL statement
- Added `extendedMessagePayload` property to `BaseMessage`
- Improved stability

## v4.12.1 (Oct 12, 2023)

### **Improvements**
- Fixed a bug where the callback of `__getUIKitConfiguration()` can be called twice.
- Stability improvements.

## v4.12.0 (Sep 25, 2023)

### **Improvements**
- Fixed an issue where `MessageCollection` doesn't update messages when reconnected.
- Stability improvements.

## v4.11.1 (Sep 15, 2023)

### **Improvements**
- Fixed an issue where `MessageCollection` doesn't update messages when reconnected.
- Stability improvements.

## v4.11.0 (Sep 01, 2023)

### **Improvements**

- Added `createdBefore` and `createdAfter` filters in GroupChannelListQueryParams and PublicGroupChannelListQueryParams.
- Added `enableAutoResend` in `InitParams.LocalCacheConfig` to control auto-resending feature when local cache is enabled.
- Added `NotificationData` class.
- Added `isCategoryFilterEnabled` property in `FeedChannel`.
- Added `isTemplateLabelEnabled` property in `FeedChannel`.
- Added `categories` property in `FeedChannel`.

## v4.10.0 (Aug 18, 2023)

### **Features**

- You can mark push notifications as delivered within the SDK, tracking delivery status.
  - Added `SendbirdChat.markPushNotificationAsDelivered`.

```swift
SendbirdChat.markPushNotificationAsDelivered(remoteNotificationPayload: payload)
```

- Added 'SendbirdChat.authenticateFeed' for Sendbird Notifications
- Added 'SendbirdChat.refreshNotificationCollections' for Sendbird Notifications

### **Improvements**

- Fixed a bug where the group channel changelogs did not update the group channel metadata
- Added `copyMultipleFilesMessage(_:toTargetChannel:completionHandler:)`
- Added `resendMultipleFilesMessage(_:fileUploadHandler:completionHandler:)`
- Stability improvements.

## v4.9.6 (Jul 21, 2023)

### **Improvements**

- Fixed a bug where the group channel changelogs did not update the group channel metadata

## v4.9.5 (Jul 13, 2023)

### **Improvements**

- Resolved the inconsistency between WebSocket connection state and network reachability
- Fixed a crash that can happen when SessionExpiredEvent is received
- Improved stability

## v4.9.4 (Jul 11, 2023)

### **Improvements**

- Added `isBot` property in `User` model to identify whether the sender is a Bot

## v4.9.3 (Jun 27, 2023)

### **Improvements**

- Fixed a bug where GroupChannelDelegate method func `channelDidUpdateTypingStatus(_ channel: GroupChannel)` was not being called when a typer becomes idle

## v4.9.2 (Jun 22, 2023)

### **Improvements**

- Fixed a security flaw related to the connection
- Fixed a bug where a group channel can be filtered out when a message in the channel is removed
- Improved stability

## v4.9.1 (Jun 14, 2023)

### **IMPORTANT NOTICE**

```diff
iOS Chat SDK version `4.9.0` has a bug where FileMessage is not received. Please skip version `4.9.0`, and update to version **`4.9.1`** or above instead.
```

### **Improvements**

- Fixed FileMessage being parsed as MultipleFilesMessage

## v4.9.0 (Jun 09, 2023)

### **Features**

### MultipleFilesMessage

You can send a `MultipleFilesMessage` that contains multiple files in a single message via `GroupChannel.sendMultipleFilesMessage(params:fileUploadHandler:completionHandler:)`

- Added `MultipleFilesMessage`.
- Added `GroupChannel.sendMultipleFilesMessage`, `MultipleFilesMessageCreateParams`, `UploadableFileInfo` and `UploadedFileInfo`.
- Added `MultipleFilesMessageHandler` and `FileUploadHandler`.
- Added `SendbirdChat.getMultipleFilesMessageFileCountLimit()` that indicates the maximum count of files that can be included in a single message.

```swift
let params = MultipleFilesMessageCreateParams(
    uploadableFileInfoList: [UploadableFileInfo(file: file), UploadableFileInfo(fileURL: fileUrl)]
)

channel.sendMultipleFilesMessage(
    params: params,
    fileUploadHandler = { requestId, index, uploadableFileInfo, error ->
        // handle the upload result of each UploadableFileInfo.
    },
    completionHandler = { message, error ->
        // handle the result of sending MultipleFilesMessage.
    }
)
```

## v4.8.6 (Jun 07, 2023)

### Improvements

- Fixed not to hang main thread when requesting huge gap API
- Fixed issues in `MessageCollection.startCollection` and `NotificationCollection.startCollection`
  - Fixed an error that returned duplicate cache messages
  - Fixed an issue that did not fetch cache messages based on starting point
- Resolved DB migration issue

## v4.8.5 (May 24, 2023)

### Improvements

- Fixed `MessageCollectionDelegate.messageCollection(_:context:channel:updatedMessages:)` to be invoked after sending a message via API fallback
- Fixed `GroupChannelCollectionDelegate.channelCollection(_:context:addedChannels:)` to not be invoked for added messages until `loadMore` is called in `GroupChannelCollection`

## v4.8.4 (May 17, 2023)

### Improvements

- Improved stability

## v4.8.3 (May 16, 2023)

### Improvements

- Improved stability

## v4.8.2 (May 12, 2023)

- Added `includeParentMessageInfo` to `PinnedMessageListQueryParams`

## v4.8.1 (May 10, 2023)

### **Improvements**

- Fixed a crash issue that occurred when encoding `User`

## v4.8.0 (May 03, 2023)

### **Features**

### PinnedMessageListQuery

You can now retrieve all pinned messages within a GroupChannel by the `PinnedMessageListQuery`.

- Added `PinnedMessage`
- Added `PinnedMessageListQuery`, `PinnedMessageListQueryParams`
- Added `createPinnedMessageListQuery(params:)` for `GroupChannel` object

```swift
let queryParams = PinnedMessageListQueryParams { params in
    params.limit = 20
    // Set other properties in `params`
}
self.query = channel.createPinnedMessageListQuery(queryParams)
self.query.loadNextPage { messages, error in
    // Handle result
}
```

### **Improvements**

- Added URL encoding for `userId` with non-ascii characters

## v4.7.0 (Apr 26, 2023)

### **Features**

### (Moderation) Automatically detect when user is unmuted

You can now automatically detect when a muted user is unmuted by leveraging `MessageCollection`.
Clients will now receive `MessageCollectionDelegate.messageCollection(_:context:updatedChannel:)` with `CollectionEventSource.eventUserUnmuted` when an user is unmuted after their muted duration has expired, on top of explict unmute calls. This now means that you can easily transition user’s experience and allow them to chat even more seamlessly.
Note that this is a MessageCollections only feature! We recommend all of our clients to give it a try if you haven’t : )

### Improvements

- Updated iOS deployment target to 11.0 for Xcode 14.1+
- Fixed crash issue that occurred when encoding GroupChannel

## v4.6.7 (Apr 19, 2023)

### Improvements

- Improved stability

## v4.6.6 (Apr 12, 2023)

### Improvements

- Changed default value of nextResultSize and prevResultSize in MessageCollection to 40
- Stability improvements

## v4.6.5 (Apr 10, 2023)

- Fixed a bug where a group channel collection returns channels for other user who used the device

## v4.6.4 (Apr 04, 2023)

- Fixed an error where the previous user's channels remained in the database

## v4.6.3 (Mar 30, 2023)

- Fixed a bug where a group channel collection could return duplicated channels
- Improved local caching hit ratio

## v4.6.2 (Mar 24, 2023)

### Improvements

- Fixed group channel collection's channelList not being updated properly after hiding a channel
- Added ephemeral support for open channels
- Fixed a bug where the 'Allowed domains' denies the connection from the SDK

## v4.6.1 (Mar 20, 2023)

### Improvements

- Fixed an issue where network wouldn't properly reconnect when connect() is called again with a different user id

## v4.6.0 (Mar 14, 2023)

### **Features**

### **Set your own Local Caching DB size**

You can now control the size of your local cache. Starting from 64mb, decide how much you want to store (Default: 256mb).
Once the size limit is reached, the SDK will automatically remove messages and channels with pre-specified logic (`clearOrder`) so that you don't have to actively manage it.

- Added DB size related properties in `LocalCacheConfig`

```swift
let localCacheConfig = LocalCacheConfig()
localCacheConfig.maxSize = 256
localCacheConfig.clearOrder = .messageCollectionAccessedAt
```

- Added SendbirdChat.getTotalUnreadMessageCountWithFeed(params:completionHandler:)
  - Deprecated SendbirdChat.getTotalUnreadMessageCount(params:completionHandler:)
- Added UserEventDelegate.didUpdateTotalUnreadMessageCount(unreadMessageCount:)
  - Deprecated UserEventDelegate.didUpdateTotalUnreadMessageCount(\_:totalCountByCustomType:)

## v4.5.3 (Mar 10, 2023)

- Fixed an issue where push notification doesn't get delivered to some users

## v4.5.2 (Mar 08, 2023)

## Features

### Encrypting Local Caching

Locally saved chats in your user's device can now be encrypted with `FileProtectionType.completeUnlessOpen` protection level.
To enable this protection, please refer to below guide and API Reference.

### Brief guide

When creating `InitParams`, set `LocalCacheConfig.isEncryptionEnabled` to `true`. This option is turned off by default, so you don't have to set anything up if you don't intend to use it.

```Swift
let localCacheConfig = LocalCacheConfig(isEncryptionEnabled: true)
let initParams = InitParams(
    applicationId: appId,
    isLocalCachingEnabled: true,
    localCacheConfig: localCacheConfig
)
```

## v4.5.1 (Mar 07, 2023)

### **Improvements**

- Fixed not to delete pendingPushToken after applying cache configuration

## v4.5.0 (Mar 03, 2023)

> :warning: **DO NOT USE THIS VERSION**: There is a bug where the pending push token is removed after connecting a user.

### **Features**

### **Polls in Open Channel**

Polls is now supported in both Open Channels and Group Channels!

#### **Specification**

Moved following methods from `GroupChannel` to `BaseChannel`:

- func updatePoll(pollId: Int64, params: PollUpdateParams, completionHandler: PollHandler?)
- func deletePoll(pollId: Int64, completionHandler: SBErrorHandler?)
- func closePoll(pollId: Int64, completionHandler: PollHandler?)
- func addPollOption(pollId: Int64, optionText: String, completionHandler: PollHandler?)
- func updatePollOption(pollId: Int64, pollOptionId: Int64, optionText: String, completionHandler: PollHandler?)
- func deletePollOption(pollId: Int64, pollOptionId: Int64, completionHandler: SBErrorHandler?)
- func votePoll(pollId: Int64, pollOptionIds: [Int64], completionHandler: PollVoteEventHandler)
- func getPollChangeLogs(token: String?, completionHandler: PollChangeLogsHandler?)
- func getPollChangeLogs(timestamp: Int64, completionHandler: PollChangeLogsHandler?)
- func createPollListQuery(limit: UInt = 20) -> PollListQuery?
- func createPollVoterListQuery(pollId: Int64, pollOptionId: Int64, limit: UInt = 20) -> PollVoterListQuery

Added the following interfaces in OpenChannelDelegate:

- func channel(\_ channel: OpenChannel, didUpdatePoll event: PollUpdateEvent)
- func channel(\_ channel: OpenChannel, didVotePoll event: PollVoteEvent)
- func channel(\_ channel: OpenChannel, pollWasDeleted pollId: Int64)

Added the following interfaces in Polls:

- `Poll.serialize()`
- `Poll.build(fromSerializedData:)`

### **Improvements**

- Fixed a bug where the size of the DB file was not being updated after disconnection

## v4.4.0 (Feb 22, 2023)

> :warning: **DO NOT USE THIS VERSION**: There is a bug where the pending push token is removed after connecting a user.

### **Features**

### Disconnect Websocket only

When you call `SendbirdChat.disconnect`, it disconnects the WebSocket and clears local cache. You can think of it as logging out.

In some cases, you need to only disconnect the WebSocket. You can now do it by calling `SendbirdChat.disconnectWebSocket`.
It only disconnects the WebSocket and preserves the local cache.

```swift
SendbirdChat.disconnectWebSocket {
    // onDisconnected
}
```

To connect again after disconnecting with `disconnectWebSocket()`,
use [SendbirdChat.connect()](https://sendbird.com/docs/chat/v4/ios/application/authenticating-a-user/authentication#2-connect-to-the-sendbird-server-with-a-user-id).

```swift
SendbirdChat.connect(userId: userId) { user, error in
    if let user = user {
        // onConnected
    } else {
        // Handle error.
    }
}
```

### **Improvements**

- Fixed to prevent initializing SendbirdChat multiple times with same `applicationId` and `isLocalCachingEnabled`

## v4.3.2 (Feb 16, 2023)

> :warning: **DO NOT USE THIS VERSION**: There is a bug where the pending push token is removed after connecting a user.

- Fixed group channel querying with nickname filters (`nicknameContainsFilter`, `nicknameExactMatchFilter`, `nicknameExactMatchFilter`) to behave the same whether or not local caching is enabled

## v4.3.1 (Feb 15, 2023)

> :warning: **DO NOT USE THIS VERSION**: There is a bug where the pending push token is removed after connecting a user.

- Added default value for `params` argument in each interface:
  - `BaseChannel.getMessageChangeLogs(token:params:completionHandler)`
  - `BaseChannel.getMessageChangeLogs(timestamp:params:completionHandler)`
  - `SendbirdChat.getMyGroupChannelChangeLogs(token:params:completionHandler)`
  - `SendbirdChat.getMyGroupChannelChangeLogs(timestamp:params:completionHandler)`
- `registerDevicePushToken(_:unique:completionHandler:)` passes error to completionHandler when called before SendbirdChat is initialized
- Fix a bug that the collection's callback is not called

## v4.3.0 (Feb 01, 2023)

### **Features**

Participant class in Open Channel

Participant is a new interface for User who joined Open Channel. It's optimized for scalability and contains much lighter information about the User than a Member in Group Channel.
Now clients can implement Open Channels easier in SDK with more built-in capabilities. You can compare how Member, Participant, and User are different [here]("https://sendbird.com/docs/chat/v4/ios/user/overview-user#2-user-types").

- `Participant` holds essential information about the participant like below. They contain their muted status (`is_muted`) on top of basic User information.

```
@objc(SBDParticipant)
public class Participant: User {

    @objc
    public internal(set) var isMuted: Bool

    @objc
    public func serialize() -> Data?

    @objc
    public class func build(fromSerializedData data: Data?) -> Self?
}
```

- `ParticipantListQuery.loadNextPage(completionHandler: @escaping UserListHandler)` now returns `[Participant]`
  - For backward compatibility, the `UsersHandler` returns `User` list, but it can be casted into `Participant`

## v4.2.4 (Jan 20, 2023)

### **Features**

You can now set longer timeout value (Previously 10s) for session token expiry. (Default: 60s, Maximum: 1800s). This means that Sendbird SDK will wait longer for your new session token, making it easier for you to reconnect to our service.

- `@objc class func setSessionTokenRefreshTimeout(_ timeout: Int)`

### **Improvements**

- Fixed bug where `BaseChannelHandler.onChannelChanged` and `GroupChannelHandler.onPinnedMessageUpdated` are not being called when the pinned message is updated
- Fixed channelURL filter not working when fetching pendingMessage
- Fixed wrong channels being returned in copyMessage completionHandler

### **Improvements**

- Improved database synchronization stability

## v4.2.2 (Jan 04, 2023)

### **Improvements**

- Fixed a bug where unread count of channels is not updated in time
- Changed to ensure reachability notification is called on the main thread

## v4.2.1 (Dec 15, 2022)

### **Improvements**

- Fixed a bug where channel filters (ex: `channelURLFilter`) were not applied properly in `GroupChannelCollection`

## v4.2.0 (Dec 9, 2022)

### **Features**

### **Pinned Message :pushpin:**

Pinned Message is released. You can now maintain a special set of messages (up to 10 per channel) that you want everyone in the channel to share. It can be anything from announcements, surveys, upcoming events, and any many more. Pin your messages and never miss them!
Stay tuned for updates as we are rolling out more exciting features and see below for exact specifications:point_down:

#### **Specification**

- Pin when sending a message
  - `UserMessageCreateParams.isPinnedMessage: Bool = false`
  - `FileMessageCreateParams.isPinnedMessage: Bool = false`
- Pin existing message
  - `GroupChannel.pinMessage(messageId:completionHandler:)`
- Unpin a message
  - `GroupChannel.unpinMessage(messageId:completionHandler:)`
- Pinned messages
  - `GroupChannel.lastPinnedMessage: BaseMessage? = nil`
  - `GroupChannel.pinnedMessageIds: [Int64]? = nil`

#### **We strongly recommend using Collections (Message, Channel) to implement Pinned Messages as it would automatically take care of numerous events out of the box when messages are created, updated, and deleted.**

---

### **Improvements**

- Added `use_local_cache` to the request header
- Removed internal logs

## v4.1.8 (Dec 02, 2022)

### Improvements

- Added `urlSession(_:task:didCompleteWithError:)` method implementation to the native web socket engine

## v4.1.7 (Nov 29, 2022)

### Improvements

- Fixed a memory leak in the web socket engine
- Added error log when using uninitialized Sendbird instance
- Fixed to upsert channel change into database when receiving events
- Fixed to use cached open channel when receiving system event

## v4.1.6 (Nov 16, 2022)

### Improvements

- Fixed a bug where `GroupChannelCollection::loadMore`'s `completionHandler` is not called under iOS 13

## v4.1.5 (Nov 09, 2022)

### Improvements

- Fixed a crash issue when logging in RequestQueue

## v4.1.4 (Nov 09, 2022)

### Improvements

- Fixed filtering logic (`joinedOnly`) in `GroupChannelListQuery.myMemberStateFilter`
- Fixed an issue where deleted channels remain in the local cache
- Applied atomicity to `cacheChannels`, `hasNext` in `GroupChannelCollection`
- Fixed concurrency issue in `SafeDictionary`

## v4.1.3 (Nov 02, 2022)

### Improvements

- Fixed concurrency issue in `CachedDataMap`

## v4.1.2 (Oct 27, 2022)

- Fixed `MarkAsDelivered(remoteNotificationPayload: completionHandler:)` to work without being connected
- Fixed a deserialized fileMessage's eKey not updating
- Added reachability log
- Fixed concurrency issue on user connection

## v4.1.1 (Oct 21, 2022)

- Fixed a bug where the request ID of the user message response sent through the API is empty
- Fixed a bug when parsing other user's VOTE event
- Fixed a bug where poll changeLog not being delivered in message collection
- Changed PollListQueryParams.limit's defalut value 20 to 10
- Fixed default value of user.isActive

## v4.1.0 (Oct 14, 2022)

# Features

## Polls

Polls is released :tada: Here’s where we think it will be really powerful.

- Collect feedback and customer satisfaction
- Drive engagement by receiving participants in preferences
- Run surveys and quiz shows
- And many more!

## Scheduled messages

Scheduled messages is released Here’s where we think it will be really useful.

- Let your users queue their messages for the future
- Set helpful reminders and notifications to nudge certain actions
- And many more!

## Improvements

Please note that both Polls and Scheduled Messages are released as beta features. Thus specific parameters and properties may change to improve client’s overall experience.

Stay tuned for updates as we are rolling out more exciting features and see below for exact specifications

---

## Specification

### Polls

- Create
  - `Poll.create(params: PollCreateParams, completionHandler: @escaping PollHandler)`
  - `UserMessageCreateParams.pollId`
- Read
  - `Poll.get(params: PollRetrievalParams, completionHandler: @escaping PollHandler)`
  - `SendbirdChat.createPollListQuery(params: PollListQueryParams)`
  - `SendbirdChat.createPollListQuery(paramsBuilder: (PollListQueryParams) -> Void)`
  - `GroupChannel.createPollListQuery(limit: UInt)`
  - `UserMessage.poll`
- Update
  - `GroupChannel.updatePoll(pollId: Int64, params: PollUpdateParams, completionHandler: PollHandler?)`
  - `GroupChannel.closePoll(pollId: Int64, completionHandler: PollHandler?)`
- Delete
  - `GroupChannel.deletePoll(pollId: Int64, completionHandler: SBErrorHandler?)`
- Others:
  - `Poll`
  - `GroupChannel.getPollChangeLogs(token: String?, completionHandler: PollChangeLogsHandler?)()`
  - `GroupChannel.getPollChangeLogs(timestamp: Int64, completionHandler: PollChangeLogsHandler?)()`
  - `PollData`
  - `GroupChannelDelegate.channel(_ channel: GroupChannel, didUpdatePoll event: PollUpdateEvent)`
  - `GroupChannelDelegate.channel(_ channel: GroupChannel, didVotePoll event: PollVoteEvent)`
  - `GroupChannelDelegate.channel(_ channel: GroupChannel, pollWasDeleted pollId: Int64)`

### Options

- Create
  - `PollCreateParams.optionTexts`
  - `GroupChannel.addPollOption(pollId: Int64, optionText: String, completionHandler: PollHandler?)`
- Read
  - `PollOption.getPollOption(params: PollOptionRetrievalParams, completionHandler: @escaping PollOptionHandler)`
  - `SendbirdChat.createPollVoterListQuery(params: PollVoterListQueryParams)`
  - `SendbirdChat.createPollVoterListQuery(paramsBuilder: (PollVoterListQueryParams) -> Void)`
  - `GroupChannel.createPollVoterListQuery(pollId: Int64, pollOptionId: Int64, limit: UInt)`
- Update
  - `GroupChannel.updatePollOption(pollId: Int64, pollOptionId: Int64, optionText: String, completionHandler: PollHandler?)`
  - `GroupChannel.votePoll(pollId: Int64, pollOptionIds: [Int64], completionHandler: PollVoteEventHandler)`
- Delete
  - `GroupChannel.deletePollOption(pollId: Int64, pollOptionId: Int64, completionHandler: SBErrorHandler?)`
- Others:
  - `PollOption`
  - `PollStatus`
  - `PollVoteEvent`
  - `PollUpdateEvent`
  - `CollectionEventSource.eventPollUpdated`
  - `CollectionEventSource.eventPollVoted`
  - `CollectionEventSource.eventPollChangeLog`

---

### Scheduled Messages

- Create
  - `GroupChannel.createScheduledUserMessage()`
  - `GroupChannel.createScheduledFileMessage()`
- Read
  - `ScheduledMessageListQuery`
  - `BaseMessage.getScheduledMessage()`
    - `ScheduledMessageRetrievalParams`
- Update
  - `GroupChannel.updateScheduledUserMessage()`
  - `GroupChannel.updateScheduledFileMessage()`
- Delete
  - `GroupChannel.cancelScheduledMessage()`
- Others
  - `ScheduledInfo`
  - `MessageSendingStatus.scheduled`
  - `BaseMessage.scheduledInfo`
  - `SendbirdChat.getTotalScheduledMessageCount()`
    - `TotalScheduledMessageCountParams`

## v4.0.15 (Oct 12, 2022)

- Added public `make(_ json:)` interface
- Added synchronous initialize for SendbirdChat
- Removed unused keys from body of MarkAsDelivered request

## 4.0.14 (Sep 28, 2022)

- Added nicknameStartsWithFilter, nicknameExactMatchFilter feature in GroupChannelListQuery and its params
- Implemented history of channel membership where clients can now track whether users have joined or left the channel (`MemberState.left` for left members of a `GroupChannel`)
- Resolved priority inversion warning
- Fixed a crash when a large file is sent in the FILE message

## 4.0.13 (Sep 16, 2022)

- Fixed crash issue when using `SendbirdChat.add(_:identifier)`

## 4.0.12 (Sep 14, 2022)

- Added metaData related logic for filtering in GroupChannelListQuery.belongsTo
- Renamed methods in `SendbirdChat`
  - `add(_ delegate: ConnectionDelegate, identifier: String)` -> `addConnectionDelegate(_ delegate: ConnectionDelegate, identifier: String)`
  - `add(_ delegate: BaseChannelDelegate, identifier: String)` -> `addChannelDelegate(_ delegate: BaseChannelDelegate, identifier: String)`
  - `add(_ delegate: UserEventDelegate, identifier: String)` -> `addUserEventDelegate(_ delegate: UserEventDelegate, identifier: String)`

## 4.0.11 (Sep 2, 2022)

- Fixed a bug where a dirty flag of a group channel is handled improperly

## 4.0.10 (Aug 31, 2022)

- Added MessageSearchQuery's totalCount and made it public
- Fixed memory problem when continuously sending large files
- Changed the keywords of the classes and functions below from public to open (subclassing)

User, BaseChannel, GroupChannel, OpenChannel, BaseCollection, GroupChannelCollection, BaseMessage, UserMessage, FileMessage, AdminMessage

Note: However, subclassing is not recommended, and please be aware that any issue that arises from subclassing will take substantially longer time to react

## 4.0.9 (Aug 17, 2022)

- Added shouldRemoveOperatorStatus function
- Updated copyMessage function to only duplicate successfully sent message. Copying any non-successful message will now return an invalidParameter error
- Fixed concurrency issues
- Fixed WS connection being lost after switching from wifi to LTE
- Fixed OpenChannel not updating channel’s changed information
- Fixed a copied fileMessage’s image not being shown

## 4.0.8 (Jul 19, 2022)

- Fixed auto-resend issue in offline write

## 4.0.7 (Jul 14, 2022)

- Fixed a bug that serializing pending messages causes a crash on iOS 12 or lower

## 4.0.6 (Jul 13, 2022)

- Fixed a bug that sending a file message doesn’t work on the app extension

## v4.0.5 (Jul 11, 2022)

- Fixed a bug that sending a file message doesn’t work on the app extension
- Fixed a bug that the file URL of the file message is not accessible
- Fixed a bug that the message collection can’t load the previous messages when the network is not connected
- Fixed a bug that the reaction event is not applied to the cached messages
- Fixed a bug in the message search query

## v4.0.4 (Jul 6, 2022)

- Fixed a bug that the message collection can't call the message update event when the reconnection is completed
- Improved stability

## v4.0.3 (Jun 30, 2022)

- Improved stability

## v4.0.2 (Jun 28, 2022)

- Fixed a bug that the message collection returned failed messages across all channels
- Changed the default value of `memberInfoInMessage` to `true`
- Fixed a message search bug
- Improved stability

## v4.0.1 (Jun 23, 2022)

- Fixed a bug that the failed message isn’t removed from the memory cache of the message collection
- Fixed `createBannedUserListQuery` to use the params builder
- Fixed unstable reconnection on the simulator

## v4.0.0 (Jun 14, 2022)

> To see detailed changes for below items, please refer to the [migration guide](https://sendbird.com/docs/chat/v4/ios/getting-started/migration-guide)

### Improvement

- Added mentioned users to pending, and failed messages
- When operatorUserIds = nil, exclude operator_ids field from json request
- Added mentioned message template
- Added id to User, BaseChannel and BaseMessage to conform to Identifiable
- Add MyMemberStateFilter for group channel count and channel query
- Fixed SBDPushTemplate.default and SBDPushTemplate.alternative as public
- Changed User's userId type from optional String to non-optional String
- Changed internal logic of log levels. Now, only logs with equal or higher log level than the specified LogLevel are printed
- Codebase has been re-written from Objective-C to Swift
- Added annotations for renamed methods and
- Changed the type of the value that the `loadNextPage()` of the `MutedUserListQuery` and the `BannedUserListQuery` return through the callbacks to the array of the `RestrictedUser`
- Changed the parameter's type of the `channel(_:userWasMuted:)` and `channel(_:userWasBanned:)` of `BaseChannelDelegate` to the `RestrictedUser`

### Breaking changes

#### General

##### Changed

- Naming of the Product has been changed from `SendBirdSDK` to `SendbirdChatSDK`
- Naming of the main class has been changed from `SBDMain` to `SendbirdChat`
- Naming of public interfaces has been renamed to better match Swift's language style guide
- Deprecated interfaces from v3 has been removed
- Support for SyncManager has been removed.
- Removed the SBD prefix across names for all constants, protocols, classes, enums, and type definitions
- Removed `with` or `by` phrase from parameter names
- Renamed `SBDMain` to `SendbirdChat`
- Renamed `SBDOptions` to `SendbirdChatOptions`
- `SBDChannelDelegate` is separated into `BaseChannelDelegate`, `OpenChannelDelegate`, and `GroupChannelDelegate` protocols
- Conform to either `OpenChannelDelegate` or `GroupChannelDelegate` to receive events about the channels
- Renamed `SBDError` to `SBError`
- Deprecating support for `Mappable` protocol; Please use Swift's Codable instead to serialize/deserialize objects. For Objective-C, it stays the same
- Renamed property name such as coverUrl, channelUrl to coverURL and channelURL (capitalize short name) to follow swift convention

##### Removed

- `SBDConnectionManager`
- `SBDUserListQuery`; Please use specific queries for querying users instead, i.e. `ApplicationUserListQuery` and `BlockedUserListQuery`
- `SBDAuthenticateDelegate`

#### SendbirdChat

##### Changed

- `clearCachedData(completionHandler:)` completion type `Void` to `SBErrorHandler`
- `initWithApplicationId` to `initialize(params:)`
- `getChannelCount` to `getGroupChannelCount`
- `getChannelCountWithMemberStateFilter:` to `getGroupChannelCountWithMemberStateFilter:`.

##### Removed

- `createAllUserListQuery`; Use `createApplicationUserListQuery`
- `createUserListQueryWithUserIds`; Use `createApplicationUserListQuery(params:)`
- `getPendingPushKitToken`; PushKit is not supported anymore
- `registerDevicePushKitToken`; PushKit is not supported anymore
- `unregisterPushKitToken`; PushKit is not supported anymore
- `markAsDeliveredWithChannelUrl`; The feature is supported internally
- `getMyGroupChannelChangeLogs(byToken:customType:includeEmptyChannel:)`; Use `getMyGroupChannelChangeLogs(token:params:completionHandler:)`
- `getMyGroupChannelChangeLogs(byTimestamp:customType:includeEmptyChannel)`; Use `getMyGroupChannelChangeLogs(timestamp:params:completionHandler:)`
- All of `updateCurrentUserInfo` related methods; Use `updateCurrentUserInfo(params:progressHandler:completionHandler:)`

#### SendbirdChatOptions

##### Changed

- `useMemberAsMessageSender` to `useMemberInfoInMessage`

#### BaseChannel

##### Changed

- `coverUrl` to `coverURL`
- `channelUrl` to `channelURL`

##### Removed

- `sendUserMessage(_:data:customType:targetLanguages:completionHandler:)`; Use `sendUserMessage(params:completionHandler:)`
- `updateUserMessage(_:messageText:data:customType:completionHandler:)`; Use `updateUserMessage(params:completionHandler:)`
- `getPreviousAndNextMessages`, `getNextMessages`, `getPreviousMessages`; Use `getMessages(messageId:params:completionHandler:)`
- `getMessageChangeLogs(token:completionHandler:)`, `getMessageChangeLogs(byTimestamp:completionHandler:)`; Use `getMessageChangeLogs(params:completionHandlers:)`

#### GroupChannel

##### Removed

- `sendMarkAsReadEnable`; The feature was deprecated in `v3.0.24`
- `isPushEnabled`; Use `myPushTriggerOption`
- `createChannel(isDistinct:users:coverImage:coverImageName:data:customType:progressHandler:completionHandler:)`; Use `createChannel(params:progressHandler:completionHandler:)`
- `updateChannel(isDistinct:coverImage:coverImageName:data:customType:progressHandler:completionHandler:)`; Use `updateChannel(params:progressHandler:completionHandler:)`
- `getChannelWithoutCache`; The feature was deprecated in `v3.0.116`
- `hideChannel(completionHandler:)`; Use `hide(hidePreviousMessages:allowAutoUnhide:completionHandler:)`
- `getChannelFromCacheWithChannelUrl`; The feature was deprecated in `v3.0.116`
- `getReadReceiptOfMessage`; Use `getUnreadMemberCount(_:)`
- `getLastSeenAtByUser`, `getLastSeenAtByUserIdUse`, `getReadMembersWithMessage`, and `getDeliveryReceipt`; Use `getUndeliveredMemberCount`
- `getTypingMembers`; Use `getTypingUsers`
- `setPushPreference`; Use `setMyPushTriggerOption(_:completionHandler:)`
- `getTotalUnreadMessageCount`; Use `SendbirdChat.getTotalUnreadMessageCount`

#### OpenChannel

##### Removed

- `createChannel(channelUrl:coverImage:coverImageName:data:operatorUserIds:customType:progressHandler:completionHandler:)`; Use `createChannel(params:progressHandler:completionHandler:)`
- `updateChannel(coverImage:coverImageName:data:operatorUserIds:customType:progressHandler:completionHandler:)`; Use `updateChannel(params:progressHandler:completionHandler:)`

#### ChannelDelegate

##### Changed

- `channel(_:didReceive:)` is moved to `BaseChannelDelegate`
- `channel(_:didUpdate:)` is moved to `BaseChannelDelegate`
- `channel(_:didReceiveMention:)` is moved to `BaseChannelDelegate`
- `channel(_:userWasMuted:)` is moved to `BaseChannelDelegate`
- `channel(_:userWasUnmuted:)` is moved to `BaseChannelDelegate`
- `channel(_:userWasBanned:)` is moved to `BaseChannelDelegate`
- `channel(_:userWasUnbanned:)` is moved to `BaseChannelDelegate`
- `channelWasFrozen(_:)` is moved to `BaseChannelDelegate`
- `channelWasUnfrozen(_:)` is moved to `BaseChannelDelegate`
- `channelWasChanged(_:)` is moved to `BaseChannelDelegate`
- `channelWasDeleted(_:channelType:)` is moved to `BaseChannelDelegate`
- `channel(_:messageWasDelegate:)` is moved to `BaseChannelDelegate`
- `channel(_:createdMetaData:)` is moved to `BaseChannelDelegate`
- `channel(_:updatedMetaData:)` is moved to `BaseChannelDelegate`
- `channel(_:deletedMetaDataKeys:)` is moved to `BaseChannelDelegate`
- `channel(_:createdMetaCounters:)` is moved to `BaseChannelDelegate`
- `channel(_:updatedMetaCounters:)` is moved to `BaseChannelDelegate`
- `channel(_:deletedMetaCountersKeys:)` is moved to `BaseChannelDelegate`
- `channel(_:updatedReactions:)` is moved to `BaseChannelDelegate`
- `channelDidUpdateOperators(_:)` is moved to `BaseChannelDelegate`
- `channel(_:didUpdateThreadInfo:)` is moved to `BaseChannelDelegate`
- `channelDidUpdateReadStatus(_:)` is moved to `GroupChannelDelegate`
- `channelDidUpdateDeliveryStatus(_:)` is moved to `GroupChannelDelegate`
- `channelDidUpdateTypingStatus(_:)` is moved to `GroupChannelDelegate`
- `channelDidChangeMemberCount(_:)` is moved to `GroupChannelDelegate`
- `channel(_:didReceiveInvitation:inviter:)` is moved to `GroupChannelDelegate`
- `channel(_:didDeclineInvitation:inviter:)` is moved to `GroupChannelDelegate`
- `channel(_:userDidJoin:)` is moved to `GroupChannelDelegate`
- `channel(_:userDidLeave:)` is moved to `GroupChannelDelegate`
- `channelWasHidden(_:)` is moved to `GroupChannelDelegate`
- `channelDidChangeParticipantCount(_:)` is moved to `OpenChannelDelegate`
- `channel(_:userDidEnter:)` is moved to `OpenChannelDelegate`
- `channel(_:userDidExit:)` is moved to `OpenChannelDelegate`

#### Params

##### Added

- Introduced `InitParams` for `SendbirdChat.initialize(params:)`
- Introduced `UserUpdateParams` for `SendbirdChat.updateCurrentUserInfo(params:)`

##### Changed

- `UserMessageParams` to `UserMessageCreateParams` and `UserMessageUpdateParams`
- `FileMessageParams` to `FileMessageCreateParams` and `FileMessageUpdateParams`
- `GroupChannelParams` to `GroupChannelCreateParams` and `GroupChannelUpdateParams`
  - `strict` to `isStrict`
  - `discoverable` to `isDiscoverable`
- `OpenChannelParams` to `OpenChannelCreateParams` and `OpenChannelUpdateParams`

## v4 Beta Changelog

- Please refer to the [Changelog for v4 beta](https://github.com/sendbird/sendbird-chat-sdk-ios/blob/master/CHANGELOG_V4_BETA.md)

## v3 Changelog

- Please refer to the [Changelog for v3](https://github.com/sendbird/sendbird-ios-framework/blob/master/CHANGELOG.md)
