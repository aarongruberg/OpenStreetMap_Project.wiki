### Problems Encountered
<p>After examining the csv files written from data.py I noticed the following problems:</p>
<li>Overabbreviated street names ("Mision st.")</li>
<li>Inconsistent Postal Codes</li>
<li>Special Characters in Street Names</li>

### Writing the csv Files
<p>I used the data.py script I completed in an Udacity quiz to read the xml tags and organize them by 'nodes' and 'ways.'  The original osm file was written into 5 csv files:</p>  

<p>The attributes of the 'node' tags were written to a file called nodes.csv.  These attributes were the id, lat and lon coordinates, timestamp, user id and changeset for a particular node.</p>

<p>The attributes of the tags nested within a node were written to a file called nodes_tags.csv.  These attributes were the id, key, value, and type for that particular node.  Some of these keys were: "name", "amenity", "addr:street" and the corresponding values were: "The Page", "pub", "Divisadero Street."</p>

<p>The attributes of the 'way' tags were placed in a file called ways.csv and held the same categories as the nodes.csv file.</p>

<p>The 'way' tags contained two sub tags 'nd' and 'tag.'  The attributes in the 'nd' tags were written to a file called ways_nodes.csv and contained the tag's id, the id of the node it corresponds to, and the position of the tag.  The attributes in the 'tag' tags were written to a file called ways_tags.csv and contained the id, key, value, and type for that tag.</p>