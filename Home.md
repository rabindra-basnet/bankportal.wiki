Welcome to the bankportal wiki!

Install postgres in Ubuntu: PostgreSQL 

 -- sudo apt-get update
  --  sudo apt-get install postgresql postgresql-contrib

Add the PostgreSQL Repository:
    
  -- sudo apt-get update
    sudo apt-get install -y wget
    wget -qO - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > 
    /etc/apt/sources.list.d/pgdg.list'
    sudo apt-get update

Install PostgreSQL:
 
   -- sudo apt-get install -y postgresql-17 postgresql-client-17

Start and Enable PostgreSQL Service

  -- sudo systemctl start postgresql
  -- sudo systemctl enable postgresql

Switch to the postgres User:
  -- sudo -i -u postgres

Access PostgreSQL: 
  -- psql


Set a Password for the postgres User
   --  ALTER USER postgres PASSWORD 'your_secure_password';

Exit the PostgreSQL Shell:
   -- \q

Update the Authentication Method
   -- sudo nano /etc/postgresql/17/main/pg_hba.conf

Look for lines with local or host and change the authentication method to md5. For example:

sql  Copy Edit
   -- local   all             postgres                                md5

Save and exit (Ctrl+O, Enter, Ctrl+X).

Restart PostgreSQL for changes to take effect:
  --  sudo systemctl restart postgresql

Test Connection
  -- psql -U postgres -h localhost


To delete PostgreSQL:
 
Stop the PostgreSQL Service
   -- sudo systemctl stop postgresql

Remove PostgreSQL Packages
  -- sudo apt-get --purge remove postgresql postgresql-*

Remove PostgreSQL Configuration and Data Files
    -- sudo rm -rf /var/lib/postgresql/
     sudo rm -rf /etc/postgresql/
     sudo rm -rf /var/log/postgresql/
     sudo rm -rf /usr/lib/postgresql/


. Remove the PostgreSQL User
  --  sudo deluser postgres

Verify Uninstallation 
  --  psql --version



Remove PostgreSQL Configuration and Data Files

   
 





