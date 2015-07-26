# Repo Structure Guidelines Index

- [Goals](#goals)
- [Overall Structure](#overall-structure)
- [Project Structure](#project-structure)
- [Compliance Functions](#compliance-functions)

# Goals

The goals underlying the structure of this repository are as follows:

- Every role should be easily pluggable into any project which might wish to use that role, which means that:
  - All variables should be easy to locate.
  - All variables should be easy to override.
  - Variables of the same name are used consistently across roles.
  - Variables which depend upon project, or upon the specific details of a deployment (for example, the set of ports which should be open to the public in a given application), are documented in the wiki page for the role and left undefined (so that the play will fail without hardcoding an obscure default).
- Each project should be easily usable and customizable by any end user, which means that:
  - A project is defined by a playbook, a set of project-agnostic roles, and a set of groups which together define all variables **except** those which the end-user would need to define (e.g. IP address, connection / authentication parameters, hostname, DDNS update auth token, etc.).
  - All the end user needs to do to get their project running is define the inventory file, fill in the `host_vars` for their setup as specified in the documentation for the role, and run the playbook.

Everything else in this document can be understood within that framework.

# Overall Structure

```
.
├── README.md
├── lib.sh
├── projects/
|   ├── ...
|   &#8942;
|   └── ...
└── shared/
    └── roles/
        ├── ...
        &#8942;
        └── ...
```



# Project Structure

# Compliance Functions