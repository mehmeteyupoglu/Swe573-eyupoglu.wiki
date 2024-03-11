# Requirements
The requirements will be based on the following main functionalities

- registration
- authentication
- community creation
- joining and leaving a community
- community moderation
- content posting
- content display
- abuse report
- search and navigation

=== Registration ===
* FR-1: The user shall be able to register to the system easily with the main credentials: _username_ and _password_
* FR-2: The user shall be able to enter other optional information like _age, gender, country, phone, short bio_
* FR-3: The user shall be able to delete their account and information

=== Authentication ===
* FR-4: The user shall login to the system once they correctly enter the credentials: _username_ and _password_
* FR-5: The user shall be allowed within the system for a certain period of time. After a certain time, the user will be automatically logged out.
* FR-6: The user shall logout once they want to shut down the system

=== Community Creation ===
* FR-7: The user shall be able to create a community with the following information: _community name, short description, community picture, rules, creation date_
* FR-8: The user shall invite other users
* FR-9: The user shall be able to get invitations in their profile
* FR-10: The user shall be able to accept/decline invitations
* FR-11: The community must have either public or private
* FR-12: Private communities shall not expose the names of community members, posts, comments.
* FR-13: Private communities shall display title, description, number of community members, creation date, last active

=== Joining and Leaving a Community ===
* FR-14: If the community is private, the join request for a user shall be sent to the moderator
* FR-15: Moderator shall approve or decline join requests
* FR-16: Moderator shall be notified via email about the pending requests
* FR-17: If there are pending requests for over a week, then they shall be approved automatically
* FR-18: The user shall be able to leave a community as they wish

=== Community Moderation ===
* FR-19: The user must be the owner of the community they created
* FR-20: The user must transfer ownership before they delete their account
* FR-21: The owner and the moderator shall be able to remove a community member if the community member does not comply with the community rules
* FR-22: The owner and the moderator shall be able to assign a moderator role to various members
* FR-23: If the user is the only member of the community, then they shall be able to delete the community

=== Content Posting ===
* FR-24: The user shall be able to post content
* FR-25: The user shall interact with a post with these features: like, comment
* FR-26: The user must be a member of the community to post under that community
* FR-27: The system must have a default template with the following fields: title, description, image
* FR-28: The moderator shall be able to create a post template with custom fields like location, link, etc.
* FR-29: The posts must also have tags or labels
* FR-30: The user shall be able to edit their posts
* FR-31: The edited post shall have an indication

=== Content Display ===
* FR-32: The user shall see random posts from communities available in the system on the first login
* FR-33: The user shall be prompted to be a part of the community or post content on the first login
* FR-34: The user shall see random communities with the number of members indicated
* FR-35: The user shall see a blend of most active and most recent communities
* FR-36: The user shall be able to filter communities by most crowded, most recent, recently active, private/public, etc.
* FR-37: Upvoting and downvoting shall be active for posts

=== Abuse Report ===
* FR-38: The user shall report an abuse to the moderators if such is the case
* FR-39: The moderators shall be able to view the abuse reports
* FR-40: The moderators must respond to abuse reports and inform the reporter of the action taken

=== Search and Navigation ===
* FR-41: The user shall search for posts, communities
* FR-42: The user shall filter by certain categories like post title, post description, post date, community name, community members
