## Introduction

This wiki provides a quick reference to some commonly used bogus faker and custom tokens that can be used within the Bulk Data Generator tool.
These tokens can be used to quickly generate realistic mock data for testing, demos, or seeding sample records — without manually creating values.

We’ve listed just a few example tokens from each category to help you get started.
For the full list of available tokens, please refer to the [Bogus official documentation](https://github.com/bchavez/Bogus?tab=readme-ov-file#bogus-api-support)

## Tokens

### 🛠️ Custom Tokens

| Token | Description | Example Output |
|-------|-------------|----------------|
| `Mock.Number(min, max, decimal)` | Generates a random number between `min` and `max`. Optionally specify `decimal` places. | `42.75` |
| `Mock.Select(option1, option2, etc)` | Randomly selects one value from the given list of options. | `Blue` |
| `Mock.Sequence(fieldname, (value1, value2, etc))` | Returns values in sequence for each call, cycling when the list ends. | `Value1` |
| `Mock.Lookup(fieldName, entityName, (GUID1, GUID2, etc))` | Picks a GUID from the given list and formats it as a lookup to `entityName`, cycling when the list ends. | `account:550e8400-e29b-41d4-a716-446655440000` |
| `Mock.Date(min, max)` | Generates a random date between the specified `min` and `max` dates. | `2024-05-12` |



### 🏠 Address Tokens
| Token                     | Description                | Example Output                  |
| ------------------------- | -------------------------- | ------------------------------- |
| `Address.FullAddress()`   | Full street, city, country | `123 Main St, Springfield, USA` |
| `Address.StreetAddress()` | Street address only        | `742 Evergreen Terrace`         |
| `Address.City()`          | City name                  | `Springfield`                   |
| `Address.Country()`       | Country name               | `USA`                           |
| `Address.ZipCode()`       | Postal/ZIP code            | `90210`                         |

### 👤 Name Tokens
| Token              | Description       | Example Output      |
| ------------------ | ----------------- | ------------------- |
| `Name.FirstName()` | First name        | `John`              |
| `Name.LastName()`  | Last name         | `Doe`               |
| `Name.FullName()`  | First + last name | `John Doe`          |
| `Name.JobTitle()`  | Random job title  | `Software Engineer` |
| `Name.Prefix()`    | Name prefix       | `Mr.`               |

### ✍️ Lorem
| Token               | Description            | Example Output                                             |
| ------------------- | ---------------------- | ---------------------------------------------------------- |
| `Lorem.Word()`      | Single random word     | `sunset`                                                   |
| `Lorem.Words(3)`    | Multiple random words  | `bright river song`                                        |
| `Lorem.Sentence()`  | Single sentence        | `The quick brown fox jumps over the lazy dog.`             |
| `Lorem.Paragraph()` | Paragraph of text      | `Lorem ipsum dolor sit amet, consectetur adipiscing elit.` |
| `Lorem.Lines(2)`    | Multiple lines of text | `First line of text.\nSecond line of text.`                |

### 🎲 Random
| Token                  | Description            | Example Output                         |
| ---------------------- | ---------------------- | -------------------------------------- |
| `Random.Number(1,100)` | Random number in range | `42`                                   |
| `Random.Int(10,500)`   | Random integer         | `237`                                  |
| `Random.Bool()`        | Random boolean         | `true`                                 |
| `Random.Guid()`        | Random GUID            | `550e8400-e29b-41d4-a716-446655440000` |
| `Random.Double()`      | Random floating number | `72.34928`                             |

### 💰 Finance
| Token                        | Description            | Example Output        |
| ---------------------------- | ---------------------- | --------------------- |
| `Finance.Account()`          | Bank account number    | `12345678`            |
| `Finance.AccountName()`      | Bank account name      | `Savings Account`     |
| `Finance.Amount(100,500)`    | Random amount in range | `347.56`              |
| `Finance.Currency()`         | Currency name          | `US Dollar`           |
| `Finance.CreditCardNumber()` | Credit card number     | `4111 1111 1111 1111` |

### 🌐 Internet
| Token                 | Description          | Example Output         |
| --------------------- | -------------------- | ---------------------- |
| `Internet.Email()`    | Random email address | `john.doe@example.com` |
| `Internet.UserName()` | Random username      | `coolguy92`            |
| `Internet.Url()`      | Website URL          | `https://example.com`  |
| `Internet.Ip()`       | IPv4 address         | `192.168.1.45`         |
| `Internet.Mac()`      | MAC address          | `00:1A:2B:3C:4D:5E`    |


### 📅 Date Tokens
| Token                    | Description                         | Example Output |
| ------------------------ | ----------------------------------- | -------------- |
| `Date.Past()`            | Generates a date in the past        | `2023-07-14`   |
| `Date.Future()`          | Generates a date in the future      | `2025-11-03`   |
| `Date.Recent()`          | Generates a recent date             | `2025-08-10`   |
| `Date.Soon()`            | Generates a date in the near future | `2025-08-20`   |
| `Date.Between(from, to)` | Generates a date between two dates  | `2024-01-15`   |

## Example Usage

### Example 1

Expression: `{{ ADDRESS.FULLADDRESS }}`  
Result: 98526 Jamey Lodge, Kaylaburgh, Cambodia

<img width="563" height="186" alt="image" src="https://github.com/user-attachments/assets/b37f6a7e-76bd-42d6-8af2-b09e2439664e" />

### Example 2

Expression: `{{ Name.FullName }}` lives at `{{ Address.FullAddress }}` and earns `{{ Mock.Number(30000, 80000) }}` USD per year.  
Result: John Doe lives at 123 Main Street, Springfield, IL 62704 and earns 54721 USD per year.

<img width="557" height="193" alt="image" src="https://github.com/user-attachments/assets/2d41ba3f-4ec7-419f-842b-9017d02efae0" />

### Example 3

Expression: The order `{{ Mock.Sequence(OrderID, (ORD-101, ORD-102, ORD-103)) }}` for `{{ Company.CompanyName }}` will ship on `{{ Mock.Date(2024-09-01, 2024-12-31) }}`.  
Result: The order ORD-101 for Barrows Group will ship on 2024-12-27.  

<img width="558" height="189" alt="image" src="https://github.com/user-attachments/assets/23b0fb2e-9cb8-4771-8d94-c47d733c7e84" />

### Example 4

Expression: `{{ Name.FirstName }}` bought a `{{ Mock.Select(Laptop, Tablet, Smartphone) }}` for `{{ Commerce.Price(100, 200, 2, $) }}` from `{{ Company.CompanyName }}`.  
Result: Arnulfo bought a Laptop for $141.11 from Wiegand - Upton.

<img width="556" height="187" alt="image" src="https://github.com/user-attachments/assets/f303f7d8-90e9-487c-9508-fe13900259cc" />


### Example 5

Expression: Invoice #`{{ Random.Replace(???####)}}` is linked to `{{ Mock.Lookup(accountid, account, (550e8400-e29b-41d4-a716-446655440000, c9b6f0d0-4e57-4d9e-a0d0-9f68b6f5ec84)) }}` by `{{ Name.FullName }}`.  
Result: Invoice #SWB6316 is linked to account:550e8400-e29b-41d4-a716-446655440000 by Rebeka Hamill.

<img width="557" height="186" alt="image" src="https://github.com/user-attachments/assets/30d03e44-dc43-48bc-8da6-9c180795dba2" />

### Example 6

Expression: `{{ Mock.Lookup(accountid, account, (550e8400-e29b-41d4-a716-446655440000, c9b6f0d0-4e57-4d9e-a0d0-9f68b6f5ec84)) }}`  
Result: account:c9b6f0d0-4e57-4d9e-a0d0-9f68b6f5ec84

<img width="557" height="185" alt="image" src="https://github.com/user-attachments/assets/2dbdadfe-561a-4f45-a356-a513ee16116a" />  


## Tips
These examples are just a starting point. You can mix and match tokens to create dynamic, realistic mock data for your scenarios.  
For the complete list of available tokens and their parameters, check out the [Bogus official documentation](https://github.com/bchavez/Bogus?tab=readme-ov-file#bogus-api-support).


