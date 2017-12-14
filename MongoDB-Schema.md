# New Schema

## General pattern

```js
key1: string (or number)
key2: string (or number)
... (other keys)
info: json
```

The fields needed to identify a record/document will be defined explicitly (key1, key2, ...), everything else goes into ‘info’ json object, which can change over time and be as detailed as we want. 

# Old Schema
Fields to Record:

UserRecord:
1. UserID
2. Email Address
3. CreatedOn

SessionRecord:
1. SessionID
2. CreatedOn

ActionRecord:
1. Tab ID
2. URL
3. Type
4. Time
5. EndTime
6. Favicon
7. Image
8. Seen

Proposed Schema:

	{
	   _id: UserID
	   fullname: UserName, 
	   email: EmailAddress,
	   createdOn: AccountCreateDate,
	   sessions: [	
		  {
			 sid: SessionId,
			 dateCreated: DATE_TIME,
			 tabid: TabID,
			 url: TabUrl,
			 type: TabType,
			 startTime: StartTime,
			 endTime: EndTime,
			 favicon: FaviconURL,
			 image: FeaturedImage,
			 seen: SeenRecord
			 
		  },
		  {
			 sid: SessionId,
			 dateCreated: DATE_TIME,
			 tabid: TabID,
			 url: TabUrl,
			 type: TabType,
			 startTime: StartTime,
			 endTime: EndTime,
			 favicon: FaviconURL,
			 image: FeaturedImage,
			 seen: SeenRecord
			 
		  },
	   ]
	}

Reference Learning:
https://www.tutorialspoint.com/mongodb/mongodb_data_modeling.htm
https://docs.mongodb.com/manual/applications/data-models/