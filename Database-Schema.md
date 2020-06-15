# Model List:
***
* User
* Campsite
* Reservation
* Review

***
### Users Table
|    column            |    type       |    max length    |    default    |      constraints    |
|----------------------|---------------|------------------|---------------|:-------------------:|
|    firstName         |    varchar    |        50        |       no      |    not null         |
|    lastName          |    varchar    |        50        |       no      |    not null         |
|    email             |    varchar    |        50        |       no      |    not null, unique |
|    hashedPassword    |    bytea      |                  |       no      |    not null         |
|    zipcode           |    integer    |                  |       no      |    not null         |

### Campsites Table
|    column           |    type       |    max length    |    default    |                constraints              |
|---------------------|---------------|------------------|---------------|:---------------------------------------:|
|    campName         |    varchar    |        50        |       no      |                not null                 |
|    campSummary      |    varchar    |        50        |       no      |                not null                 |
|    campDescription  |    text       |                  |       no      |                not null                 |
|    host             |    varchar    |        50        |       no      |                not null                 |
|    price            |    integer    |                  |       no      |                not null                 |
|    location         |    varchar    |        50        |       no      |                not null                 |
|    latitude         | numeric(8,6)  |                  |       no      |                not null                 |
|    longitude        | numeric(10,6) |                  |       no      |                not null                 |
|    campType         |    varchar    |       100        |       no      |                not null                 |
|    numSites         |    integer    |                  |       no      |                not null                 |
|    maxCapacity      |    integer    |                  |       no      |                not null                 |
|    campfire         |    boolean    |                  |       no      |                not null                 |
|    toilet           |    boolean    |                  |       no      |                not null                 |
|    pet              |    boolean    |                  |       no      |                not null                 |
|    water            |    boolean    |                  |       no      |                not null                 |
|    shower           |    boolean    |                  |       no      |                not null                 |
|    picnic           |    boolean    |                  |       no      |                not null                 |
|    kitchen          |    boolean    |                  |       no      |                not null                 |
|    trash            |    boolean    |                  |       no      |                not null                 |
|    wifi             |    boolean    |                  |       no      |                not null                 |
|    biking           |    boolean    |                  |       no      |                not null                 |
|    climbing         |    boolean    |                  |       no      |                not null                 |
|    fishing          |    boolean    |                  |       no      |                not null                 |
|    hiking           |    boolean    |                  |       no      |                not null                 |
|    offRading        |    boolean    |                  |       no      |                not null                 |
|    swimming         |    boolean    |                  |       no      |                not null                 |
|    wildlife         |    boolean    |                  |       no      |                not null                 |

### Reservations Table
| column       | type       | max length | default | constraints                           |
|--------------|------------|------------|---------|:-------------------------------------:|
| user_id      | integer    |            | no      | not null, references:(Users.id)       |
| campsite_id  | integer    |            | no      | not null, references:(Campsites.id)   |
| start_date   | timestampz |            | no      | not null                              |
| end_date     | timestampz |            | no      | not null                              |
| totalCost    | integer    |            | no      | not null                              |

### Reviews Table
|    column               |    type           |    max length    |    default    |     constraints                     |
|-------------------------|-------------------|------------------|---------------|:-----------------------------------:|
|    user_id              |    integer        |                  |       no      | not null, references:(Users.id)     |
|    campsite_id          |    integer        |                  |       no      | not null, references:(Campsites.id) |
|    title                |    varchar        |       255        |       no      |      not null                       |
|    body                 |    varchar        |       255        |       no      |      not null                       |