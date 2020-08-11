# Managing our Organization's Flow
## Introduction 
CKAN’s authorization system controls which users are allowed to carry out which actions on the site. All actions that users can carry out on a CKAN site are controlled by the authorization system. For example, the authorization system controls who can register new user accounts, delete user accounts, or create, edit and delete datasets, groups and organizations.

Authorization in CKAN can be controlled in four ways:

1. Organizations
2. Dataset collaborators
3. Configuration file options
4. Extensions

The following sections explain each of the four methods in turn.

## Organizations
Organizations are the primary way to control who can see, create and update datasets in CKAN. Each dataset can belong to a single organization, and each organization controls access to its datasets.

Datasets can be marked as public or private. Public datasets are visible to everyone. Private datasets can only be seen by logged-in users who are members of the dataset’s organization. Private datasets are not shown in dataset searches unless the logged in user (or the user identified via an API key) has permission to access them.

When a user joins an organization, an organization admin gives them one of three roles: member, editor or admin.

A **member** can:
- View the organization’s private datasets.

An **editor** can do everything a **member** can plus:
- Add new datasets to the organization
- Edit or delete any of the organization’s datasets
- Make datasets public or private.

An organization **admin** can do everything as **editor** plus:
- Add users to the organization, and choose whether to make the new user a member, editor or admin
- Change the role of any user in the organization, including other admin users
- Remove members, editors or other admins from the organization
- Edit the organization itself (for example: change the organization’s title, description or image)
- Delete the organization

When a user creates a new organization, they automatically become the first admin of that organization.

After following [Getting Started](https://github.com/stunnashadez/3220Project/wiki/Getting-Started), [ProgreSQL](https://github.com/stunnashadez/3220Project/wiki/PostgreSQL), and [Solr](https://github.com/stunnashadez/3220Project/wiki/Solr), you should see something like this:
![](https://github.com/stunnashadez/3220Project/blob/master/Phase%203/Proof%20of%20Concepts/CKANorganizations.png)

<!--https://docs.ckan.org/en/latest/maintaining/authorization.html-->