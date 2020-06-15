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

### Transactions Table
| column    | type    | max length | default | constraints                           |
|-----------|---------|------------|---------|---------------------------------------|
| companyId | integer |            | no      | not null, references:(companies.id) |
| shares    | integer |            | no      | not null                              |
| price     | numeric |            | no      | not null                              |
| buySell   | boolean |            | no      | not null                              |

### Companies Table
|    column               |    type           |    max length    |    default    |     constraints    |
|-------------------------|-------------------|------------------|---------------|:------------------:|
|    name                 |    varchar        | 50               |       no      |      not null      |
|    symbol               |    varchar        | 5                |       no      |      not null      |
|    description          |    text           |                  |       no      |      not null      |
|    ceo                  |    varchar        | 50               |       no      |      not null      |
|    employees            |    integer        |                  |       no      |      not null      |
|    headquarters         |    varchar(50)    | 50               |       no      |      not null      |
|    founded              |    numeric        |                  |       no      |      not null      |
|    marketCap            |    numeric        |                  |       no      |      not null      |
|    priceEarningRatio    |    numeric        |                  |       no      |      not null      |
|    dividendVield        |    numeric        |                  |       no      |      not null      |
|    averageVolume        |    numeric        |                  |       no      |      not null      |

### Watchlist Table
|      column     |      type     | max length | default | constraints                         |
|:---------------:|:-------------:|------------|---------|-------------------------------------|
|    userId       |    integer    |            | no      | not null, references:(users.id)     |
|    companyId    |    integer    |            | no      | not null, references:(companies.id) |
