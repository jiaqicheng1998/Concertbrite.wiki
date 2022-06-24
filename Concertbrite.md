# Home
Concertbrite is a mock app of Eventbrite. In Concertbrite, you can see concert events and register for concerts as a signed-in user.

# Feature list
1. Events (Full CRUD)
* CREATE: Users can post their own concert event.
* READ: When users land on the home page, they see all events available.
* UPDATE: Users can update their own concert event.
* DELETE: Users can delete their own concert event.

2. Registration
* CREATE: Users can register for a concert they want to go to.
* READ: Users can see all concerts they signed up for.
* UPDATE: Users can update the registration information (contact info/need a parking space or not).
* DELETE: Users can cancel their registration if they don't want to go. 

# Database
![image](https://user-images.githubusercontent.com/65794980/175666604-e7f77700-5eca-45bd-9296-8acf732a1f20.png)

# State Shape
store = {
    session: {},
    events: {
        eventId: {
                eventData,
                user: (userData of host)
            }
        }
    registerations: {
        registerationId: {
            ticketData,
            user: {userData of who registered},
            event: {eventData for this event}
        },
    }
}


