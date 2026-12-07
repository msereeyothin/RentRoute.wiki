## RentRoute Data Model Overview

RentRoute uses MongoDB with Mongoose discriminators for user specialization, three core domain models, and three association models.

```mermaid
classDiagram
    class User {
        +ObjectId _id
        +String username
        -String passwordHash
        -String email
        -String phone
        +String role
        +String displayName
        +String bio
        +Date createdAt
    }

    class Renter {
        -Number budget
        -Date moveInDate
    }

    class Landlord {
        +String companyName
        +String officePhone
        +String licenseNumber
    }

    class Building {
        +ObjectId _id
        +String placeId
        +String name
        +String address
        +Number lat
        +Number lon
        +ObjectId landlord
        +String[] amenities
        +String transitNotes
    }

    class Destination {
        +ObjectId _id
        +ObjectId renter
        +String name
        +String address
        +Number lat
        +Number lon
        +Number tripsPerWeek
        +String mode
    }

    class UnitListing {
        +ObjectId _id
        +ObjectId building
        +ObjectId landlord
        +String unitNumber
        +Number bedrooms
        +Number bathrooms
        +Date availableDate
        +String status
        +Date createdAt
    }

    class SavedBuilding {
        +ObjectId _id
        +ObjectId renter
        +ObjectId building
        +Date createdAt
    }

    class CommuteCache {
        +ObjectId _id
        +ObjectId building
        +ObjectId destination
        +String mode
        +Number minutes
        +Date computedAt
    }

    class TourRequest {
        +ObjectId _id
        +ObjectId renter
        +ObjectId landlord
        +ObjectId building
        +ObjectId unit
        +Date preferredDate
        +String message
        +String status
        +String responseNote
        +Date createdAt
    }

    User <|-- Renter : discriminator
    User <|-- Landlord : discriminator

    Renter "1" --> "*" Destination : owns
    Landlord "0..1" <-- "*" Building : claims
    Building "1" --> "*" UnitListing : has
    Landlord "1" --> "*" UnitListing : manages

    Renter "1" --> "*" SavedBuilding : bookmarks
    Building "1" --> "*" SavedBuilding : savedBy

    Building "1" --> "*" CommuteCache : origin
    Destination "1" --> "*" CommuteCache : target

    Renter "1" --> "*" TourRequest : requests
    Landlord "1" --> "*" TourRequest : receives
    Building "1" --> "*" TourRequest : forBuilding
    UnitListing "0..1" <-- "*" TourRequest : forUnit
```