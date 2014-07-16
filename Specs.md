# Political Structure

The CMS should capture the political structure of the party, including the hierarchy of places like state, zone, parliamentary constituency etc., members at each level and the leadership.

CMS will have one webpage for every place in the political hierarchy. As of now, the required levels are:

* Nation
* Region
* State
* Zone
* Loksabha Constituency
* Assembly Constituency
* Ward
* Polling Center
* Polling Booth

The system should be flexible enough to add more levels if there is a need. 

# Members

Members can added to the system in 2 ways. 

1. By adding a member explicitly by an admin
2. By applying for membership, which needs to be approved by someone with right permission.

Members can be added only at Polling Booth and Polling Center levels. Whether or not a new member can be added to a level is determined by some admin setting as it is not a good idea to hardcode levels in the code. For now, assume that members can be added at any level.

## Add Member

Here is a mockup of the add-member form.

![Add member form mockup](http://anandology.com/tmp/mockups/add-member.png)

If the voterID field is provided, it should be used to identify polling booth of the member and should be added as member at that polling booth. See [[VoterDB]] page for more details.

The location field should use google places autocomplete and the coordinates should be used to identify the polling booth/polling center.

There is system that provides location info from coordinates, but that provide resolution only up to loksabha constituencies. It need to be extended to support polling booth resolution. see [[Maps-Component]] for more details.

Who can add a member will be decided by the permission system, which is outlined below. For now, assume that anyone can add members. It'll be fixed once the permission system is built.

# Applying for membership.

The CMS should allow people to signup for membership. The membership application involves 3 steps.

1. Authenticating the person using facebook/google.

![Apply for membership - screen 1](http://anandology.com/tmp/mockups/apply-for-membership-1.png?2)

2. Filling the membership application.

![Apply for membership - screen 2](http://anandology.com/tmp/mockups/apply-for-membership-2.png?2)

3. Confirmation

![Apply for membership - screen 3](http://anandology.com/tmp/mockups/apply-for-membership-3.png?2)

Once a person applies for membership, the application data sits in a database table and will later be reviewed by admins, who can activate the membership.

# Committees

Each place can have one or more committees. Each committee is comprised of some members, each with a role. For example, there could be a Political Action Committee at every state with 'Convener', 'Co-conventer' roles in every loksabha constituency. 

Typically the national level, or state level decides what all committees  should be present at each level below it and what roles each committee should have. 

The CMS should provide interface to define structure of committees for levels below it and also setting committees at that level.

# Permission System

To be able to do any admin operation, we need to have at least one admin. This is especially required for bootstrapping. This will be done by specifying `ADMIN_USERS` setting in the application settings. 

    ADMIN_USERS = "someone@example.com,someone.else@example.com"

The people specified here will have permission to everything in the system.

The admin panel allows attaching a permission to each role in a committee. For example, the coordinator of Political Action Committee can have admin permission. When a permission is attached to a role, it applies only to places below the place where the committee is defined. 

There could be multiple permissions like:

* admin
* add-member
* delete-member
* approve-membership
* add-new-committees
* edit-committees
* etc.


# Audit Trials

The CMS should maintain audit trails of everything that is changing in the system.

