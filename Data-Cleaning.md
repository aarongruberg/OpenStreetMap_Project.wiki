### Auditing Street Names
<p>I began by auditing the data to look for problems.  I used three functions to view all of the street names so I could see which naming conventions were used such as "ln" or "lane".  The first function checks if the element that has been passed to it is a street name.</p>

``` Python
def is_street_name(elem):
    return (elem.attrib['k'] == "addr:street")

```
<p>The audit_street_type() function takes in a dictionary "street_types" and a street name.  It uses a regular expression to check if the street type is in a list of expected street types.  If the street type is not in the list, it is added to the dictionary "street_types" where the key is a particular street type and the value is a set of all the names that have that type.</p>

``` Python
street_type_re = re.compile(r'\b\S+\.?$', re.IGNORECASE)

expected = ["Street", "Avenue", "Boulevard", "Drive", "Court", "Place", "Square", "Lane", "Road", 
            "Trail", "Parkway", "Commons"]

def audit_street_type(street_types, street_name):
    m = street_type_re.search(street_name)
    if m:
        street_type = m.group()
        if street_type not in expected:
            street_types[street_type].add(street_name)
```

<p>The audit() function iteratively parses the tag elements nested within the "node" or "way" tags, and calls the is_street_name() and audit_street_type() functions.  This prints a dictionary of street types and the set of names for each type.  I used the resultant street types dictionary to decide which street names I wanted to fix.</p>

``` Python
def audit(osmfile):
    street_types = defaultdict(set)
    for event, elem in ET.iterparse(osmfile, events=("start",)):

        if elem.tag == "node" or elem.tag == "way":
            for tag in elem.iter("tag"):
                if is_street_name(tag):
                    audit_street_type(street_types, tag.attrib['v'])
    print street_types
    return street_types
```

### Fixing Street Names

<p>After auditing, I created the mapping dictionary to be used when updating street names.</p>

```Python
mapping = {"St" : "Street", "St." : "Street"}
```
<p>The update_name() function takes in a name and mapping dictionary.  Then it uses the same regular expression from earlier to check if the street name has same type as any of the keys in the mapping dictionary.  If there is a match, the name is updated to have the type "Street."</p>

```Python
def update_name(name, mapping):

    # YOUR CODE HERE
    m = street_type_re.search(name)
    if m:
        street_type = m.group()
        if street_type in mapping.keys():
            
            # Had to use re.sub to replace last word in street names
            name = re.sub(street_type, mapping[street_type], name)
    
    return name
```

<p>I called the is_street_name() and update_name() functions from the shape_element() function in data.py.  This was done for both 'node' and 'way' tags.  Then I opened the csv files that were created in data.py to check if the street names had been fixed.</p>

``` Python
                # These are the street names that I want to call update_name on
                if is_street_name(sub):
                    
                    # Loop through st_types dictionary and update street names
                    for st_type, ways in st_types.iteritems():
                        for name in ways:
                            if name == sub.attrib['v']:
                                sub.attrib['v'] = update_name(name, mapping)
```

### Auditing and Fixing Postal Codes

<p>I wrote a similar function to check if a tag element is a postal code.  I printed all of the postal codes and saw that some of them had the format 'CA:XXXXX' instead of the desired 'XXXXX' format.</p>

``` Python
def is_postcode(elem):
    return (elem.attrib['k'] == "addr:postcode")
```

<p>I called is_postcode() from inside my shape_element() function.  I split the attribute on ":" into two values and kept the second which contained only the numbers in the postal code.</p>

``` Python
                # Change postcodes with format CA:94112 to 94112
                elif is_postcode(sub):
                    if len(sub.attrib['v'].split(":")) == 2:
                        sub.attrib['v'] = sub.attrib['v'].split(":")[1]
```

### Removing Special Characters from Street Names
<p>When I first audited the street names I noticed that some of them written in this format 'Bartlett Street #203'.  Inside my shape_element() function, I edited my 'Clean Street Names' section to check if the street name contains a '#', split on white spaces and delete the last element of the list containing the '#' character.  The other elements in the list were recombined and update_name() was called on them.  If the '#' character was not present then update_name() was immediately called.</p>

``` Python
                if is_street_name(sub):
                    
                    for st_type, ways in st_types.iteritems():
                        for name in ways:
                            if name == sub.attrib['v']:                                    
                                
                                if symbol in sub.attrib['v']:
                                    words_in_name = sub.attrib['v'].split(" ")
                                    del words_in_name[-1]
                                    sub.attrib['v'] = words_in_name[0] + " " + words_in_name[1]
                                    sub.attrib['v'] = update_name(sub.attrib['v'], mapping)
                                    
                                else:
                                    sub.attrib['v'] = update_name(name, mapping)
 ```