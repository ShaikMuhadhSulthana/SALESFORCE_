# 🎓 Placement Management System

## Salesforce Developer Bridge Program – Day 03

### Topic: Data Modeling, Formula Fields, Validation Rules & Record-Triggered Flow

---

# 📌 Project Overview

The Placement Management System is a Salesforce application developed to manage student placement activities including student details, applications, and offer letter generation.

The objective of this task was to implement Salesforce declarative automation using Custom Objects, Lookup Relationships, Formula Fields, Validation Rules, and Record-Triggered Flows by following Salesforce's **Clicks Before Code approach**.

The system automates placement processes by reducing manual work and improving data accuracy.

---

# 🎯 Business Requirements

## Requirement 1

Whenever a student creates an application, automatically populate the Application Date with the current date.

---

## Requirement 2

Whenever an application's status changes to **Selected**, automatically create an Offer Letter record.

---

## Requirement 3

Prevent students from applying when their CGPA does not meet the required eligibility criteria.

---

# 🛠 Automation Implemented

## 1. Record-Triggered Flow

### Flow Name

```
Auto Populate Application Date
```

### Flow Type

```
Before-Save Record-Triggered Flow
```

### Object

```
Application__c
```

### Trigger

```
When a record is created
```

---

## Flow Description

Triggered whenever a new Application record is created.

The Flow automatically:

- Updates the Application Date field.
- Uses Assignment Element.
- Sets the value to the current date.
- Saves the record automatically.

---

## Flow Logic

```
New Application Created

        ↓

Record-Triggered Flow Starts

        ↓

Assignment Element Executes

        ↓

Application Date = Current Date

        ↓

Record Saved
```

---

# 2. Record-Triggered Flow – Offer Letter Creation

## Flow Name

```
Offer_Letter_Creation
```

## Flow Type

```
Record-Triggered Flow
```

## Object

```
Application__c
```

## Trigger

```
When record is updated
```

## Condition

```
Application Status = Selected
```

---

## Flow Description

Triggered whenever an application status changes to Selected.

The Flow automatically:

- Retrieves the related student details.
- Creates an Offer Letter record.
- Automates the offer generation process without Apex code.

---

# 🧮 Formula Field Implemented

## Formula Field

### Field Name

```
Student_CGPA__c
```

### Object

```
Application__c
```

### Formula

```salesforce
Student__r.CGPA__c
```

---

## Purpose

The Formula Field retrieves and displays the CGPA value from the related Student record automatically.

This helps in validating student eligibility during the application process.

---

# ✅ Validation Rules Implemented

## Validation Rule 1

### Rule Name

```
Validate_Student_CGPA
```

### Object

```
Application__c
```

---

## Purpose

A student should not be allowed to apply if their CGPA is below the required eligibility criteria.

---

## Formula

```salesforce
Student_CGPA__c < 7
```

---

## Error Message

```
Student CGPA is below the required eligibility criteria.
```

---

## Result

The Validation Rule prevents ineligible students from submitting applications and maintains data quality.

---

# 🧪 Testing

The implemented automation was tested using Salesforce records and Flow Debug.

| Test Case | Expected Result | Status |
|---|---|---|
| Create Application Record | Flow should execute | ✅ Passed |
| Application Date Update | Current date populated automatically | ✅ Passed |
| Student CGPA Validation | Invalid application blocked | ✅ Passed |
| Change Status to Selected | Offer Letter created automatically | ✅ Passed |
| Flow Debug | Flow Interview Finished Successfully | ✅ Passed |

---

# 📚 Learning Outcomes

After completing this project, I learned:

- How to design Salesforce data models.
- How to create Custom Objects and Fields.
- How to configure Lookup Relationships.
- How Formula Fields retrieve values from related records.
- How to build Before-Save Record-Triggered Flows.
- How to automate record creation using Flows.
- How Validation Rules enforce business requirements.
- How to test Salesforce automation using Flow Debug.

---

# ❓ README Questions

## 1. Which requirements did you solve using Flow?

The following requirements were solved using Record-Triggered Flow:

- Automatically populating Application Date when a new Application record is created.
- Automatically creating Offer Letter records when Application Status changes to Selected.
- Automating placement processes without writing Apex code.

---

## 2. Which requirements required Validation Rules?

Validation Rules were used for:

- Checking student CGPA eligibility before allowing an application.

The Validation Rule ensures that only eligible students can apply and prevents incorrect data entry.

---

## 3. Which requirements still needed Apex?

The implemented requirements did not require Apex because they could be achieved using Salesforce declarative tools.

Examples where Apex would be required:

- Integration with external placement systems.
- Sending SMS or WhatsApp notifications.
- Complex placement eligibility calculations.
- Large-scale bulk processing.
- Advanced custom business logic.

---

## 4. Why did you choose those solutions?

I followed Salesforce's **Clicks Before Code principle**.

Record-Triggered Flows were used because they provide a simple and maintainable way to automate business processes.

Validation Rules were used to maintain data quality by preventing invalid records.

Apex was not used because the current business requirements could be implemented using Salesforce standard automation features.

---

# 🚀 Technologies Used

- Salesforce Developer Edition
- Salesforce Lightning Platform
- Flow Builder
- Record-Triggered Flow
- Validation Rules
- Formula Fields
- Custom Objects
- Lookup Relationships
- Salesforce CRM

---

# 📂 Objects Used

```
Student__c

Application__c

Offer_Letter__c

cgpa_c
```

---

# 📌 Conclusion

Successfully implemented the Placement Management System using Salesforce declarative automation.

The project demonstrates practical usage of:

- Custom Objects
- Lookup Relationships
- Formula Fields
- Validation Rules
- Record-Triggered Flows

The automation successfully manages application date updates, CGPA validation, and offer letter creation while following Salesforce best practices by using declarative tools instead of Apex wherever possible.
