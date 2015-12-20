Map-Reduce
----------

[Map-Reduce](https://docs.mongodb.org/manual/core/map-reduce/) functionality expands aggregation by allowing you uto use javascript to return customized results. 

Using the people collection, again, let's perform the same aggregation function  using Map-Reduce:

```
//We'll need our db collection object again
var Collection = people.getDBInstance();
//Define our mapping function, which emits the records we will reduce
var map="
	function(){
		if(this.city === 'Grand Rapids' && this.state === 'Michigan') emit(this._id,this.iteration)
	}
";

//Define our reduction of those mapped records, which duplicates our aggregation functionality and key names
var reduce = "
	function(key,iterations){
	    var groupedZipCodes = [];
		for (var i in iterations){
			var existing = groupZipCodes.find(function (d) {
			    return d.postalcode === iterations[i].postalcode;
			});
			if(typeof(existing === 'undefined')){
				groupedZipCodes.push({"_id":iterations[i].postalcode,"count":1});	
			} else {
				//we can modify this by reference
				existing.count++;
			}
		} 
		return groupedZipCodes;
	}
";

//Finally Run our query, which will produce the same result as aggregate()
var reduction = Collection.mapReduce(map,reduce);
```

For more information on how to use Map-Reduce, see [Mongo's documentation examples](https://docs.mongodb.org/manual/tutorial/map-reduce-examples/).
