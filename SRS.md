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

## registration
* The user shall be able to register to the system easily with the main credentials: _username_ and _password_
* The user shall be able to enter other optional information like _age, gender, country, phone, short bio_
* The user shall be able to delete their account and information

## authentication
* The user shall login to the system once they correctly enter the credentials: _username_ and _password_
* The user shall be allowed within the system for a certain period of time. After a certain time, the user will be automatically logged out. 
* The user shall logout once they want to shut down the system

## community creation
* The user shall be able to create community with the following information: _community name, short description, community picture, rules, creation date_ 
* The user shall invite other users
* The user shall be able to get invitations in their profile
* The user shall be able to accept/decline invitations
* The community must have either public or private
* Private communities shall not expose the names of community members, posts, comments. 
* Private communities shall display title, description, number of community members, creation date, last active

## joining and leaving a community
* If the community is private, the join request for a user shall be sent to the moderator
* Moderator shall approve or decline join requests
* Moderator shall be notified via email about the pending requests
* If there are pending requests for over a week, then they shall be approved automatically
* The user shall be able to leave a community as they wish

## community moderation
* The user must be the owner of the community they created
* The user must transfer ownership before they delete their account
* The owner and the moderator shall be able to remove a community member if the community member does not comply with the community rules
* The owner and the moderator shall be able to assign moderator role to various members
* If the user is the only member of the community, then they shall be able to delete the community

## content posting
* The user shall be able to post content
* The user shall interact with a post with these features: like, comment
* The user must be the member of the community to post under that community
* The system must have a default template with the following fields: title, description, image
* The moderator shall be able to create post template with custom fields like location, link, etc.
* The posts must also have tags or labels
* The user shall be able to edit their posts
* The edited post shall have an indication

## content display
* The user shall see random posts from communities available in the system in the first login
* The user shall be prompted to be a part of the community or post content in the first login
* The user shall see random communities with the number of members indicated
* The user shall see a blend of most active and most recent communities
* The user shall be able to filter communities by most crowded, most recent, recently active, private/public etc.
* Upvoting and downvoting shall be active for posts

## abuse report
* The user shall report an abuse to the moderators if such is the case
* The moderators shall be able to view the abuse reports
* The moderators must respond to abuse reports and inform the reporter of the action taken

## search and navigation
* The user shall search for posts, communities
* The user shall filter by certain categories like post title, post description, post date, community name, community members