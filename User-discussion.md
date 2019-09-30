# User and Groups

## Questions to drive the discussion and the implementation

Respond by [Y]es or [N]o

 - A user can create a group and add/remove members?
 - A user should have a special role (like group/nuvla-group-creators) to be allowed 
   to create a group and add/remove members?
 - A user can accept or decline an invitation to be a member of a group?
 - By default a user is not visible to others?
 - A user decide who can see it? How a group creator can find this user? RAW uuid, existing email, user alias 
 - A user can create choose an alias to be visible to everyone or less (ACL) with this alias?
 - A user should be visible to group members to which he belong? How to do that?

## User thoughts by Cal
~~The latest version of Nuvla **disallows** the listing of users by normal users.~~ (This commit have been reverted because it's not a full solution [Khaled]). Because of this there is no longer a mechanism by which a user's id, e.g. _user/a2a176aa-310f-4078-be0c-708dec65bae8_ can be mapped to a human-friendly name. Consequently, the UI (and other clients) cannot search for users based on friendly names and all user ids (except the user's own) will appear as raw ids.

This page describes a possible implementation that would allow the UI and other clients to find aliases (or display names) for users. 

### Implementation

The primary change is extending the user resource with `add-alias` and `remove-alias` actions. These actions would add/remove a user-identifier resource that maps an alias to a user id.

The `add-alias` action can: 

 - Verify that at most one alias will exist for a user, avoiding squatting of large numbers of alias.
 - Enforce that the alias meets certain conditions (e.g. only letters).
 - Automatically add a prefix (e.g. "alias:") to avoid conflicts with defined authentication methods.
 - Ensure that the given user id is exactly the one requesting the alias.

The only information available to other users is at most the alias and associated user id. Moreover, this process would be intrinsically "opt-in" and would allow the user to "opt-out" at any time.

To find an alias, the UI (or another client) can search the user-identifier collection with the filter "parent='user/uuid' and identifier^='alias:'". This would return at most one document.

The `remove-alias` would delete the user-identifier resource that provides the user's alias. 

As the identifier in a user-identifier resource cannot be edited, an "update-alias" action would be the sequence of remove and add actions. This could either be done by the clients or implemented as a third action.

### Comments

 - The user-identifier collection is a sensitive resource, deeply involved in the authentication process. Consequently, normal users should never be able to add documents to the collection directly.
 - Uniqueness of the alias is "for free" because the user-identifier resource guarantees this.
 - This proposal doesn't prevent someone from using a misleading alias (but there's no general algorithm for that anyway). 
 - The proposal would not allow arbitrary changes to the ACL. The user-identifier alias would be visible to "group/nuvla-user"; making these visible only to certain (user) groups would be difficult and error-prone. 

