# Index

- [Index](#Index)
- [Why?](#Why)
- [General](#General)

# Why?

Guidelines are important for any coding project; they make it easy for new people to join, and make it easier for everyone to maintain and improve. Some rules are added for readability, some are for navigational ease, some are intended to increase modularity, others are intended for security. None of these guidelines are arbitrary; they all have specific, practical reasons behind them.

As such, conforming to all the specifications here is important, and in fact it is a prerequisite for considering a code submission. If you do not conform to all the specifications listed here, **your pull request will be summarily denied, you will be given the reason why, and you will be directed to this page**. That having been said, lack of compliance to these guidelines is not the only grounds for denial of a pull request; these are simply the minimal requirements which are universally-applicable enough to merit explicit mention.

If it is impossible in a given circumstance to comply with a given requirement, please document the exception and give a brief explanation of why it was necessary in both the commit comment, and (if you are writing a role) in a file called `exceptions.md` under the `doc` directory for that role (see below).

Without further ado...

# Code Formatting
## General

1. All lines must be 80 characters or fewer where possible.
2. Raw tab characters, `\t`, should not be present anywhere. Most languages support the `\t` escape sequence if it is necessary, including bash (via interpolated strings; specifically `$'\t'` should work).
3. No line (including empty lines) should contain trailing whitespace.

## Ansible-Specific

4. Task parameters should always be broken across lines; the `=` syntax should never be used.
  So, this is good:
  
      - name: install gcc
        yum:
          name: gcc
          state: present
  
  While this is not:
  
       - name: install gcc
         yum: name=gcc state=present
