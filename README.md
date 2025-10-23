# mongodb_5
1. В окере поднял монгу
2. Создал пользователя, настроил валидацию.
```
db.createUser({
  user: 'appuser',
  pwd: 'apppassword123',
  roles: [
    {
      role: 'readWrite',
      db: 'mydb'
    },
    {
      role: 'dbAdmin',
      db: 'mydb'
    }
  ]
});

db.createCollection('users', {
  validator: {
    $jsonSchema: {
      bsonType: 'object',
      required: ['username', 'email', 'createdAt'],
      properties: {
        username: {
          bsonType: 'string',
          description: 'must be a string and is required',
          minLength: 3,
          maxLength: 50
        },
        email: {
          bsonType: 'string',
          pattern: '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$',
          description: 'must be a valid email address and is required'
        },
        age: {
          bsonType: 'int',
          minimum: 0,
          maximum: 150,
          description: 'must be an integer between 0 and 150'
        },
        createdAt: {
          bsonType: 'date',
          description: 'must be a date and is required'
        },
        status: {
          enum: ['active', 'inactive', 'pending'],
          description: 'can only be one of the enum values'
        }
      }
    }
  },
  validationLevel: 'strict',
  validationAction: 'error'
});
```
Импортируем json 
```
docker cp /Users/leny/Downloads/titanic.json mongodb:/tmp/titanic.json
docker exec mongodb mongoimport -u appuser -p apppassword123 --authenticationDatabase mydb --db mydb --collection titanic --file /tmp/titanic.json
2025-10-23T14:21:06.210+0000	connected to: mongodb://localhost/
2025-10-23T14:21:06.229+0000	891 document(s) imported successfully. 0 document(s) failed to import.
```
создаем бекап, экспорт коллекции
```
docker exec mongodb mongodump -u appuser -p apppassword123 --authenticationDatabase mydb --db mydb --collection titanic --out /tmp/backup
2025-10-23T14:27:05.378+0000	writing mydb.titanic to /tmp/backup/mydb/titanic.bson
2025-10-23T14:27:05.380+0000	done dumping mydb.titanic (891 documents)
 leny@ilinleonid2  ~/Downloads  docker exec mongodb mongoexport -u appuser -p apppassword123 --authenticationDatabase mydb --db mydb --collection titanic --out /tmp/titanic_export.json --jsonArray
2025-10-23T14:28:14.995+0000	connected to: mongodb://localhost/
2025-10-23T14:28:15.014+0000	exported 891 records
```
