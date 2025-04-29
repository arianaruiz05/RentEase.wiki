# Purpose: 
The Firestore database is designed to support the RentEase platform, enabling core features such as user profiles, roommate preferences, housing listings, in-app messaging, and user behavior tracking. It stores structured, real-time data for tenant-landlord matching, secure messaging, and personalized search experiences.
# Database Diagram. 
users
 ├── roommatePref
 ├── search_to_contact

properties
 ├── properties_amenaties

surveyResponses

chats

chat_messages
# Collections and Documents. 
1. users

Stores user profiles.
Contains subcollections:
roommatePref: Roommate preference settings.
search_to_contact: Behavioral metrics for searches and contacts.
2. properties

Stores rental property listings.
Subcollection:
properties_amenaties: Boolean flags for available amenities.
3. surveyResponses

Stores results from in-app surveys or onboarding questionnaires.
4. chats

Stores metadata for chat sessions between users (e.g., last message, participants).
5. chat_messages

Stores actual message data exchanged between users.
# Fields and Data Types. 
Users:
| Field Name       | Data Type    |
|------------------|--------------|
| email            | String       |
| display_name     | String       |
| photo_url        | Image Path   |
| uid              | String       |
| created_time     | DateTime     |
| phone_number     | String       |
| isStudent        | Boolean      |
| age              | Integer      |
| hometown         | String       |
| bio              | String       |
| major            | String       |
| year_at_college  | String       |
| social_media     | String       |
Subcollection roommatePref:
| Field Name        | Data Type |
|-------------------|-----------|
| allergies         | String    |
| goToBed           | String    |
| pets              | String    |
| quietOrSocial     | String    |
| quietSpace        | String    |
| shareOrSeparate   | String    |
| wakeUp            | String    |
Subcollection search_to_contact:
| Field Name     | Data Type |
|----------------|-----------|
| search_count   | Integer   |
| contact_count  | Integer   |
properties:
| Field Name         | Data Type                        |
|--------------------|----------------------------------|
| address            | String                           |
| photos             | Image Path                       |
| bedrooms           | Integer                          |
| bathrooms          | Double                           |
| squareFootage      | Integer                          |
| propertyDetails    | String                           |
| securityDeposits   | Double                           |
| monthlyPrice       | Double                           |
| amenaties          | Doc Reference (properties_amenaties) |
| available          | Boolean                          |
| propertyid         | String                           |
| NumBeds            | String                           |
| NumBath            | String                           |
Subcollection property_amentities:
| Field Name       | Data Type |
|------------------|-----------|
| airConditioning  | Boolean   |
| Heating          | Boolean   |
| washerDryer      | Boolean   |
| parking          | Boolean   |
| pool             | Boolean   |
| furnished        | Boolean   |
| dishWasher       | Boolean   |
| gym              | Boolean   |
| petsAllowed      | Boolean   |
| balcony          | Boolean   |
surveyResponse:
| Field Name     | Data Type  |
|----------------|------------|
| rating         | Integer    |
| timeSubmitted  | DateTime   |
| userID         | String     |
| email          | String     |
| display_name   | String     |
| photo_url      | Image Path |
| uid            | String     |
| created_time   | DateTime   |
| phone_number   | String     |
chats:
| Field Name          | Data Type             |
|---------------------|-----------------------|
| user                | Doc Reference (users) |
| user_a              | Doc Reference (users) |
| user_b              | Doc Reference (users) |
| last_message        | String                |
| last_message_time   | DateTime              |
| image               | Image Path            |
| message_seen        | Boolean               |
| email               | String                |
| display_name        | String                |
| photo_url           | Image Path            |
| uid                 | String                |
| created_time        | DateTime              |
| phone_number        | String                |
chats_message:
| Field Name     | Data Type             |
|----------------|-----------------------|
| user           | Doc Reference (users) |
| chat_user      | Doc Reference (chats) |
| text           | String                |
| timestamp      | DateTime              |
| image          | Image Path            |
| email          | String                |
| display_name   | String                |
| photo_url      | Image Path            |
| uid            | String                |
| created_time   | DateTime              |
| phone_number   | String                |
# JSON Schema. 
305Soft standard JSON schema