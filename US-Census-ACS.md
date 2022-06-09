<sub>[Home](./)</sub>

# American Community Survey 5-Year Estimates
- Data source: [https://api.census.gov](https://api.census.gov)
  - [https://api.census.gov/data.html](https://api.census.gov/data.html) - Find datasets and variables available for download
- This survey contains various demographic information by geography
- The 5-year estimates version provides data down to a Block Group level (Level 150)
  - There are exceptions to this: selected population tables
  - Hispanic/Latino Origin is only available at a Census Tract level
- As of April 2021, the latest data available is 2019 ("vintage")
- Relevant URLs (2019 Vintage)
  - [Example API Calls](https://api.census.gov/data/2019/acs/acs5/examples.html)
  - [Variable Groups](https://api.census.gov/data/2019/acs/acs5/groups.html)
  - [Variables](https://api.census.gov/data/2019/acs/acs5/variables.html)
  - [Geography](https://api.census.gov/data/2019/acs/acs5/geography.html)
  - [API](https://api.census.gov/data/2019/acs/acs5)
- [Variable Notes](Topic-US-Government-Variables)

**Code Example**
Python code example that pulls variable B01001_001E (Total Population Estimate)

```python
import requests # Web Requests
from urllib import parse # encode parameters for web requests URL

# Request Settings
census_key = "YOUR KEY"

url_acs = "https://api.census.gov/data/2019/acs/acs5?get=NAME,B01001_001E&for=block%20group:*&in=state:05&in=county:007&in=tract:*&key={0}".format(census_key)

# Make the request
r = requests.get(url_acs)

# Check the response
if r.status_code != requests.codes.ok:
    print("Http Error: {0}. Response Text: {1}".format(r.status_code, r.text))
else:
    print("Http success: {0}".format(r.status_code))

# Print the full response
print(r.text)
```
Example output (first few rows)
```
[["NAME","B01001_001E","state","county","tract","block group"],
["Block Group 2, Census Tract 213.04, Benton County, Arkansas","2666","05","007","021304","2"],
["Block Group 2, Census Tract 208.01, Benton County, Arkansas","2356","05","007","020801","2"],
["Block Group 3, Census Tract 209.02, Benton County, Arkansas","1435","05","007","020902","3"],
["Block Group 1, Census Tract 209.02, Benton County, Arkansas","2270","05","007","020902","1"],
...
["Block Group 1, Census Tract 201.02, Benton County, Arkansas","2360","05","007","020102","1"],
...]
```