# Evergreen Medical Hospital Inventory & Supply Chain Management

## Default Demo Accounts

After seeding, you can log in with these demo accounts:

| Role         | Email                      | Password      |
|--------------|----------------------------|---------------|
| Admin        | admin@hospital.local       | admin123      |
| Procurement  | procurement@hospital.local | procurement123|
| Pharmacy     | pharmacy@hospital.local    | pharmacy123   |
| Inventory    | clerk@hospital.local       | clerk123      |

> If you need to reset demo passwords, use the password reset script (see `archive/dev/reset_seed_passwords.php`) or ask your admin.

## Quick Start

1. Import the schema:
   ```sh
   mysql -u root -p hospital_scms < database/schema.sql
   ```
2. Start Apache/MySQL (XAMPP or similar)
3. Visit: `http://localhost/hospital_ISCM/public/login`
4. Log in with any of the demo accounts above.

---

For more help, see `README_CLEANUP.md` or contact your system admin.
