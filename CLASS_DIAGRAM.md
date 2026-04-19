@startuml
title Bank Management System - Class Diagram

package "Bank Management System" {
    class Customer {
        - Long customerId
        - String name
        - LocalDate dob
        - String gender
        - String address
        - String phone
        - String occupation
        - String panAadhar
        - Double income
    }

    class Account {
        - Long accountId
        - String accountNumber
        - String accountType
        - Double balance
    }

    class ATMCard {
        - Long cardId
        - String cardNumber
        - String pin
        - LocalDate expiryDate
        - int failedAttempts
        - boolean isBlocked
    }

    class Transaction {
        - Long transactionId
        - String type
        - Double amount
        - LocalDateTime dateTime
    }

    class Admin {
        - Long adminId
        - String username
        - String password
    }

    class RegistrationService {
        + registerNewCustomer(Customer, String): ATMCard
        - generateAccountNumber(): String
        - generateCardNumber(): String
        - generatePIN(): String
    }

    class ATMService {
        + login(String, String): ATMCard
        + deposit(ATMCard, Double)
        + withdraw(ATMCard, Double)
        + checkBalance(ATMCard): Double
        + getMiniStatement(ATMCard): List<Transaction>
        + changePin(ATMCard, String, String)
    }

    class AdminService {
        + login(String, String): Admin
        + getAllCustomers(): List<Customer>
        + deleteCustomer(Long)
        + getAllTransactions(): List<Transaction>
    }

    class AuthController {
        + register(RegistrationRequest): ResponseEntity
        + loginAtm(Map): ResponseEntity
        + loginAdmin(Map): ResponseEntity
    }

    class AtmController {
        + getBalance(Long): ResponseEntity
        + deposit(Long, Map): ResponseEntity
        + withdraw(Long, Map): ResponseEntity
        + getStatement(Long): ResponseEntity
    }

    class AdminController {
        + getCustomers(Long): ResponseEntity
        + deleteCustomer(Long, Long): ResponseEntity
        + getTransactions(Long): ResponseEntity
    }
}

' Relationships
Customer "1" *-- "many" Account : has
Account "1" -- "1" ATMCard : linked to
Account "1" *-- "many" Transaction : contains

RegistrationService ..> Customer : creates
RegistrationService ..> Account : creates
RegistrationService ..> ATMCard : creates

ATMService ..> ATMCard : uses
ATMService ..> Transaction : records

AdminService ..> Customer : manages
AdminService ..> Transaction : audits

AuthController --> RegistrationService : delegates
AuthController --> ATMService : delegates
AuthController --> AdminService : delegates

AtmController --> ATMService : delegates
AdminController --> AdminService : delegates

@enduml
