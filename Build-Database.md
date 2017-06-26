# Creating a SQL Database

<p>I created my sql database "mission_district.db" from the command prompt:</p>

``` 
    cd \
    cd sqlite_windows
    sqlite3 mission_district
```
<p>I put the csv files in the sqlite_windows folder and used the following commands to import them:</p>

```
    sqlite> CREATE TABLE TableName(column1 datatype, ...);
    sqlite> .mode csv
    .import file.csv TableName
```

### File Sizes

```
   mission_district.osm.............115 MB
   mission_district.db..............66.5 MB
   nodes.csv........................46 MB
   nodes_tags.csv...................1.43 MB
   ways.csv.........................3.89 MB
   ways_nodes.csv...................16.8 MB
   ways_tags.csv....................5.10 MB
```

# Data Overview
### Find the number of chosen business i.e. "cafe"  
<p>I used UNION to combine the results of two columns where each column was a subquery of amenities from the Nodes_Tags and Ways_Tags tables.</p>

``` Python
QUERY = """
SELECT COUNT(DISTINCT Both.value)
from (SELECT Nodes_Tags.value
from Nodes_Tags
where Nodes_Tags.id in (SELECT id from Nodes_Tags where value = 'cafe') and Nodes_Tags.key = 'name'
UNION
SELECT Ways_Tags.value
from Ways_Tags
where Ways_Tags.id in (SELECT id from Ways_Tags where value = 'cafe') and Ways_Tags.key = 'name')
as Both;"""
```
<p>140</p>

### Number of Ways

``` Python
QUERY = """
SELECT COUNT(DISTINCT Ways.id)
from Ways;"""
```
<p>60051</p>

### Number of Nodes

``` Python
QUERY = """
SELECT COUNT(DISTINCT Nodes.id)
from Nodes;"""
```
<p>569337</p>

### Number of Unique Users

``` Python
QUERY = """
SELECT COUNT(DISTINCT total.uid)
from 
(SELECT Nodes.uid
from Nodes
UNION SELECT Ways.uid
from Ways) as total;""" 
```
<p>544</p>

### Top 10 Cuisines
<p>I excluded 'coffee_shop', 'ice_cream' and 'juice' so I could limit my search to savory food.</p>

``` Python
QUERY = """
SELECT both.value, COUNT(both.value)
from (SELECT *
from Nodes_Tags
where Nodes_Tags.key = 'cuisine'
UNION
SELECT *
from Ways_Tags
where Ways_Tags.key = 'cuisine') as both
GROUP BY both.value
HAVING COUNT(both.value) > 1
AND both.value != 'coffee_shop' 
AND both.value != 'ice_cream'
AND both.value != 'juice' 
ORDER BY COUNT(both.value)
DESC
limit 10;"""
```
```
          0   1
0   mexican  48
1     pizza  31
2  japanese  26
3  american  25
4      thai  24
5   chinese  19
6    burger  16
7   italian  15
8  sandwich  15
9    indian  11
```


### Top 10 Amenities

``` Python
QUERY = """
SELECT both.value, COUNT(both.value)
from (SELECT *
from Nodes_Tags
where Nodes_Tags.key = 'amenity'
UNION
SELECT *
from Ways_Tags
where Ways_Tags.key = 'amenity') as both
GROUP BY both.value
HAVING COUNT(both.value) > 1
ORDER BY COUNT(both.value)
DESC
limit 10;"""
```

```
                  0    1
0        restaurant  454
1           parking  171
2              cafe  162
3          post_box  142
4             bench  134
5   bicycle_parking  119
6            school   98
7  place_of_worship   95
8               bar   85
9       car_sharing   74
```

### First 10 Mexican Restaurants added

``` Python
QUERY = """
SELECT DISTINCT Both.value, Both.timestamp
from (SELECT Nodes_Tags.value, Nodes.timestamp
from Nodes_Tags
JOIN Nodes
ON Nodes_Tags.id = Nodes.id
where Nodes_Tags.id in (SELECT id from Nodes_Tags where value = 'mexican') and Nodes_Tags.key = 'name'
UNION
SELECT Ways_Tags.value, Ways.timestamp
from Ways_Tags
JOIN Ways
ON Ways_Tags.id = Ways.id
where Ways_Tags.id in (SELECT id from Ways_Tags where value = 'mexican') and Ways_Tags.key = 'name')
as Both
order by both.timestamp asc
limit 10;"""
```

```
0     Green Chile Kitchen  2012-03-04T01:42:38Z\r
1                Papalote  2012-06-07T18:06:52Z\r
2  Papalote Mexican Grill  2012-09-24T04:22:46Z\r
3      La Taqueria Menudo  2012-12-07T09:52:10Z\r
4                 El Faro  2012-12-18T20:09:56Z\r
5               Padrecito  2013-04-22T16:42:58Z\r
6             La Tortilla  2013-05-27T00:45:09Z\r
7    Zapata Mexican Grill  2013-05-27T01:31:14Z\r
8          Puerto Allegre  2013-12-19T08:14:37Z\r
9               Gallardos  2013-12-25T19:32:34Z\r
```

