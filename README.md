# Electronic Health Records Management System

A comprehensive web-based EHR system for Mbabane Government Hospital built with PHP and MySQL.

## Features

- **Patient Management**: Register and manage patient information
- **Medical Records**: Store and retrieve patient medical history
- **Appointments**: Schedule and manage patient appointments
- **User Authentication**: Secure login for doctors, nurses, and administrators
- **Prescriptions**: Manage and track patient prescriptions
- **Billing**: Track patient billing and payment information
- **Reports**: Generate medical and administrative reports

## Technology Stack

- **Backend**: PHP 7.4+
- **Database**: MySQL 5.7+
- **Frontend**: HTML5, CSS3, JavaScript
- **Server**: Apache with mod_rewrite enabled

## Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache Server with mod_rewrite
- Composer (for dependency management)

## Installation

1. Clone the repository
   ```bash
   git clone https://github.com/PetrosMnisi/ehr-management-system.git
   cd ehr-management-system
   ```

2. Create database
   ```bash
   mysql -u root -p < database/schema.sql
   ```

3. Configure database connection
   - Copy `config/config.example.php` to `config/config.php`
   - Update database credentials

4. Set up project
   ```bash
   composer install
   ```

5. Start your local server and navigate to `http://localhost/ehr-management-system`

## Project Structure

```
ehr-management-system/
├── config/              # Configuration files
├── public/              # Public assets (CSS, JS, images)
├── src/
│   ├── controllers/     # Page controllers
│   ├── models/          # Database models
│   └── views/           # HTML templates
├── database/            # Database schema and migrations
├── includes/            # Reusable PHP includes
└── index.php           # Main entry point
```

## Usage

- Default Admin: admin@hospital.com / password123
- Change default credentials after first login

## Security

- All user inputs are validated and sanitized
- Passwords are hashed using bcrypt
- HTTPS recommended for production
- SQL injection prevention via prepared statements

## License

MIT License - See LICENSE file for details

## Support

For issues and questions, please open a GitHub issue.
