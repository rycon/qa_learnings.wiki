This page contains all that I've learned about SQL.

# Random notes
* select distinct will only return 1 record, this is useful if the data has multiple of the same value. This can be useful when getting the count of something, like the count of countries in the table, etc.
* ORDER BY sorts by ascending by default. You can also use multiple options for sorting, `ORDER BY Country ASC, CustomerName DESC;`. This will sort by Country, and then by CustomerName.
* 

# Breakdown Queries
Below is me breaking down queries I've used in at past companies. This is to help me understand what they've done. I didn't bother doing this for simple selects with and without where statements. 

```sql
-- find borer shift advance records by site
select bsa.id,bsa.borer_shift_production_id,bsa.distance,bsa.is_deleted,bsa."version",bsa.start_distance,bsa.end_distance
from ops.borer_shift_advance bsa
-- to find all borer shift advances for the site; must trace it down to shift table 
join ops.borer_shift_production bsp on bsa.borer_shift_production_id = bsp.id
join ops.borer_shift bs on bsp.borer_shift_id = bs.id
join ops.shift s on s.id = bs.shift_id 
where s.site_id = '6599161d-ab54-289a-0e17-c4c8551540ec' -- set site id
order by bsa.id; 
```
### Selecting Columns
The query starts by stating which columns will be returned from the `borer_shift_advance` table, aliased as `bsa`. This alias is useful to make the query easier to read. 

### Joining
The query uses the JOIN clause to connect related tables. This is needed to display the full dataset for the shift advances, as the data is across multiple tables.

The first JOIN links the `borer_shift_advance table` (aliased as bsa), with the `borer_shift_production table` (aliased as bsp). The join is done by matching the `borer_shift_production_id` field found on the `bsa` table with the `id` value found on the `bsp` table.

The second JOIN connects the `borer_shift_production` table (aliased as bsp), with the `borer_shift` table (aliased as bs). The join is made by matching the `borer_shift_id` field found in the `bsp` table with the `id` value found in the `bs` table.

The third JOIN connects the `borer_shift` table (aliased as bs), with the `shift` table (aliased as s). The join is completed by matching the `shift_id` found in the `bs` table with the `id` in the `s` table.

### Filtering Results
The WHERE clause is used to narrow the data returned in the query. In this example, we only want records that have the set `site_id`.

### Ordering the results
The ORDER BY clause is used to set the order the data is sorted. In this case, it's ordering by the `borer_shift_advance.id` value.