# Repo Structure Guidelines Index

- [Overall Structure](#overall-structure)
- [Project Structure](#project-structure)
- [Compliance Functions](#compliance-functions)

# Overall Structure

The general ideas underlying the structure of this repository are as follows:

- Every role should be easily pluggable into any project which might wish to use that role, which means that:
  - All variables should be easily customizable,
  - Variables pertaining to different aspects of a role should be easy to locate / override,
  - A small subset of variables are "parameters"; variables left undefined in the role itself, which necessarily vary depending on what project the role is used within, and
  - Variables of the same name are used consistently across roles.
- Each project should be easily usable and customizable by any end user, which means that:
  - A project is defined by a playbook, a set of (project-agnostic) roles, and a set of groups which together define all variables **except** those which the end-user would need to define (e.g. IP address, connection / authentication parameters, hostname, DDNS update auth token).
  - All the end user needs to do to get their project running is define the inventory file, fill in the `host_vars` for their setup as specified in the documentation for the role, and run the playbook.

Everything else in this document can be understood within that framework.

# Project Structure

# Compliance Functions