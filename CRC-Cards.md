# Event (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Store event metadata (name, description, category, guidelines, timing) | User |
| Track lists (waitlist, cancelled, final, comments) | Comment |
| Store location, capacity, registration limits, privacy flags | EventViewModel |
| Link organizer and image IDs | Image |

# User (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Store user identity, device ID, and profile info | UserViewModel |
| Represent roles (Entrant, Organizer, Admin) | Event |
| Provide notification preference for entrants | Notification |

# Comment (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Store comment ID, sender, message, and timestamp | User |
| Provide sender display name | CommentViewModel |

# Image (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Store image ID and Base64 image data | ImageViewModel |
| Serve as event image payload | Event |

# Notification (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Store message/title and audience flags | Event |
| Link to event ID | NotificationViewModel |

# ExternalUser (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Provide lightweight user profile for lists | User |
| Expose role flags for UI filtering | ProfileAdapter |

# ExternalNotification (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Provide lightweight notification for history lists | NotificationViewModel |

# ExternalUndismissedNotification (model)

| Responsibility | Collaborators |
| :-- | :-- |
| Provide notification payload for the home feed | NotificationViewModel |
| Track kind and lottery selection status | InviteViewModel |

---

# UserViewModel (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Create, fetch, update, and delete users via cloud functions | User |
| Fetch external user lists for admin and invites | ExternalUser |

# EventViewModel (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Create, fetch, update, and delete events via cloud functions | Event |
| Manage waitlist/selection/final/cancelled lists | ExternalUser |
| Join/leave events and handle lottery actions | InviteViewModel |

# CommentViewModel (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Create, fetch, and delete comments via cloud functions | Comment |
| Provide event comment lists | Event |

# ImageViewModel (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Create, fetch, and delete images via cloud functions | Image |
| Supply images for event cards/details | Event |

# NotificationViewModel (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Create and send notifications for events | Notification |
| Fetch notification history and undismissed notifications | ExternalNotification |
| Dismiss notifications in the home feed | ExternalUndismissedNotification |

# InviteViewModel (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Accept/reject lottery invitations | Event |
| Accept/reject co-organizer invites | User |

# SessionStore (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Persist current session user/device IDs | UserViewModel |
| Expose role mask for UI gating | User |

# FragmentInfoStore (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Provide title/subtitle/icon metadata for screens | Fragments |

# LoaderState (view-model)

| Responsibility | Collaborators |
| :-- | :-- |
| Track active async tasks for loading UI | Fragments |

---

# RegisterFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Collect registration details | UserViewModel |
| Create user account and start session | SessionStore |

# AccountFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display current user profile details | UserViewModel |
| Navigate to account editing | AdminAccountEditFragment |

# AdminAccountEditFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Edit user profile fields | UserViewModel |
| Save updated profile data | SessionStore |

# AdminPanelFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Present admin navigation actions | FragmentInfoStore |

# AdminProfileBrowserFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display all user profiles | UserViewModel |
| Support profile list browsing | ProfileAdapter |

# AdminEventBrowserFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display all events for admins | EventViewModel |
| Render event cards | EventCardAdapter |

# AdminImageBrowserFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display all uploaded images | ImageViewModel |
| Render image cards | ImageCardAdapter |

# AdminNotificationHistoryFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display notification history | NotificationViewModel |
| Render notification list | NotificationAdapter |

# EntrantEventBrowserFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display available events for entrants | EventViewModel |
| Render event cards | EventCardAdapter |

# EntrantEventListFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display events the entrant is in | EventViewModel |
| Render event cards | EventCardAdapter |

# EntrantEventHistoryFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display entrant event history | EventViewModel |
| Render event cards | EventCardAdapter |

# EventCreateEditorFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Create or edit event details | EventViewModel |
| Upload/select event image | ImageViewModel |

# EventDashboardFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display organizer-owned events | EventViewModel |
| Render event cards | EventCardAdapter |

# EventDetailsFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display event details and image | EventViewModel |
| Join/leave waitlist and location checks | SessionStore |
| Display and manage comments | CommentViewModel |
| Render comment list | CommentAdapter |

# EventFilterFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Configure event list filters/sorting | EventViewModel |

# EventInviteFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Invite users to private events | EventViewModel |
| Browse user list for invites | UserViewModel |
| Render invite profiles | ProfileAdapter |

# InviteCoOrganizerFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Invite or manage co-organizers | EventViewModel |
| Browse user list for invites | UserViewModel |
| Render invite profiles | ProfileAdapter |

# EventManagerFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Present organizer event management actions | EventViewModel |

# EventNotificationEditorFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Compose event notifications | NotificationViewModel |
| Select recipient groups | EventViewModel |

# EventQRCodeFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display and share event QR code | EventViewModel |

# ShowQRFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display user QR code | SessionStore |

# EventWaitingListFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display event waitlist/selected/final/cancelled/rejected lists | EventViewModel |
| Export lists to CSV | CsvExporter |
| Render user list | ProfileAdapter |

# EventWaitingListMapFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display waitlist entrants on a map | EventViewModel |
| Use geolocation markers | GeocoderUtil |

# HomeFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display undismissed notifications | NotificationViewModel |
| Accept/reject invites from notifications | InviteViewModel |
| Render notification feed | UndismissedNotificationAdapter |

# InformationFragment (view)

| Responsibility | Collaborators |
| :-- | :-- |
| Display app help/info content | FragmentInfoStore |

---

# EventCardItem (adapter model)

| Responsibility | Collaborators |
| :-- | :-- |
| Hold event card display data (title, time, location, image) | EventCardAdapter |

# EventCardAdapter (adapter)

| Responsibility | Collaborators |
| :-- | :-- |
| Render event list cards | EventCardItem |
| Handle card click callbacks | Fragments |

# CommentAdapter (adapter)

| Responsibility | Collaborators |
| :-- | :-- |
| Render comment list rows | Comment |
| Provide list for EventDetailsFragment | EventDetailsFragment |

# ImageCardAdapter (adapter)

| Responsibility | Collaborators |
| :-- | :-- |
| Render image cards | Image |
| Provide list for AdminImageBrowserFragment | AdminImageBrowserFragment |

# NotificationAdapter (adapter)

| Responsibility | Collaborators |
| :-- | :-- |
| Render notification history | ExternalNotification |
| Provide list for AdminNotificationHistoryFragment | AdminNotificationHistoryFragment |

# UndismissedNotificationAdapter (adapter)

| Responsibility | Collaborators |
| :-- | :-- |
| Render undismissed notifications | ExternalUndismissedNotification |
| Provide list for HomeFragment | HomeFragment |

# ProfileAdapter (adapter)

| Responsibility | Collaborators |
| :-- | :-- |
| Render ExternalUser profile rows | ExternalUser |
| Provide list for profile/ invite views | AdminProfileBrowserFragment |

# WaitingListViewHolder (adapter)

| Responsibility | Collaborators |
| :-- | :-- |
| Render waitlist entry rows | ExternalUser |
| Provide row binding for ProfileAdapter | EventWaitingListFragment |
