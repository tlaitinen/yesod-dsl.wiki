```
-- Version entity tracks who has changed data and when. 
-- It also enforces strict ordering for changes.  
entity Version {
    time UTCTime;
    userId UserId;
}

-- Versioned class is for all entities whose data changes should be stored 
class Versioned {
    activeId          Maybe ClassInstanceId;
    activeStartTime   Maybe UTCTime;
    activeEndTime     Maybe UTCTime;
    deletedVersionId  Maybe VersionId;
}

-- User entity works as an example of a versioned entity. 
entity User {
    -- fields declared in class Versioned will be added to User
    instance of Versioned;

    name Text;

    -- Checkmark field is used to support (partially) unique index
    -- on User's name. There may be deleted versions with the same 
    -- name which have the 'current' field set to Inactive.
    current Checkmark default CheckmarkActive;
    unique User current, name;
    deriving Typeable;
}

-- The essential parts of routes to support data versioning.
route /users/#UserId {
    delete {
        require User as u where u.id = $1
            and u.id in hasWritePerm(userContentId);
        versionId <- insert Version from {
            time = now(),
            userId = $auth.id
        };
        update User identified by $1 with {
            deletedVersionId = versionId,
            current = CheckmarkInactive,
            activeEndTime = now()
        };
    }
    put {
        versionId <- insert Version from {
            time = now(),
            userId = $auth.id
        };
        u <- get User identified by $1;
        insert User from u {
            activeId = $1,
            activeEndTime = now(),
            current = CheckmarkInactive,
            deletedVersionId = versionId
        };

        update User identified by $1 with {
            name                  = $request.name,
            activeStartTime       = now()
        };
    }
}
route /users {
    post {
        insert User from {
            name                  = $request.name,
            activeStartTime       = now()
        };
    }
}
```



