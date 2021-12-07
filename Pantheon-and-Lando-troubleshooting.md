# Pantheon

- Pantheon uses Nginx instead of Apache. This is only relevant when dealing with code that normally would go in an .htaccess file.

- Pantheon uses MariaDB instead of MySQL. Switching between the two _should_ be seamless unless you're writing raw queries.

- [Pantheon recommends using 3rd party services for mail](https://pantheon.io/docs/email). Password reset and other system emails won't be delivered reliably otherwise. 

# Lando 

- Updating Docker can bork Lando. If that happens, quit Docker and [reinstall Lando](https://docs.lando.dev/basics/installation.html)