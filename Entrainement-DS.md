## Entrainement pour le DS

Ces questions visent à vous donner une idée des questions du Devoir Surveillé. Pour chaque exercice, j'ai mis 2 exemples de questions. Celà ne reflète en rien le nombre de question du DS. Il s'agit juste d'un échantillon assez représentatif de ce que vous pourrez avoir. 

**Rappel**: Relisez les Diapos et eventuellement vos notes sur les cours [Intro et Mongo](https://github.com/nosql-esigelec/inge3a_24/blob/main/courses/intro-to-nosql-mongo.pdf) et [Neo4j](https://github.com/nosql-esigelec/inge3a_24/blob/main/courses/intro-to-nosql-neo4j.pdf)

### 1. QCM

1. Quel est le principal avantage des bases de données NoSQL par rapport aux bases de données relationnelles ?
   - a) Moins de flexibilité
   - b) Dépendance forte aux schémas
   - c) Meilleure gestion des transactions
   - d) Capacité à gérer de grandes quantités de données non structurées

2. Que signifie BASE ?
   - a) Basically Available, Scalable, Efficient 
   - b) Basically Available, Soft sharded, Eventually consistent
   - c) Basically Available, Soft state, Eventually consistent
   - d) Basically Atomic, Soft state, Eventually consistent

### 2. Questions de cours

1. Expliquez les différences entre les modèles de déploiement on-premise, cloud, et Database as a Service (DBaaS) pour les bases de données.

2. Comment les "Write Concerns" dans MongoDB affectent-ils la performance et la fiabilité des transactions ? Donnez des exemples.

### 3. Exercices

#### a. MongoDB

1. Complétez la requête suivante pour trouver tous les utilisateurs ayant un nombre de transactions supérieur à 50. `db.customers.find({transactions_count: #a-completer})`

2. Expliquez ce que fait la requête suivante et pourquoi elle pourrait être utilisée : `db.customers.aggregate([{ $group: { _id: "$country", total: { $sum: 1 } } }])`

#### b. Neo4j

1. Expliquez ce que fait la requête suivante et pourquoi elle pourrait être utile : `MATCH (a:Author)-[:WROTE]->(b:Book) RETURN a.name, count(b)`

2. Expliquez la différence en termes de performance entre ces deux requêtes et pourquoi : 
   - a) `MATCH (p:Person)-[:LIKES]->(m:Movie) WHERE p.name = 'Tom' RETURN m.title`
   - b) `MATCH (p:Person {name: 'Tom'})-[:LIKES]->(m:Movie) RETURN m.title`

