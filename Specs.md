
# Political Structure

The CMS should capture the political structure of the party, including the hierarchy of places like state, zone, parliamentary constituency etc., members at each level and the leadership.

# Members

Members can added to the system in 2 ways. 

1. By adding a member explicitly by an admin
2. By applying for membership, which needs to be approved by someone with right permission.

Members can be added only at Polling Booth and Polling Center levels. Whether or not a new member can be added to a level is determined by some admin setting as it is not a good idea to hardcode levels in the code. For now, assume that members can be added at any level.

## Add Member

Here is a mockup of the add-member form.

![Add member form mockup](http://anandology.com/tmp/mockups/add-member.png)

If the voterID field is provided, it should be used to identify polling booth of the member and should be added as member at that polling booth. See VoterDB section below.

The location field should use google places autocomplete and the coordinates should be used to identify the polling booth/polling center.

There is system that provides location info from coordinates, but that provide resolution only up to loksabha constituencies. It need to be extended to support polling booth resolution. see [[Maps-Component]] for more details.

Who can add a member will be decided by the permission system, which is outlined below. For now, assume that anyone can add members. It'll be fixed once the permission system is built.

# Applying for membership.

The CMS should allow people to signup for membership. The membership application involves 3 steps.

1. Authenticating the person using facebook/google.

![Apply for membership - screen 1](http://anandology.com/tmp/mockups/apply-for-membership-1.png)

2. Filling the membership application.

![Apply for membership - screen 2](http://anandology.com/tmp/mockups/apply-for-membership-2.png)

3. Confirmation

![Apply for membership - screen 3](http://anandology.com/tmp/mockups/apply-for-membership-3.png)

Once a person applies for membership, the application data sits in a database table and will later be reviewed by admins, who can activate the membership.

# Committees

Each place can have one or more committees. Each committee is comprised of some members, each with a role. For example, there could be a Political Action Committee at every state with 'Convener', 'Co-conventer' roles. 

TODO

# Permission System

TODO