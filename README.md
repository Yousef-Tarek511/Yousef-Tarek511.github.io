```mermaid
flowchart LR
    Guest([Unauthenticated Guest])
    AuthUser([Authenticated User])
    Student([Student])
    Instructor([Instructor])
    Admin([Administrator])

    Student -->|inherits| AuthUser
    Instructor -->|inherits| AuthUser
    Admin -->|inherits| AuthUser

    subgraph BaccaHub Platform
        direction TB
        UC_Browse(Browse & Search Catalog)
        UC_Preview(View Free-Preview Lesson)
        UC_Auth(Register / Login)
        UC_Creds(Upload Instructor Credentials)
        UC_VerifyCert(Verify Certificate Code)

        UC_Ticket(Submit Support Ticket)
        UC_Forum(Course Q&A Forum)
        UC_ModForum(Pin Post / Accept Answer)
        UC_Notif(View Notifications)

        UC_Enroll(Enroll in Course)
        UC_Checkout(Checkout Paid Course)
        UC_Coupon(Apply Discount Coupon)
        UC_Receipt(Upload InstaPay Receipt)
        UC_Learn(Watch Lessons & Complete Course)
        UC_Quiz(Pass Lesson MCQ Quiz)
        UC_Cert(Auto-Issue & View Certificate)
        UC_Review(Rate & Review Course / Instructor)

        UC_ManageCourse(Manage Courses, Lessons & Quizzes)
        UC_Announce(Publish Announcements)
        UC_InstCoupon(Manage Course Coupons)
        UC_Payout(Request Earnings Payout)
        UC_InstProfile(Manage Instructor Profile)

        UC_AdminUsers(Manage Users & Approve Instructors)
        UC_AdminContent(Manage Categories & Moderate Content)
        UC_VerifyPay(Verify InstaPay Receipts)
        UC_ProcessPayout(Process Instructor Payouts)
        UC_AdminSys(Reply to Tickets & Settings)
    end

    Guest --> UC_Browse & UC_Auth & UC_VerifyCert & UC_Ticket
    AuthUser --> UC_Ticket & UC_Forum & UC_Notif
    Student --> UC_Browse & UC_Enroll & UC_Learn & UC_Review
    Instructor --> UC_ManageCourse & UC_Announce & UC_InstCoupon & UC_Payout & UC_InstProfile
    Admin --> UC_AdminUsers & UC_AdminContent & UC_VerifyPay & UC_ProcessPayout & UC_AdminSys

    UC_Learn -.->|«include»| UC_Quiz
    UC_Preview -.->|«extend»| UC_Browse
    UC_Creds -.->|«extend»| UC_Auth
    UC_Checkout -.->|«extend»| UC_Enroll
    UC_Coupon -.->|«extend»| UC_Checkout
    UC_Receipt -.->|«extend»| UC_Checkout
    UC_Cert -.->|«extend»| UC_Learn
    UC_ModForum -.->|«extend»| UC_Forum
```
