# BankPortal Wiki

## Installing PostgreSQL on Ubuntu

### Step 1: Update System Packages
```bash
sudo apt-get update
```

### Step 2: Install PostgreSQL and Contrib Package
```bash
sudo apt-get install postgresql postgresql-contrib
```

### Step 3: Add the PostgreSQL Repository
1. Update the package list:
   ```bash
   sudo apt-get update
   ```

2. Install `wget`:
   ```bash
   sudo apt-get install -y wget
   ```

3. Add the PostgreSQL signing key:
   ```bash
   wget -qO - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
   ```

4. Add the PostgreSQL repository:
   ```bash
   sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
   ```

5. Update the package list again:
   ```bash
   sudo apt-get update
   ```

### Step 4: Install PostgreSQL
```bash
sudo apt-get install -y postgresql-17 postgresql-client-17
```

### Step 5: Start and Enable PostgreSQL Service
```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### Step 6: Switch to the `postgres` User
```bash
sudo -i -u postgres
```

### Step 7: Access PostgreSQL
```bash
psql
```

### Step 8: Set a Password for the `postgres` User
In the PostgreSQL shell, run:
```sql
ALTER USER postgres PASSWORD 'your_secure_password';
```

### Step 9: Exit the PostgreSQL Shell
```bash
\q
```### Step 10: Check the password You have set the PostgreSQL Shell
```bash
psql -U postgres -W 
```

### Step 11: Update the Authentication Method
Edit the `pg_hba.conf` file:
```bash
sudo nano /etc/postgresql/17/main/pg_hba.conf
```

Look for lines with `local` or `host` and change the authentication method to `md5`. For example:
```sql
local   all             postgres                                md5
```

Save and exit (Ctrl+O, Enter, Ctrl+X).

### Step 12: Restart PostgreSQL for Changes to Take Effect
```bash
sudo systemctl restart postgresql
```

### Step 13: Test the Connection
```bash
psql -U postgres -h localhost
```

---

## Uninstalling PostgreSQL on Ubuntu

### Step 1: Stop the PostgreSQL Service
```bash
sudo systemctl stop postgresql
```

### Step 2: Remove PostgreSQL Packages
```bash
sudo apt-get --purge remove postgresql postgresql-*
```

### Step 3: Remove PostgreSQL Configuration and Data Files
```bash
sudo rm -rf /var/lib/postgresql/
sudo rm -rf /etc/postgresql/
sudo rm -rf /var/log/postgresql/
sudo rm -rf /usr/lib/postgresql/
```

### Step 4: Remove the PostgreSQL User
```bash
sudo deluser postgres
```

### Step 5: Verify Uninstallation
```bash
psql --version
```

---

## Notes
- Replace `your_secure_password` with a strong password of your choice.
- Use `psql -U postgres -h localhost` to test the connection after installation.
- Ensure you have root or `sudo` privileges to execute the commands.

This guide provides a step-by-step approach for installing, configuring, and uninstalling PostgreSQL on Ubuntu, suitable for setting up your BankPortal database environment.
