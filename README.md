graph TD

subgraph Passenger
    UC1[Register]
    UC2[Login]
    UC3[Search Buses]
    UC4[View Bus Details]
    UC5[View Seat Map]
    UC6[Book Ticket]
    UC7[Download Ticket]
    UC8[Cancel Booking]
end

subgraph Admin
    A1[Login as Admin]
    A2[Manage Buses]
    A3[Manage Routes]
    A4[Manage Schedules]
    A5[View Bookings]
end

PassengerActor((Passenger))
AdminActor((Admin))

PassengerActor --> UC1
PassengerActor --> UC2
PassengerActor --> UC3
PassengerActor --> UC4
PassengerActor --> UC5
PassengerActor --> UC6
PassengerActor --> UC7
PassengerActor --> UC8

AdminActor --> A1
AdminActor --> A2
AdminActor --> A3
AdminActor --> A4
AdminActor --> A5

UC6 -->|includes| UC5
UC6 -->|includes| UC4
