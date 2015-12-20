Installation &amp; Configuration
--------------------------------

1. [Install MongoDB](http://docs.mongodb.org/manual/installation/) and start up an instance of `mongod` or sign up for a free account with a third party DB service like [MongoLab](https://mongolab.com/plans/)
2. Create a Coldbox application ( `box install coldbox && box coldbox create app` ) or use an existing one
3. With [CommmandBox](http://www.ortussolutions.com/products/commandbox) just type `box install cbmongodb` from the root of your project.
4. Add your settings (with your own config) to config/Coldbox.cfc

**Localhost Example Without Authentication**
	
```
MongoDB = {
	//an array of servers to connect to
	hosts= [
	{
		serverName='127.0.0.1',
		serverPort='27017'
	}
  ],
  	//The default database to connect to
	db 	= "mydbname",
	//whether to permit viewing of the API documentation
	permitDocs = true,
	//whether to permit unit tests to run
	permitTests = true,
	//whether to permit API access to the Generic API (future implementation)
	permitAPI = true
};
```



**Advanced Connections with Authentication Example**

<small><strong>NOTE:</strong> Some third-party providers (e.g. [MongoLab](https://mongolab.com/plans/)) use the connnection database as the authentication database.  Nine times out of ten, however, the `authenticationDB` value will be &quot;admin&quot;. If you omit that host key, the connection will default to &quot;admin&quot;.*</small>
	
```
MongoDB = {
	//an array of servers to connect to
	hosts= [

		{
			serverName='ds012345.mongolab.com',
			serverPort='12345',
			//Note that auth credentials are required for the first server only.  All other instances assume duplicate credentials
			username="myUsername",
			password="my53cUr3P455",
			authenticationDB="myremotedb"
		}
		
	  ],
  	//the default client options
	clientOptions = {
		//The connection timeout in ms (if omitted, the timeout is 30000ms)
		"connectTimeout":2000
	},

  	//The default database to connect to
	db 	= "mydbname",
	//whether to permit viewing of the API documentation
	permitDocs = true,
	//whether to permit unit tests to run
	permitTests = true,
	//whether to permit generic API
	permitAPI = true
};
```

<small>*If using a connection which authenticates against an admin database, MongoDB will create your database if it doesn't exist automatically, so you can use any name you choose for your database (or collections) from the get-go.</small>

<small><strong>Client Options:</strong> Advanced connection options may be specified, including `readPreference` and `writeConcern`.  See the [MongoClientOptions Builder](http://api.mongodb.org/java/current/com/mongodb/MongoClientOptions.Builder.html) documentation for details on available options. <em>If an option is specified which is not available, the Config object will throw an error.</em></small>

4. Extend your models to use the Active Entity service, add your collection attribute and, optionally, a database attribute - if not specified, the database from your configuration will be used

<em>
In your component attributes, you will also need to specify the collection to be used.  For those coming from relational databases, for our purposes, a collection is equivalent to a table.

Now all of our operations will be performed on the "peoplecollection" collection (which will created if it doesn't exist).
</em>

```
component name="MyDocumentModel" extends="cbmongodb.models.ActiveEntity" collection="peoplecollection" database="MyNewDatabase" accessors=true{

}
```

