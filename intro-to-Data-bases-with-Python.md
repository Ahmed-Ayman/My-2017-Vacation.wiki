here are some notes from [the course](https://classroom.udacity.com/courses/ud197)

- a Data base at least one table.
- for each data in the table ..it has data type each row has a meaning.
- with related tables .. we join them to get sense of one of the tables that depend on the other.
- there has to be some sort of *unique column*.
- the joins again : we use them to do some aggregation [collection of data according to some criteria].

## [data types in SQL](http://www.postgresql.org/docs/9.4/static/datatype.html)
### Text and string types
* text — a string of any length, like Python str or unicode types.
* char(n) — a string of exactly n characters.
* varchar(n) — a string of up to n characters.

### Numeric types
* integer — an integer value, like Python int.
* real — a floating-point value, like Python float. Accurate up to six decimal places.
* double precision — a higher-precision floating-point value. Accurate up to 15 decimal places.
* decimal — an exact decimal value.

### Date and time types
* date — a calendar date; including year, month, and day.
* time — a time of day.
* timestamp — a date and time together.

- to check equality  we need just one equal mark.
- conditions : `where not (col1 ='x' and/or col2 ='y') ; ` less or greater  >=  <= .
an example 

animals

This table lists individual animals in the zoo. Each animal has only one row. There may be multiple animals with the same name, or even multiple animals with the same name and species.

name — the animal's name (example: 'George')

species — the animal's species (example: 'gorilla')

birthdate — the animal's date of birth (example: '1998-05-18')

diet

This table matches up species with the foods they eat. Every species in the zoo eats at least one sort of food, and many eat more than one. If a species eats more than one food, there will be more than one row for that species.

species — the name of a species (example: 'hyena')

food — the name of a food that species eats (example: 'meat')

taxonomy

This table gives the (partial) biological taxonomic names for each species in the zoo. It can be used to find which species are more closely related to each other evolutionarily.

name — the common name of the species (e.g. 'jackal')

species — the taxonomic species name (e.g. 'aureus')

genus — the taxonomic genus name (e.g. 'Canis')

family — the taxonomic family name (e.g. 'Canidae')

t_order — the taxonomic order name (e.g. 'Carnivora')


ordernames

This table gives the common names for each of the taxonomic orders in the taxonomy table.

t_order — the taxonomic order name (e.g. 'Cetacea')

name — the common name (e.g. 'whales and dolphins')

``` sql

The SQL for it

create table animals (  
       name text,
       species text,
       birthdate date);

create table diet (
       species text,
       food text);  

create table taxonomy (
       name text,
       species text,
       genus text,
       family text,
       t_order text); 

create table ordernames (
       t_order text,
       name text);
```

#### you can get MAX(column) from table 0- 9  or a-z.
#### you can limit the query ... limit 10;
#### you can order by column ... order by birthdate.  DESC  descending.
#### offset used with a limit to get set of the limited data ... `select name from animals order by name limit 10 offset 20; ` will return the elements from 21 30. 
limit  : how many to return 

offset : how many to skip.

#### mapping:  select species, min(birthdate) from animals group by species;
or group by birthdate. (the minimum)

### count(*) : finding the length
