```
-- this empty class is used to add references to all entities 
-- that are instances of Restricted in the entity UserGroupContent
class Restricted {
}

entity UserGroupContent {
    userGroupId UserGroupId;
    -- this field is expanded to as many fields as there are entities
    -- that are instance so Restricted.
    contentId Maybe RestrictedId;
}

entity UserGroup {
    instance of Restricted;
    name Text;
}

enum UserGroupMode = ReadOnly | ReadWrite;

-- UserGroupItem means that the referenced User has either 
-- a read-only or read-write permission to all Restricted
-- content in the referenced UserGroup.  
entity UserGroupItem {
    userGroupId UserGroupId;
    userId UserId;
    mode UserGroupMode;
}

entity User {
    instance of Restricted;
    name Text;
    deriving Typeable;
}

-- We define the subqueries hasReadPerm and hasWritePerm
-- for convenience to check the ACL in route handlers.

define hasReadPerm(field) =
    select ugc.{field} from UserGroupContent as ugc
    where exists
        (select from UserGroup as ug
         inner join UserGroupItem as ugi
         on ug.id = ugi.userGroupId
         where ugi.userId = $auth.id
         and (not (ugc.{field} is Nothing))
         and ug.id = ugc.userGroupId);

define hasReadPerm(field) =
    select ugc.{field} from UserGroupContent as ugc
    where exists
        (select from UserGroup as ug
         inner join UserGroupItem as ugi
         on ug.id = ugi.userGroupId
         where ugi.userId = $auth.id 
         and ugi.mode = UserGroupMode.ReadWrite
         and (not (ugc.{field} is Nothing))
         and ug.id = ugc.userGroupId);

-- the following routes illustrate how access to UserGroup
-- and User entities can be restricted.

route /usergroups {
    get {
        -- returns UserGroups that the authenticated user
        -- has read permission
        select ug.id, ug.* from UserGroup as ug
            where ug.id in hasReadPerm(userGroupContentId)
            order by ug.name asc;
    }
}

route /usergroups/#UserGroupId {
    put {
        -- the UserGroup is updated only if the authenticated
        -- user has write permission.

        require UserGroup as ug where ug.id = $1 and
            ug.id in hasWritePerm(userGroupContentId);
        update UserGroup identified by $1;
    }
}

route /users {
    get {
        select u.id, u.* from User as u
            where u.id in hasReadPerm(userContentId)
            order by u.name asc;
    }
}

route /usergroups/#UserGroupId {
    put {
        require User as u where u.id = $1 and
            u.id in hasWritePerm(userContentId);
        update User identified by $1;
    }
}

```

