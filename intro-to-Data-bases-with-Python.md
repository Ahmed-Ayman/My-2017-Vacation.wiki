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

``` sql
The SQL for it
And here are the SQL commands that were used to create those tables. We won't cover the create table command until lesson 4, but it may be interesting to look at:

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