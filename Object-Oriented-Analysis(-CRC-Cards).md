# PDF file for CRC cards
[CRC cards](https://github.com/user-attachments/files/17374817/CRC-PageMain.drawio.pdf)

# CRC Cards

### ImageUploader
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Remove and add images by request of the administrator.         | Organizer                           |
| - Update the event images.                                       | Administrator                       |
| - Make sure that the images are with their proper event.         | Event                               |


### Entrant

### Entrant

##DashboardActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Provides access to Entrant-specific features (e.g., waiting list, profile, notifications)                | WaitingListActivity|
| - Allows navigation to Event List, Profile Edit, and Notifications sections.                  |         EventListActivity, EditProfileActivity|
| - Handles Logout                  |     SignupActivity                                |

##LoginActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Handle user authenticating.                       | Firebase|
| - Redirects to entrant or organizer dashboard                     |         DashboardActivity, OrganizerDashboardActivity                           |

##EventListActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Shows a list of available events for entrants to see                | EventAdapter|
| - Allows Entrants to search or filter for events                  |         EventListActivity, EditProfileActivity|
| - Navigation to event details                 |     EventDetailsActivity|


##WaitingListActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Allows entrant to join the waiting list for an event.                | Firebase|
| - Allows Entrants to search or filter for events                  |         WaitingListAdapter|


##QRCodeActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Generates and displays QR code for event entry.            | QRCodeWriter|
| - Verifies QR code authenticity for event participation and saves.                  |         Firebase|


##Logout
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Redirects to login screen            | LoginActivity|


## EntrantEventWaitingDetails
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Display event details (name, date, capacity, price, description, geolocation). | Event                          |
| - Provide an option to leave the event waiting list.                                      | Firebase                      |
| - Fetch waiting list details from Firebase.         | Entrant:                              |



## Entrant_qr_code_activity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Display event details using a QR code.         | Event                           |
| - Allow users to register via QR code scanning.                                       | Firebase                       |
| - Ensure geolocation compliance when registering through QR codes.         | Entrant                               |


## EntrantUserWaitingListActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Fetch and display all waiting list events that the user is part of.         | Organizer                           |
| - Provide navigation to individual event waiting details.                                      | Administrator                       |
| - Handle user interactions with waiting lists dynamically.         | Event                               |



## NotificationDetailsActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Display notification details(e.g., message, status, event name).         | Firebase                          |
| - Allow users to accept or reject lottery invitations.                                       | Entrant                       |
| - Handle retry functionality for non-selected users.         | Event                               |
| - Delete processed notifications         


### Organizer

##OrganizerDashboardActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Will create new events and execute them.                       | ongoingEventActivity                |
| - Will generate the QR code for the events.                      |                                     |
| - Create and upload new posters for the event.                   |                                     |
| - can view the ongoing events and the past events.               | EventManagementActivity             | 



##CreateEventActivity
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Will create new events                                         | OrganizerDashboardActivity          |
| - Will generate a new QR code                                    | QrCodeScanner                       |
| - will switch geolocation 
| - name and time of the event                                     |                                     |

##OngoingEventsActivity
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - can see the details of past events                             | EventAdapter                        |
| - can see total no. the ongoing items                            | OrganizerDashboardActivity          |
| - search bar to go to that event                                 |  EventsActivity                     |
| - Navigate to detailed information about a specific event        |                                     |


##ManageFacilityActivity
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - switches geolocation                                           |                                     |
| - connects to firebase                                           |                                     |
|                                                                  |                                     |


##EventDetailsActivity
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - switches geolocation                                           |  event                              |
| - has an image for the event                                     |  QRcodeScanner                      |
| - update the max waiting list                                    |  EventManagementActivity            |
| - fetch the event details                                        |                                     |

##RunLotteryActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Fetch event details from Firestore                             | NotificationData                    |
| - Run the lottery and select participants randomly.              |                                     |
| - Display and update participants dynamically.                   |                                     |
| - Draw replacements for declined participants.                   | Firebase                            | 



##Event
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - get the events                                                 | qr code scanner                     | 
| - set the events date and time                                   | EventDetailsActivity.               |
| - set the event description                                      | EventManagementActivity             |                     
| - sets the event price snd capacity
| - gets and set the event date and time                           | WaitingListActivity                 |

##EventImageUploadActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Retrieve and display the current user’s profile image.         | Firebase                            |
| - Allow users to select an image from the device.                |                                     |
| - Allow users to remove their profile image from both Firebase 
|Storage and Firestore..                                           |                                     |
| - Initialize UI components and manage user interactions.         | EventManagementActivity             | 


##NotificationDetailsActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - show the message and status of the notification.               | Firestore                           |
| -Handle Accept, Reject, Try Again, and Cancel                    |  RunLotteryActivity                 |
| actions based on the notification’s status.                      | EventDetailsActivity                |
| - Remove notifications from the user’s Firestore notifications   |  AdminEventDetailsActivity          |
| subcollection upon action completion.                            |  AdminFacilityDetailsActivity       |
|                                                                  |  OngoingEventsActivity              |           





##PastEventsActivity
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
|helps me look at the past events                                  |                                     |



  
### Profile
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Store and manage user information (name, email, picture, preferences). | Entrant                     |
| - Authenticate user.                                             | Notification                        |
| - Edit user profile (delete option, inappropriate images).       | Event                               |
| - Personal user settings management.                             | Firebase                            |
| - adds password to the for the login                             |  Administrator                      |

### Administrator

## AdminUserDetailsActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Remove inappropriate images or profile picture.                |   User                              |
| - Check images, events, and profiles.                            |                                     |
| - Monitor every user activity.                                   |                                     |
| - Keep all the app policies intact.                              |                                     | 
|                                                                  |                                     |

## AdminEventDetailsActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Display details of a selected event (name, date, capacity,     |                                     |
| price, description                                               |   RunLotteryActivity                |
| - Provide an option to delete the event                          |   MainActivity                      |
| - Retrieve event details via Intent                              |   eventImageUploadActivity          |
| -  Show a confirmation dialog for deleting an event              |                                     | 
| - Show feedback to the admin using Toast messages.               |                                     |


## AdminProfileManagementActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Updates the UI dynamically as data is retrieved                |                                     |
|                                                                  |   AdminUserAdapter                  |
| - Converts Firestore documents into User objects for display.    |   Firebase                          |
| - Displays error messages to the user in case of 
| Firestore query failures.                                        |    AdminUserDetailsActivity         |
| -                                                                |                                     | 
| -                                                                |                                     |


## AdminFacilityDetailsActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Display facility details                                       |                                     |
|                                                                  |   AdminUserDetailsActivity          |
| - Handle facility deletion                                       |   MainActivity                      |
| - Navigate back                                                  |   AdminDashboardActivity            |
| - Error handling                                                 |                                     | 
| -                                                                |                                     |




## AdminProfileManagement
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - load user                                                      |   User                              |
| - saves user to the firestore                                    |   appcompatActivity                 |
| -                                                                | AdminUserAdapter                    |



### Notification
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Manage all types of notifications (SMS).                       | Entrant                             |
| - Send and receive notifications.                                | WaitingListActivity                 |
| - Manage user notification preferences.                          | EventDetailsActivity                |
| - sends notification to the waiting list entrants                | Firebase                            |
|                                                                  | NotificationsActivity               |

### Firebase
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Store and manage data (event info, details, pictures).         | NotificationActivity                |
| - Manage authentication process and authorization for events.    | EventsListActivity                  |
| - Provide live updates.                                          | EditProfile                         |
| - Sync data across devices (live updates).                       | EventDetailsActivity                |
| - Manage database usage for different app processes (entrant info, event info). |                      |
| - stores location information and the notification messages.     | WaitingListActivity                 |
| -                                                                | LoginActivity                       |
| -                                                                | OngoingEventsActivity

### Event
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Keeping a track of event details (time, date, location, event description).| Waiting List            |
| - Keeping a track of space available and the waitlist.           | QR Code                             |
| - Provides entrants the details of the lottery to get a chance for attending the event. | Notification                        |
|                                                                  | Lottery System                      |
|                                                                  | Firebase                            |
|                                                                  | Entrant                             |

### Lottery

| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Selecting entrants randomly from the waiting list.             | Event                               |
| - Notifying selected entrants.                                   | Waiting List                        |
| - Handles participants' ability to accept and reject an invitation. | Notification                     |
|                                                                  | Firebase                            |
|                                                                  | Entrant                             |

### WaitingList
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Keeps track of entrants interested in the event.               | EventDetailsActivity                |
| - Tracks the available space left at an event.                   | Entrant                             |
| - updates the waiting list in the database                       | Lottery System                      |
|                                                                  | NotificationActivity                |
|                                                                  | QR Code                             |
| -                                                                | firebase                            |

### QRcode
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Adds interested entrants to the waiting list.                  | Waiting List                        |
| - Provides people with the event description and details.        | Entrant                             |
| - Generates the QR code for an event.                            | Organizer                           |
|                                                                  | Firebase                            |
|                                                                  | Event                               |


### User
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Store and manage user information (e.g., email, username, password, role). | Profile, Firebase                  |
| - Authenticate user credentials for login and access control.    | LoginActivity, Firebase             |
| - Manage user-specific settings and preferences.                 | SettingsActivity, Profile           |
| - Track user activities and manage profile edits.                | ProfileEditingActivity, DashboardActivity |
| - Manage permissions and roles for access to different app features. | OrganizerDashboardActivity, AdminUserDetailsActivity |




