# Entities

Resource objects utilized by the server to store user data.

* [[Member]] — Member of the organization.
  * [Verification Code](Member#verification-code) — University affiliation verification codes generated for members.
  * [Connected Service](Member#connected-service) — External services connected to the member's account
* [[Event]] — Social activities hosted for members of the organization to attend.
  * [Attendee](Event#attendee) — A member and their respective participation status for an event.
* [[Fine]] — Members are fined $350 for saying "awoo" or some derivative in an affiliated group chat / server.
* [[Invite Link]] — Links to join group chats, servers, and other platforms are centrally managed.
* [[Quote]] — A message sent in a group chat or server saved for posterity.
* [[Summons]] — Members can be summoned to a group chat / server channel when a specified word is said within it. Inspired by the film Beetlejuice.