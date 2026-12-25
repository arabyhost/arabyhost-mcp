# Tools

The server lists the tools your key or connection may use. A read-only connection sees only the read tools. With more than one hosting account on a connection, every tool also takes `hosting` (the account's main domain), and `list_hostings` shows them.

## Read (23 + list_hostings)

| Tool | What it does |
|---|---|
| `list_hostings` | Shows the hosting accounts this connection works on. |
| `list_sites` | Lists the hosting account's domains with their type, PHP version and SSL certificate status. |
| `get_usage` | Shows account usage against plan limits: disk, bandwidth, RAM, processes, database and email counts. |
| `read_error_log` | Reads the latest web server errors for a domain and the end of the site's own PHP error log. |
| `list_databases` | Lists the account's MySQL databases with their size (in bytes) and users. |
| `list_email_accounts` | Lists the hosting account's email accounts and their disk use. |
| `list_files` | Lists files and folders inside a path of the hosting account. |
| `read_file` | Reads a text file from the hosting account (up to 200KB). |
| `get_dns_records` | Shows the DNS records of a domain hosted on this account (A, CNAME, MX, TXT...). |
| `get_php_settings` | Reads a site's PHP settings (memory_limit, upload_max_filesize, post_max_size, max_execution_time, max_input_vars, display_errors) and the allowed values. |
| `check_ssl` | Shows the SSL certificate of each domain, when it expires, whether http visitors are sent to https (https_redirect; null for an alias), and whether a certificate check is running. |
| `check_email_setup` | Checks each mail domain's SPF, DKIM and DMARC records as the world sees them, and which of them can be fixed. |
| `list_cron_jobs` | Lists the scheduled tasks (cron jobs) on the account. |
| `wordpress_status` | Lists the WordPress sites on the account (address and version), which have an update waiting, and any install that has not finished (queued, running or failed). |
| `list_redirects` | Lists the URL redirects on the account. |
| `check_site` | Opens a page of your site as a visitor would and returns the status code, response time, any redirect and the page title. |
| `list_protection` | Shows the site's protection: the IP addresses blocked from visiting it and the folders locked behind a password (with their sign-in names, never the passwords). |
| `disk_usage` | Shows what fills the disk under a folder: its sub-folders largest first, and the size of the files directly in it. |
| `track_email` | Shows what happened to the latest messages the account sent or received: delivered, deferred or not delivered, with the receiving server's reply that says why. |
| `list_ftp_accounts` | Lists the extra FTP accounts: each login, the folder it is confined to and its size, with how to connect (host, port, encryption). |
| `get_spam_filter` | Shows the spam filter of every mailbox on the account: how strict it is, whether spam goes to the spam folder, whether certain spam is deleted, and the trusted and refused senders. |
| `find_files` | Finds files and folders by name anywhere under a path of the hosting account. |
| `list_trash` | Lists what is in the hosting account's trash: each item's name and the folder it was deleted from. |
| `get_visitors` | Shows one month of a site's visits as AWStats counted them: visits, visitors and pages day by day, the pages opened most, traffic sources and search engines. |

## Change (38)

| Tool | What it does |
|---|---|
| `create_database` | Creates a MySQL database and a user with all privileges on it. |
| `create_email_account` | Creates an email account on one of the account's domains. |
| `set_php_version` | Changes the PHP version for one of the account's domains. |
| `create_subdomain` | Creates a subdomain under one of the account's domains, with its own folder. |
| `add_domain` | Adds an addon domain to the account if the plan allows it. |
| `deploy_from_git` | Runs a deployment for a Git repository connected to the account, following the deployment file inside it. |
| `edit_file` | Replaces text that appears exactly once in a text file, after saving a backup copy outside the website. |
| `write_file` | Creates a new file with its content (and any missing folders). |
| `install_wordpress` | Installs WordPress (and WooCommerce on request) on one of the account's domains, at its root or in a folder. |
| `update_wordpress` | Updates WordPress to the latest version (Softaculous keeps a backup). |
| `set_wordpress_plugin` | Turns a WordPress plugin on or off. |
| `set_php_settings` | Changes a site's PHP settings. |
| `start_ssl_check` | Starts an AutoSSL check, which issues or renews free SSL certificates for domains pointed at our servers. |
| `fix_email_dns` | Fixes a domain's DKIM or SPF record so its mail stops landing in spam. |
| `add_cron_job` | Adds a scheduled task (cron) that runs on a schedule inside the account. |
| `add_redirect` | Adds a redirect from a path on a domain to another URL (301 permanent or 302 temporary), with and without www. |
| `reset_database_password` | Changes a database user's password. |
| `add_dns_record` | Adds one DNS record (A, AAAA, CNAME, MX or TXT) to a domain on this account. |
| `remove_dns_record` | Removes one DNS record from a domain on this account. |
| `create_folder` | Creates a new folder inside an existing folder of the hosting account. |
| `move_path` | Moves a file or folder to another folder, renames it, or both. |
| `delete_path` | Moves a file or folder to the account's trash. |
| `remove_cron_job` | Removes a scheduled task (cron job). |
| `remove_redirect` | Removes an existing redirect. |
| `add_email_forwarder` | Makes an address on the account's domain forward what it receives to another mailbox (for example sales@ to your own address), without using one of the plan's mailboxes. |
| `block_ip` | Blocks an IP address or a CIDR block from visiting the site, such as an address seen in the logs that keeps trying to sign in or floods the site. |
| `unblock_ip` | Lifts the block on an IP address or block. |
| `lock_folder` | Locks a folder so the browser asks for a name and password before showing anything inside it (an admin area, a site still being built). |
| `unlock_folder` | Removes the password from a locked folder, so it opens to every visitor, and deletes its sign-in names. |
| `set_email_quota` | Changes the size of an existing mailbox (in MB), for example when it is full and has stopped receiving mail. |
| `set_hotlink_protection` | Turns hotlink protection on or off: when on, the site's images show on the account's own domains only, so another site cannot spend its bandwidth. |
| `create_ftp_account` | Creates an FTP account confined to one existing folder, for a designer or an app that uploads files. |
| `set_https_redirect` | Turns the http-to-https redirect of one site on or off (a setting in the server itself). |
| `copy_path` | Copies a file or folder into another folder of the hosting account and leaves the original where it is. |
| `set_permissions` | Changes the permissions of a file or folder with three digits, such as 644 for files and 755 for folders. |
| `set_spam_filter` | Changes the spam filter of every mailbox on the account: strictness, the spam folder, deleting certain spam, and the trusted and refused sender lists. |
| `restore_from_trash` | Restores a file or folder from the trash to the folder it was deleted from. |
| `create_wordpress_staging` | Makes a full staging copy of a WordPress site (files and database) in a side folder with its own address, to try an update, a theme or a plugin without touching the live site. |

## Ready-made jobs (prompts)

`diagnose` (find the fault), `secure` (review security), `go_live` (check before launch), `deploy` (put your project online) and `email_setup` (set up business email). They appear in the prompt menu of apps that show a server's prompts.
