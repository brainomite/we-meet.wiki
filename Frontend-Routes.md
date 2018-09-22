## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash` if signed **out**
  + `Find` if signed **in**
+ `/login`
  + `SessionForm`
+ `/register`
  + `SignUpForm`
+ `/welcome`
  + `AvatarForm`
+ `/create`
  + `GroupCreateForm`
+ `/:groupId/`
  + `GroupShow`
    + `EventIndexItem`
      + `DateTag`
    + `GroupShowEventItem`
      + `DateTag`
+ `/:groupId/events`
  + `EventHeader`
  + `EventIndex`
    + `EventIndexItem`
      + `DateTag`
+ `/:groupId/events/calendar`
  + `EventHeader`
  + `CalendarHeader`
    + `EventCalendar`
      + `EventCalendarItem`
        + `EventCalendarEvent`
+ `/:groupId/events/:eventId`
  + `Event`
    + `MemberList`
      + `MemberListItem`
+ `/:groupId/schedule`
  + `EventScheduleForm`
+ `/find`
  + `SearchEventIndex`
    + `SearchEventIndexItem`
