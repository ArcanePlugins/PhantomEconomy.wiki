# Warning!
This wiki page is for Phantom Economy v.2, an unreleased version which is in deep development. None of this information applies to Phantom Economy v.1, which you are most likely running.

***

## Running a MySQL database and a Bungee-Cord network?

You might find this guide useful. Here, I'll walk you through how to synchronize specific account type data across servers.

For example, if you wanted all servers to share Player Account information (global), but keep Non Player Account and Bank Account information per-server (local).

***

## Before we get started

Ensure:

* For each currency you want to sync across Server 1, Server 2 and so on, **ensure they share the same name and default balance**, otherwise, a) they will not synchronize, and/or b) some users will be disadvantaged depending on if they joined the server with the lower default balance.

* If server1 is sharing the same table name for PlayerAccounts as server2 but server2 doesn't have the same currencies as server1, then the currencies missing from both servers won't sync.
  * If you want 'tokens' to sync on both servers, make sure you add the tokens currency to both servers' settings files. Otherwise, if you wanted it only on server1 but not server2, don't have a 'tokens' currency on server2.

* Each server is using the same MySQL database, unless you want none of the data to sync at all

***

Now, onto the guide...
## How to make balances synchronize from Server 1 to Server 2, vice versa. Also, how to make balances **not** synchronize from Server 1 to Server 2, vice versa.

### Explanation

* If an account type's table name match in two server's PhantomEconomy configurations, then their data will be shared on both servers.

  * e.g. NonPlayerAccount's table name is `phantomeconomy_12345` in Skywars, and it is also `phantomeconomy_12345` in Towny. They will be synchronised.

* If the above is **not** used, in other words, the account type's table name **doesn't match**, then data will **not be shared** on both servers.

  * e.g. NonPlayerAccount's table name is `phantomeconomy_12345` in Skywars, and it is `phantomeconomy_67890` in Towny. They will NOT be synchronised.

### Applying it to your configuration

* In the `account-tables` part of the `settings.yml` file, find out which account types should sync. You may want to only sync Player Account information, for example.

* For example, if you wanted to sync PlayerAccount data but not BankAccount data:

  * Have the PlayerAccount table name matching in both configurations (e.g. `phantomeconomy_global` or `phantomeconomy_minigames`)

  * Have the BankAccount table name **not** matching in both configurations (e.g. `phantomeconomy_survival`, `phantomeconomy_skywars`, ...)

### Examples

**Sharing all account data across every server.**

Players and other accounts will have the same balance on Server1 as they do on Server2.

Server1 and Server2's configuration:
```
account-tables:
    playerAccount: 'phantomeconomy_global'
    nonPlayerAccount: 'phantomeconomy_global'
    bankAccount: 'phantomeconomy_global'
```

**Sharing all PLAYER account data across every server, not NonPlayerAccount and BankAccount data.**

Players will have the same balance on Server1 as they do on Server2.

NonPlayerAccounts and BankAccounts will NOT share the same balance on Server1 as they do on Server2.

Server1's configuration:
```
account-tables:
    playerAccount: 'phantomeconomy_global'
    nonPlayerAccount: 'phantomeconomy_skywars'
    bankAccount: 'phantomeconomy_skywars'
```

Server2's configuration:
```
account-tables:
    playerAccount: 'phantomeconomy_global'
    nonPlayerAccount: 'phantomeconomy_bedwars'
    bankAccount: 'phantomeconomy_bedwars'
```

**Sharing nothing across all servers**

Player accounts, non player accounts and bank accounts won't have the same balance on Server1 as they do on Server2.

Server1's configuration:
```
account-tables:
    playerAccount: 'phantomeconomy_skywars'
    nonPlayerAccount: 'phantomeconomy_skywars'
    bankAccount: 'phantomeconomy_skywars'
```

Server2's configuration:
```
account-tables:
    playerAccount: 'phantomeconomy_bedwars'
    nonPlayerAccount: 'phantomeconomy_bedwars'
    bankAccount: 'phantomeconomy_bedwars'
```

## This didn't help me enough, could I get some assistance please?

We're happy to help on the [Discord server](https://discord.gg/69NWW6A). :)