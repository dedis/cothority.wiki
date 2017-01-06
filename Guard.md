# Guard servers

If a database holding hashed passwords is breached, the attacker often uses
brute-force to discover the passwords. This is possible even if the passwords
have been salted or otherwise protected. With enough computing-power it is
possible to try out at least the most common passwords and find the accounts
that are accessible with those simple passwords.

Our project aims at removing the possibility to brute-force the passwords by
distributing the key to the password-hash over multiple servers. If one of
the servers discovers too frequent attempts to decode the password, it will
simply stop providing it's share of the key, and thus preventing the attacker
from going through all possible passwords.

## State of code

A first version is running and Evan Visher is working on implementing an
overlay for OpenLDAP that interacts with a number of guard-servers to make
sure that the stored passwords are save.