# Domain Model

![domain_model](https://github.com/user-attachments/assets/9c09178e-e908-400e-bfea-a76e862feea1)

## Classes:
- FreelanceManager
- Project  
- Client
- Invoice
- Deadline

## Relationships:
- FreelanceManager manages all other classes (1 to many)
- Client has Projects (1 to many)
- Project has Deadlines (1 to many)
- Project has Invoices (1 to many)
```