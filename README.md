```mermaid
flowchart LR
    Guest([Unauthenticated Guest])
    Student([Student])
    Instructor([Instructor])
    Admin([Administrator])

    subgraph BaccaHub Platform
        UC1(Browse & Search Catalog)
        UC2(Register / Login)
        UC3(Verify Certificate Code)
        UC4(Submit Support Ticket)
        UC5(Checkout & Apply Coupon / InstaPay)
        UC6(Watch Lessons & Pass MCQ Quizzes)
        UC7(Earn Certificate & Post Reviews/Q&A)
        UC8(Author Courses, Lessons & Quizzes)
        UC9(Manage Coupons & Request Payouts)
        UC10(Approve Instructors, Courses & Payments)
        UC11(Process Payouts & Platform Settings)
    end

    Guest --> UC1
    Guest --> UC2
    Guest --> UC3
    Guest --> UC4
    Student --> UC1
    Student --> UC5
    Student --> UC6
    Student --> UC7
    Student --> UC4
    Instructor --> UC8
    Instructor --> UC9
    Instructor --> UC7
    Admin --> UC10
    Admin --> UC11
    Admin --> UC4
```
