# App actions

## Pre-login

- POST /newUserRequests : NewUserRequest -> STATUS

## Admin

### Notifications

- GET /notifications -> [Notification]

- POST /newUserRequests/{id}/acceptation -> STATUS
- POST /newUserRequests/{id}/rejection -> STATUS

### Users

- GET /users -> [User]
- GET /users/{id} -> User
- PATCH /users/{id} User -> STATUS
- DELETE /users/{id} -> STATUS

- GET /users/{id}/messages -> [Message]
- POST /users/{id}/messages : Message -> STATUS

### Billing

- GET /pricing -> Pricing

## WifiCall

### Call

- GET /callPricing/{number} -> callPricing

### Top Up

- GET /users/{id}/vouchers -> [Voucher]
- POST /users/{id}/vouchers : Voucher -> STATUS

## Settings

- PATCH /users/{id} : User -> STATUS

# Models

## NewUserRequest

- id: Int
- user: User
- created: Date
- updated: Date
- adminUser: User
- state: String ("pending" | "accepted" | "rejected")

## User

- id: Int
- name: String
- username: String
- address: String
- avatarUrl: String
- email: String
- gender: String ("male" | "female")
- state: String ("pending" | "active")
- phoneNumber: String
- created: Date
- updated: Date
- lastAccess: Date
- sip:
  - host: String

## Notifications

- id: Int
- created: Date
- type: String
  - "newUserRequest". Extra fields:
    - newUserRequest: NewUserRequest
  - "newUserAccepted". Extra fields:
    - newUserRequest: NewUserRequest
    - message: Message (from admin to the user)
  - "newUserRejected". Extra fields:
    - newUserRequest: NewUserRequest
    - message: Message (from admin to the user)
  - "messageSent". Extra fields:
    - message: Message
  - "profileUpdated". Extra fields:
    - user: User
  - "toppedUp". Extra fields:
    - voucher: Voucher

## Message

- id: Int
- fromUser: User
- toUser: User
- text: String
- created: Date

## Voucher

- id: Int
- user: User
- state: String ("inactive" | "active" | "depleted")
- creditRemaining: Number
- creditTotal: Number
- code: String
- url: String
- bulkNumber: String
- vendor: String
- created: Date
- activated: Date
- depleted: Date

## Pricing

- localMobile: Number
- localLandLines: Number
- nationalMobile: Number
- nationalLandLines: Number
- international (List): 
  - country: String
  - mobile: Number
  - landLines: Number

## CallPricing

- gsm: Number
- voip: Number