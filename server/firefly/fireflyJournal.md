# FireflyIII Journal (Usage and installation steps)

## Context
This journal is a collection of notes and steps taken to install and use FireflyIII, a personal finance manager. It includes installation steps, configuration, and usage tips.

Source: https://docs.firefly-iii.org/how-to/firefly-iii/installation/docker/

## Pre-requisites
- A server running Debian or a similar Linux distribution. (for this journal, Debian 13 is used)
- Docker and Docker Compose installed on the server. (for this journal, Docker 24.0.5 and Docker Compose 2.20.2 are used)

## Installation Steps

1. Create a new directory for your FireflyIII installation and navigate to it.
   ```bash
   sudo mkdir -p /opt/docker/firefly && cd /opt/docker/firefly
   sudo chown -R $USER:$USER /opt/docker/firefly
   sudo chmod -R 750 /opt/docker/firefly
   ```

2. Download the Docker Compose file and place it in the directory you created.
   ```bash
   wget https://raw.githubusercontent.com/firefly-iii/docker/main/docker-compose.yml
   ```

3. There are two configuration files you need to run this Docker Compose file. Download all files and save them in the same folder as the Docker Compose file.

    ```bash
    wget https://raw.githubusercontent.com/firefly-iii/firefly-iii/main/.env.example
    # Rename the file to .env and edit it to set your own values for the environment variables.
    mv .env.example .env
    wget https://raw.githubusercontent.com/firefly-iii/docker/main/database.env
    # Rename the file to .db.env and edit it to set your own values for the database environment variables.
    mv database.env .db.env
    ```

4. Change DB_PASSWORD in .env to something else. Pick a nice password.

5. Change MYSQL_PASSWORD in .db.env to the SAME value

6. Set APP_KEY in .env to a random string of exactly 32 characters. Firefly III will not start without it. You can generate one with head /dev/urandom | LC_ALL=C tr -dc 'A-Za-z0-9' | head -c 32 && echo. Never reuse a key from an example or a guide.

7. Set STATIC_CRON_TOKEN in .env to another random string of 32 characters (same command). The cron service in the Docker Compose file uses it to run the daily cron job.

8. Set TZ in .env to your preferred time zone. For example, America/Buenos_Aires. You can find a list of supported time zones here: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

9. Start the FireflyIII containers with Docker Compose.
   ```bash
   docker compose -f docker-compose.yml up -d --pull=always
   ```
   > You can check the logs with `docker compose -f docker-compose.yml logs -f` to see if everything is running/installing correctly.

10. Once the containers are up and running, Firefly III will thank you for installing it. Once you see this message, you can visit Firefly III. It will be running at `http://your-server-ip:8080` in your web browser.

## Usage

* Budgets: Budgets are a way to set limits on your spending in different categories. You can create budgets for different categories and set limits for each budget. Firefly III will track your spending and let you know when you are approaching or exceeding your budget limits.

* Subscriptions: Subscriptions are a way to track recurring payments. You can create subscriptions for different services and set the amount and frequency of the payments. Firefly III will track your subscriptions and let you know when a payment is due.

* Piggy Banks: Piggy banks are a way to save money for specific goals. You can create piggy banks for different goals and set the amount you want to save. Firefly III will track your savings and let you know when you have reached your goal.

* Transactions: Transactions are a way to track your income and expenses. You can add transactions for different accounts and categorize them. Firefly III will track your transactions and let you know how much you have spent and earned in different categories.

* Transactions->Expenses: You can add expenses to your transactions. You can categorize your expenses and add notes to them. Firefly III will track your expenses and let you know how much you have spent in different categories.

* Transactions->Income: You can add income to your transactions. You can categorize your income and add notes to them. Firefly III will track your income and let you know how much you have earned in different categories.

* Transactions->Transfers: You can transfer money between different accounts. You can categorize your transfers and add notes to them. Firefly III will track your transfers and let you know how much you have transferred between different accounts.

* Accounts: Accounts are a way to track your different bank accounts, credit cards, and other financial accounts. You can add accounts for different banks and categorize them. Firefly III will track your accounts and let you know how much money you have in each account.

* Accounts->Asset-Accounts: Asset accounts are a way to track your assets, such as cash, investments, and property. You can add asset accounts for different types of assets and categorize them. Firefly III will track your asset accounts and let you know how much you have in each asset account.

* Accounts->Expense-Accounts: Expense accounts are a way to track your expenses, such as bills, groceries, and entertainment. You can add expense accounts for different types of expenses and categorize them. Firefly III will track your expense accounts and let you know how much you have spent in each expense account.

* Accounts->Revenue-Accounts: Revenue accounts are a way to track your income, such as salary, business income, and investments. You can add revenue accounts for different types of income and categorize them. Firefly III will track your revenue accounts and let you know how much you have earned in each revenue account.

* Accounts->Liability-Accounts: Liability accounts are a way to track your debts, such as loans, credit cards, and mortgages. You can add liability accounts for different types of debts and categorize them. Firefly III will track your liability accounts and let you know how much you owe in each liability account.

* Classifications: Classifications are a way to categorize your transactions, accounts, and budgets. You can create classifications for different types of transactions, accounts, and budgets. Firefly III will track your classifications and let you know how much you have spent and earned in each classification.

* Classifications->Categories: Categories are a way to categorize your transactions, accounts, and budgets. You can create categories for different types of transactions, accounts, and budgets. Firefly III will track your categories and let you know how much you have spent and earned in each category.

* Classifications->Tags: Tags are a way to categorize your transactions, accounts, and budgets. You can create tags for different types of transactions, accounts, and budgets. Firefly III will track your tags and let you know how much you have spent and earned in each tag.

* Classifications->Groups: Groups are a way to categorize your transactions, accounts, and budgets. You can create groups for different types of transactions, accounts, and budgets. Firefly III will track your groups and let you know how much you have spent and earned in each group.

* Reports: Reports are a way to visualize your financial data. You can create reports for different types of transactions, accounts, and budgets. Firefly III will generate reports and let you know how much you have spent and earned in each report.

### Real-life example: my accounts

In Firefly III, create these as **asset accounts**, because they hold money that belongs to me:

* `BNA` — the virtual bank account where my salary arrives.
* `MP` — my Mercado Pago account.
* `MP Savings` — a separate asset account only if Mercado Pago shows this as a distinct balance from `MP`.
* `Efectivo` — my cash wallet.
* `Efectivo Ahorro` — cash savings tracked separately from the cash I use day to day.

Then record money movements like this:

1. **Receive my salary:** create a **deposit** into `BNA`, with my employer as the **revenue account**. The employer is the source of income; it is not an account where I keep money.
2. **Move salary from BNA to Mercado Pago:** create a **transfer** from `BNA` to `MP`. This is not income or an expense; it is the same money moving between my own accounts.
3. **Track MP Savings:** if it is a distinct balance, create a **transfer** from `MP` to `MP Savings` when the money actually moves between those balances, and transfer it back when needed. If it is only a savings goal within the same MP balance, keep one `MP` asset account and use a **piggy bank** instead.
4. **Track physical cash:** when cash is moved from a bank or wallet into my cash balance, record the movement into `Efectivo`. Purchases made with cash are **withdrawals from `Efectivo`** to the relevant expense account, such as a supermarket. If Firefly III's cash account is being used for ATM withdrawals, don't select an expense account for the cash withdrawal.
5. **Track cash savings:** if `Efectivo Ahorro` is a genuinely separate cash balance that I want to track, record money set aside as a transfer from `Efectivo` to `Efectivo Ahorro`, and transfer it back when I use it. If it is only a savings goal within the same pool of cash, keep one `Efectivo` asset account and use a **piggy bank** instead of creating a second account.
6. **Pay bills:** create a **withdrawal** from the relevant asset account to the relevant expense account. For example, when paying a supermarket bill, withdraw from `MP` or `Efectivo` to the supermarket's expense account. When paying a utility bill, withdraw from `BNA` to the utility company's expense account.
7. **Pay groceries:** create a **withdrawal** from the relevant asset account to the grocery store's expense account. For example, when paying for groceries, withdraw from `MP` or `Efectivo` to the grocery store's expense account.

Expense accounts represent the people or businesses receiving money, such as a supermarket or utility company. They are not accounts I pay bills *from*. A **budget** can be assigned to relevant withdrawals to track a spending limit. A **subscription** can track an expected recurring withdrawal, such as a monthly bill, and be linked to the actual withdrawal when it happens; it is not a bank account and does not make the payment.

The key distinction is: **asset accounts hold my money; deposits, withdrawals, and transfers record how it moves; categories and budgets help classify or limit spending; subscriptions and piggy banks track recurring bills and savings goals.**

## Backup and Restore

- https://docs.firefly-iii.org/how-to/firefly-iii/advanced/backup/
- https://github.com/orgs/firefly-iii/discussions/9960
- https://github.com/firefly-iii/firefly-iii/issues/4270
- https://github.com/fradelg/docker-mysql-cron-backup

## Upgrade

- Always make a backup of your database and volumes before you upgrade, especially when you upgrade major versions.

- To update, run this commands:
    ```bash
    docker compose stop
    docker compose pull
    docker compose -f docker-compose.yml up -d --remove-orphans
    ```