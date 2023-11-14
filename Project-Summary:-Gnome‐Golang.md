# This is study case that I use for Gnome
## Project Overview: 
## User Story:
- [ ] As a User I can create Product, so I can read, update, and delete that Product. 
- [ ] As a User I can't read, update, and delete the Product that I don't create, so other Product that I don't create are privates. 
- [ ] as an Admin I manage Category, Brand, and Location that used by Product.
- [ ] as an Admin I can only create, read, update, and delete either one of Category, Brand, and Location. But, only Superadmin can change that permission.
- [ ] as an Admin I can read, update, and delete all Product that User created.
- [ ] as an Admin I can assign myself to Product that not yet assigned.
- [ ] as a Superadmin I can update permission for Admin to Category, Brand, and Location.
- [ ] as a Superadmin I can't read, update, and delete Product that User created.
- [ ] as a Guest I can only read Product that shared by User.
 
## Key Features:
1. User Authentication and Authorization:
    - Secure login functionality with role-based access control for [Roles](#Roles).
    - Superadmin can change permission based on roles or user

## Roles:
### There is 4 kind of roles 
- Superadmin
- Administrator
- Users
- Guest
