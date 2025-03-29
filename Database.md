Créer et remplir le fichier `.env` à la racine :

```env
MYSQL_ROOT_PASSWORD=YOUR_MYSQL_ROOT_PASSWORD
MYSQL_DATABASE=YOUR_MYSQL_DATABASE_NAME
```

Les variables sont utilisées dans `server/database/client.ts` :

```typescript
const { MYSQL_ROOT_PASSWORD, MYSQL_DATABASE } = process.env;

import mysql from "mysql2/promise";

const client = mysql.createPool(
  `mysql://root:${MYSQL_ROOT_PASSWORD}@database:3306/${MYSQL_DATABASE}`,
);

export default client;
```

Créer une table dans `src/database/schema.sql` :

```sql
create table item (
  id int unsigned primary key auto_increment not null,
  title varchar(255) not null,
  user_id int unsigned not null,
  foreign key(user_id) references user(id)
);
```

Insérer des données dans `src/database/schema.sql` :

```sql
insert into item(id, title, user_id)
values
  (1, "Stuff", 1),
  (2, "Doodads", 1);
```
