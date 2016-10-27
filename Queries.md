# Navigation
* [Pagination](#pagination)
* [Pagination for Resources](#resource-pagination)
* [Pagination for Items in Resources](#item-pagination)
* [Fuzzy Search](#fuzzy-search)

# <a name="pagination"> </a> Pagination
[Pagination](https://en.wikipedia.org/wiki/Pagination) is the a process of dividing a document in to multiple parts. In the slugram api each route that returns an array, will by default send the most recent 50 objects created for that particular resource. Each route that returns an array can be configured to return a particular page index of objects. Page one will return an array of the most recent 50 objects, where Page two will return the following 50 objects, and this will be so for any page number. Routes that return arrays can also be configured to return an array with a different number of objects by changing the page size. Changing the page size to 100 will make it so that 100 objects are returned. Routes that return arrays can also be configured to skip a number of objects by using an offset. If the offset is set to 25 then the 50 objects following the first 25 will be returned. 

### <a name="resource-pagination"> </a> Pagination for resources
* `?page=<number>` 
 * set the pagesize to return a particular page of objects
 * default: 1
 * must be greater that 1

* `?pagesize=<number>` 
 * set the pagesize to return a particular number of objects
 * default: 50
 * must be greater that 0

* `?offset=<nummber>`
 * set the pagesize to skip a particular number of objects
 * default: 0
 * must be greater that 0

Every route in the slugram api that returns an array


### <a name="item-pagination"> Pagination for items in resources
Pagination can also be configured for objects with arrays of items. For example, each Gallery object contains an array of pictures. Configuring the item page queries will dictate the number of pictures returned in each gallery.  

* `?itempage=<number>` 
 * set the itempage to return a particular page of objects
 * default: 1
 * must be greater that 1

* `?itemcount=<number>` 
 * set the itemcount to return a particular number of objects
 * default: 50
 * must be greater that 0

* `?itemoffset=<nummber>`
 * set the itemoffset to skip a particular number of objects
 * default: 0
 * must be greater that 0

# <a name="fuzzy-search"> Fuzzy Search
Some Routes that return arrays in the slugram api can be configured to query the data base for only resources where particular property can match a fuzzy search term. For example you could search for photos within a gallery whos name match the fuzzy search term trip. This would return all items that match the Expression `/.*t.*r.*i.*p.*/`, meaning that it will match any string that has the letters "t", "r", "i", and "p" in order, with anything in between, before, or after. The routes that contain this functionality will be documented on a per route bases. 

* `?property=<fuzzy search term>`
