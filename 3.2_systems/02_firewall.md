# Basic Firewall Configuration

## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot

(Add screenshot)

------------------------------------------------------------------------

## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

### Screenshot

(Add screenshot)

### Questions

1.  What message appears after enabling the firewall?
  Ans- The message usually appears as firewall is active and enable on system startup.
3.  Why are firewalls important?
  Ans- Because they protect system by blocking unauthorised network access and preventing potential cyberattacks

------------------------------------------------------------------------

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

### Screenshot

(Add screenshot)

### Questions

1.  What rule was added?
Ans- A firewall rule was added to allow or block specific network traffic, such as allowing SSH connections on part 22
3.  Why must SSH be allowed?
Ans- SSH must be allowed to enable secure remote access to a system for administration and management.

### Reflection

Explain how firewalls help protect systems from unauthorised access.
