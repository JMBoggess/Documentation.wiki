<sub>[Home](./)</sub>

# US Census Geography
- [Understanding Geographic Relationships](https://www.census.gov/newsroom/blogs/random-samplings/2014/07/understanding-geographic-relationships-counties-places-tracts-and-more.html)
- I use the following branch of the US Census Geography Hierarchy
  - Nation > Region > Division > State > County > Census Tract > Block Group > Census Blocks
  - 1:500,000 scale files
- Geography Source Files: [US Census](https://www.census.gov/geographies/mapping-files.html)
- [Tigerweb Map](https://tigerweb.geo.census.gov/tigerweb/) - Use to visualize geographies

### Geocoding
- [Geocoding PDF](https://geocoding.geo.census.gov/geocoder/Geocoding_Services_API.pdf)

This could be used to:
- Return Latitude, Longitude for an address
- Retrieve geography data (e.g. GEOID) for an address or coordinates

Example API Call (Walmart Store 100)<br />
```
https://geocoding.geo.census.gov/geocoder/geographies/coordinates?x=-94.224470&y=36.368300&benchmark=Public_AR_Current&vintage=Current_Current&format=json
```

### SQL Geography

**Distance between points in miles**

`geography.STDistance(geography) * 0.000621371`

**Area in square miles**

`geography.STArea() * 0.000000386102`

**Envenlope Center**

Use to find a center point 

[EnvelopeCenter](https://docs.microsoft.com/en-us/sql/t-sql/spatial-geography/envelopecenter-geography-data-type?view=sql-server-ver15)