# Pantheon

- Pantheon uses Nginx instead of Apache. This is only relevant when dealing with code that normally would go in an .htaccess file.

- Pantheon uses MariaDB instead of MySQL. Switching between the two _should_ be seamless unless you're writing raw queries.

- [Pantheon recommends using 3rd party services for mail](https://pantheon.io/docs/email). Password reset and other system emails won't be delivered reliably otherwise. 

- You may see `504 Target Not Responding` on the first visit to non-production environments in the morning. [This is usually because the container is idle](https://pantheon.io/docs/errors-and-server-responses#pantheon-504-target-not-responding) and will go away on refresh. 

# Lando 

- Updating Docker can bork Lando. If that happens, quit Docker and [reinstall Lando](https://docs.lando.dev/basics/installation.html)