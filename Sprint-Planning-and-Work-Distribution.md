# 4th March Team Meeting in Lab (10-15 minutes)
- No distribution of work done
- Talk about project requirements needed.
- Address TA feedback for Project Part 2.
- Task Distribution(Self claimed):
  - Divy and Talyn (Work with firebase cloud functions)
  - Divy (Work on all UI screens and base fragment designs except for home fragment and information fragment)


# 11th March Team Meeting in Lab (20-25 minutes)
- Shared progress with TA.
- Quick showcase of what all we had done
- Task Distribution(Self claimed):
  - Divy, Jed and Talyn (Continue work with firebase cloud functions)
  - Divy (Create, Update, Delete user account and Authentication), (Join/Leave Waitlist), (Create/Update Event), (Worked with Talyn on Display Events in Event Dashboard, Event list, Event History, Admin Event Browser), (Event Details Screen which displays poster, waitlist count, registration start time, location and organizer name) [Most of them finished before Team Meeting]
  - Divy (Image upload/update/remove option when creating events)

# Work Distribution
- Talyn
  - Create events fetching function
  - Improve github actions workflows
  - Refactor entire navigation system
  - Create QR scanner & display
  - Review PRs

- Divy:
  - Continue work on some firebase cloud functions with Talyn 
  - Made getWaitlist, getOrganizerName, updateEvent, getWaitlist, joinWaitlist, leaveWaitlist and many other functions.
  - Create, Update, Delete user account and Authentication
  - Join/Leave Waitlist
  - Create/Update Event
  - Create EventViewModel and functions which call firebase functions.
  - Completed java docs for classes which did not have any.
  - Reviewed PRs
  - Worked with Talyn on Display Events in Event Dashboard Event list, Event History, Admin Event Browser 
  - Event Details Screen which displays poster, waitlist count, registration start time, location and organizer name
  - Image upload/update/remove option when creating events

- Jed
  - Create model classes
  - Create UserViewModel and functions
  - Write documentation
  - Start notification-related cloud functions
  - Review PRs

- Shangzhi
  - Create and update UML diagrams

- Komal
  - Create Information UI
  - Work on fragments java code
  - Write UI test/UI Testing for Smart Burger Menu 

- Jaiden
  - Create getAllUsers server function
  - Create admin image browser
  - Give admins the ability to remove images from other's events
  - Create admin profile browser
    - Made each organizer profile take you to the notification history page
    - Working on making the notification history fragment fetch the history for the correct user
  - Gave admins the ability to delete user's profiles
  - Helped with UI and navigation in other fragments as well, and with the event details page functionality

# 18th March Team Meeting in Lab
 
## Current Status
 
### Completed
- Nav graph
- Register screen
- Home screen
- Account page (updates properly)
- Organizer events dashboard
- Create new event (saves correctly)
- Management page / events list
- QR code scan
- Filtering (works, server-side good)
- Browse events
- Browse user profiles
- Notification history (placeholder)
- Profile deletion
- Image upload and deletion
 
### In Progress / Issues
- Notification system — to be finished in Part 4
- Joining event not updating correctly
- Pull request for browse events pending
- US 3.9.1 and 3.10.1 already implemented in app
- Keyword search: implemented server-side, client-side still needs to be done
 
## Instructor Feedback
- Feedback will be given in ~1 week
- Team mark sent first, then updated with individual contribution marks
- Proud of team for using server-side functions
- 2 weeks to finish Part 4
- Frequently push code to GitHub
- Split work by individual tasks rather than user stories
- GitHub Projects page is public
 
## New / Updated Requirements
- **New user story:** Co-organizer delete event — should have similar permissions as organizer
- Entrant → organizer check: handled server-side (returns error if user is not an organizer)
- Event details page needs a second argument to indicate the reason the user is there, then show the correct button based on that
- Admins should be able to enable/disable all roles for a user via a settings cog
- If finished early, add a wow-factor
 
## Notifications (Jed + Talyn)
- Research Firebase Cloud Messaging (FCM)
- Look at FCM API and documentation
- Flow: app sends token to server → server sends notification to device
- Need to understand how FCM works end-to-end
- Small subset PR: cloud function to add FCM tokens to user document
 
## Work Split
 
| Member   | Task |
|----------|------|
| Jaiden   | Admin stuff; create util function that converts user document to external user (uuid, name, is entrant, is organizer, is admin) |
| Divy     | Filter updates; update private event |
| Talyn    | Loading page |
| Komal    | Comment UI fragments; comment model class (message, sender ID, timestamp); delete button per comment (admins, entrants, organizers); UI testing; add CRC to wiki for comments class |
| Jed      | Notification system research; FCM token cloud function PR |
| Shangzhi | Geolocation research; waitlist map; look at APIs and systems needed |

# Final Sprint Team Meeting
 
## Demo & Submission
- Final demo during lab time — professors will be present
- **Due: April 6**
- Format: 1 min setup / 5 min demo / 1 min takedown
- Demo tone: treat it like a sales pitch — show off features and polish
- Simple questions may be asked after
- Test device compatibility with the projector beforehand
 
## Deliverables
- [ ] Finish UI tests
- [ ] Finish unit tests
- [ ] Update UML diagrams
- [ ] Update wikis
- [ ] Review and address feedback
 
## Goals
- Aim to complete all required work before the next lab (last lab before demo)
- Extra features/polish can be added once core deliverables are done