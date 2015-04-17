Support code in another Haskell module:
```haskell
module Handler.ACL where
import Prelude
import Database.Esqueleto
import Handler.Generated.Internal
import Handler.Generated.Enums

hasReadPermMaybe :: (UserGroupContentContentIdField e, PersistField (Maybe (Key e))) => SqlExpr (Database.Esqueleto.Value (Key User)) -> SqlExpr (Database.Esqueleto.Value (Maybe (Key e))) -> SqlExpr (Database.Esqueleto.Value Bool)
hasReadPerm aId fld = exists $ from $ \ugc -> do
    where_ $ fld ==. ugc ^. (userGroupContentContentIdField fld)
    where_ $ exists $ from $ \(ug`InnerJoin` ugi) -> do
        on $ ug ^. UserGroupId ==. ugi ^. UserGroupItemUserGroupId
        where_ $ ugi ^. UserGroupItemUserId ==. aId
        where_ $ not_ $ isNothing $ ugc ^. (userGroupContentContentIdField fld)
        where_ $ ugi ^. UserGroupItemDeletedVersionId `is` nothing
        where_ $ ug ^. UserGroupId ==. ugc ^. UserGroupContentUserGroupId
        where_ $ isNothing $ ugc ^. UserGroupContentDeletedVersionId
    
hasReadPerm :: (UserGroupContentContentIdField e, PersistField (Key e))
        => SqlExpr (Database.Esqueleto.Value (Key User)) -> SqlExpr (Database.Esqueleto.Value (Key e)) -> SqlExpr (Database.Esqueleto.Value Bool)
hasReadPerm aId fld = hasReadPermMaybe aId (just fld)

hasWritePerm :: (UserGroupContentContentIdField e, PersistField (Key e))
    => SqlExpr (Database.Esqueleto.Value (Key User)) -> SqlExpr (Database.Esqueleto.Value (Key e)) -> SqlExpr (Database.Esqueleto.Value Bool)
hasWritePerm aId fld'= let fld = just fld' in exists $ from $ \ugc -> do
    where_ $ fld ==. ugc ^. (userGroupContentContentIdField fld)
    where_ $ exists $ from $ \(ug`InnerJoin` ugi) -> do
        on $ ug ^. UserGroupId ==. ugi ^. UserGroupItemUserGroupId
        where_ $ ugi ^. UserGroupItemUserId ==. aId
        where_ $ ugi ^. UserGroupItemMode ==. val UserGroupModeReadWrite
        where_ $ not_ $ isNothing $ ugc ^. (userGroupContentContentIdField fld)
        where_ $ ugi ^. UserGroupItemDeletedVersionId `is` nothing
        where_ $ ug ^. UserGroupId ==. ugc ^. UserGroupContentUserGroupId
        where_ $ isNothing $ ugc ^. UserGroupContentDeletedVersionId
```


```
import Handler.ACL (hasReadPerm, hasWritePerm);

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

-- the following routes illustrate how access to UserGroup
-- and User entities can be restricted.

route /usergroups {
    get {
        -- returns UserGroups that the authenticated user
        -- has read permission
        select ug.id, ug.* from UserGroup as ug
            where hasReadPerm $auth.id ug.id
            order by ug.name asc;
    }
}

route /usergroups/#UserGroupId {
    put {
        -- the UserGroup is updated only if the authenticated
        -- user has write permission.

        require UserGroup as ug where ug.id = $1 and
            hasWritePerm $auth.id ug.id;
        update UserGroup identified by $1;
    }
}

route /users {
    get {
        select u.id, u.* from User as u
            where hasReadPerm $auth.id u.id
            order by u.name asc;
    }
}

route /usergroups/#UserGroupId {
    put {
        require User as u where u.id = $1 and
            hasWritePerm $auth.id u.id;
        update User identified by $1;
    }
}

```