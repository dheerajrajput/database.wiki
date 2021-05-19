### Database Interview Questions

### How to delete duplicate records in database.

- This works

- DELETE dupes
 FROM MyTable dupes, MyTable fullTable
WHERE dupes.dupField = fullTable.dupField 
AND dupes.secondDupField = fullTable.secondDupField 
AND dupes.uniqueField > fullTable.uniqueField

- There is one more way is to get MIN(ROWID) using group and delete rest of the records but this does not work with all of the DBs like DB2.
  DB2 does not allow row id in group by clause.