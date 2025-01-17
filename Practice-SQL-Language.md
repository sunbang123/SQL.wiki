25-01-17
```sqlite
-- Data Definition Language (DDL)
/*
*/

CREATE TABLE movies (
	title,
	released,
	overview,
	rating,
	director
);

DROP TABLE movies;

-- Data Multifination Language (DML)

INSERT INTO movies VALUES (
	'The Godfather',
	1980,
	'The best movie in the world',
	10,
	'F.F.C'
);
```