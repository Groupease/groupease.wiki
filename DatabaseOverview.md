# Database
## Tables
### UserProfile
Stores high level information about a Groupease user across the application. A user is stored once in this table.
### Member
Stores per-channel information about a Groupease user. A user will have a row for each channel that he is a member of. The member table also tracks if the user is a channel owner.
### Channel
Stores information about a channel (course section or similar). Most other tables relate back to this one
### ChannelGroup
Stores information about a group being formed in a channel
### GroupMember
Many-to-many join table to connect groups and members (assumes members can join multiple groups in a channel)
### ChannelInvitations
Stores invitations to join a channel sent to a User
### ChannelJoinRequests
Stores requests to join a channel received from a User
### GroupInvitations
Stores invitations to join a group sent to a Member of the same channel
### GroupJoinRequests
Stores requests to join a group received from a Member of the same channel