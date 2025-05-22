# Automating OwnCloud User Provisioning for Client Onboarding

## Summary

As part of our client onboarding process for asset migration to the OwnCloud platform, we implemented a fully automated solution using Puppet to create user accounts in advance, meeting strict password and security policies.

- Zero manual user creation across app infrastructure

- Enforced password policy for all users

- Password reset required on first login

- Delivery of login credentials to the manager via CSV

- Clean integration with OwnCloud’s occ command-line tool

---

## Steps to Automate OwnCloud User Creation

### Puppet Module Structure

Create a puppet module `owncloud_users` with the following directory structure:

```swift
owncloud_users/
├── files
│   └── create_oc_users.sh
├── manifests
│   ├── config.pp
│   └── init.pp
└── templates
    └── user_list.csv.erb
```

![image](https://github.com/user-attachments/assets/9a22ddf3-9c82-4c36-a3ec-22db6dcfe6e0)

---

### Create User Provisioning Script

A reusable shell script (`create_oc_users.sh`) was developed to:

- Generate users ocuser01 through ocuser20

- Assign random secure passwords (A-Z, a-z, 0–9, min 10 characters)

- Force password reset using `occ user:force-password-change`

- Export results to `/modules/owncloud_users/templates/user_list.csv.erb`

---

###  Deploy Script with Puppet

The script is distributed to the OwnCloud app server using a custom Puppet module:

---

### Validate Automation Using ocuser20

Validation Steps:

- ocuser20 was created successfully via occ

- Attempted login shows a password change prompt

- After resetting password, user gains access

- Credentials listed in `/user_list.csv.erb`

---

## Ticket Reference- https://rt.dataraster.com/Ticket/Display.html?id=329

---