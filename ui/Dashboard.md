# Dashboard

The entry point into Groupease for an authenticated user.

* It should list all the Channels of which the current user is a member.
* It should allow navigating into one of the user's channels by clicking it.
* It should list all the Channel Invitations for which the current user is a recipient.
* It should allow the user to accept or reject each invitation.
* It should have a way to initiate browsing and requesting access to new channels.

I envision there being a Floating Action Button (FAB) in the bottom-right corner with a "+" on it.
Clicking the FAB would navigate to a channel directory.
For the layout of the channels and invitations, we could consider using material tabs: https://material.angular.io/components/tabs/examples
