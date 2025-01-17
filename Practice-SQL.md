25-01-17

<details><summary>Create Table and Set Constraint</summary>

```sqlite
-- Data Definition Language (DDL)
/*
*/

SELECT sqlite_version();

CREATE TABLE movies (
	title TEXT UNIQUE NOT NULL,
	released INTEGER NOT NULL,
	overview TEXT NOT NULL,
	rating REAL NOT NULL,
	director TEXT,
	for_kids INTEGER NOT NULL DEFAULT 0
	--poster BLOB
) STRICT;

DROP TABLE movies;

-- Data Multifination Language (DML)

INSERT INTO movies VALUES 
	('The Godfather',1980,'The best movie in the world',10,'F.F.C',15),
	('1984',1983, 'super good', 10, 'dont know',13);
	
INSERT INTO movies
	(title, rating)
VALUES
	('The Lord of The Rings', -10),
	('Dune: Part One', -10),
	(9.8, 9.9),
	(NULL, NULL);
	
INSERT INTO movies
	(title, rating, released, overview)
VALUES
	('The Lord of The Rings', -10, -100, 'Rings and hobbits'),
	('Dune: Part One', -10, -100, 'Sand');

```

</details>
