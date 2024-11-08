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

##LoginActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Handle user authenticating.                       | userProfileActivity                |
| - Start sessions and handle unsuccessful attempts..                      |         UserProfileSettingsActivity                            |
| - Integrate with Firebase authentication..                   |     SignupActivity                                |

##SignupActivity
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Handle user authenticating.                       | userProfileActivity                |
| - Start sessions and handle unsuccessful attempts..                      |         UserProfileSettingsActivity                            |
| - Integrate with Firebase authentication..                   |     SignupActivity                                |


# CRC Cards

### ImageUploader
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Remove and add images by request of the administrator.         | Organizer                           |
| - Update the event images.                                       | Administrator                       |
| - Make sure that the images are with their proper event.         | Event                               |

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
| - Will create new events                                         |                                     |
| - Will generate a new QR code                                    |                                     |
| - will switch geolocation 
| - name and time of the event                                     |                                     |

##OngoingEventsActivity
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - can see the details of past events                             | EventAdapter                        |
| - can see total no. the ongoing items                            | OrganizerDashboardActivity          |
| - search bar to go to that event                                 |                                     |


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


##Event
|**Responsibilities**                                              | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - get the events                                                 |                                     | 
| - set the events date and time 
| - set the event description                                      |                      
| - sets the event price snd capacity
| - gets and set the event date and time 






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
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Remove inappropriate images or profile picture.                | Organizer                           |
| - Check images, events, and profiles.                            | Event                               |
| - Monitor every user activity.                                   | Entrant                             |
| - Keep all the app policies intact.                              | ImageUploader                       |
|                                                                  | QR Code Scanner                     |

### Entrant
| **Responsibilities**                                             | **Collaborators**                   |
|------------------------------------------------------------------|-------------------------------------|
| - Manage Personal Information: Enter and update personal info 
 (name, email, phone number) for event participation.              | Event                               |
| - Waiting List Interaction: Join or leave the waiting list for  
 specific events.                                                  | Lottery System                      |
| - Accept and decline events.                                     | Notification                        |
| - Profile Customization: Upload or remove profile picture for personalization; 
 deterministic generation if none is uploaded.                     | Profile                             |
| - Receive notifications on selection and Opt out of notifications from 
 organizers or admins.                                             | Notification
| - Event Registration via QR Code: Scan QR codes to view event 
  details or join the waiting list directly.                       | QR Code Scanner                     |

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






