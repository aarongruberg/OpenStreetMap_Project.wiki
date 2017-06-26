### Problems with chain businesses
<p>Chain businesses such as Martha & Bros. and Peet's Coffee used multiple naming conventions.  Having these businesses in the listed in the same format would make queries involving them more accurate.  This would be helpful when looking up unique business names for cafes.</p>

``` Python
QUERY = """
SELECT DISTINCT Both.value
from (SELECT Nodes_Tags.value
from Nodes_Tags
where Nodes_Tags.id in (SELECT id from Nodes_Tags where value = 'cafe') and Nodes_Tags.key = 'name'
UNION
SELECT Ways_Tags.value
from Ways_Tags
where Ways_Tags.id in (SELECT id from Ways_Tags where value = 'cafe') and Ways_Tags.key = 'name')
as Both;"""
```
```
73                Martha & Bros. Coffee
74        Martha & Bros. Coffee Company
75          Martha and Bros. Coffee Co.
```
```
90                    Peet's Coffe& Tea
91                        Peet's Coffee
92                  Peet's Coffee & Tea
93                         Peets Coffee
```

<p>A list of expected business names for known chain businesses could be created and a regular expression could be used to match businesses names to the names in the expected list.  This would be similar to auditing the street names.  An improvement on this approach would be to audit all of the restaurants for multiple locations with different names.  This solution would be more general but also more difficult because the auditing script would need to identify which groups of listings should have the same name.  This would probably involve regular expressions based on matching the first two or three elements in each name.</p>