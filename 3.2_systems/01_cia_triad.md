# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
  Ans- this file only read the owner or user. 
- How does file permission protect confidentiality?
  Ans- The file permissions protect confidentiality by allowing only authorised users to access and read sensitive information.


## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?

1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?
  Ans- yes.
- Why do security systems use hashing?
  Ans- To protect passwords, verify data integrity, and detect unauthorised changes to files.


# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```

**Questions**
- Why is system uptime important?
  Ans- It is important because it shows how long a system has been running and helps monitor its reliability, availability, and performance.
- What happens if a system is unavailable?
  Ans- If a system is unavailable, users cannot access its services or data, causing downtime, work delays, and possible financial losses.

## Deliverables
Include:
- Screenshot of file permissions
- Screenshot of hash results
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.
    >Ans- This activity demonstrated the CIA triad through confidentiality, integrity and availability.
