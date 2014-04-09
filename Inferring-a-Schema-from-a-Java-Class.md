You can use the `public <T> DatasetDescriptor.Builder schema(Class<T> type)` method to infer a dataset schema based on the "getter" and "setter" methods of a Java class.

For example, the following class defines a Java object that provides access to the ID, Title, Release Date, and IMDB URL for a movie database.

```
 package org.kitesdk.examples.data;
  /** Simple Movie class */
  class Movie {
   private int id;
   private String title;
   private String releaseDate;
   private String imdbUrl;

    public Movie(int id, String title, String releaseDate, String imdbUrl) {
	  this.id = id;
	  this.title = title;
	  this.releaseDate = releaseDate;
	  this.imdbUrl = imdbUrl;
    }
	
  public Movie() {
    // Empty constructor for serialization purposes
  }

  public int getId() {
    return id;
  }

 
 public void setId (int id)
 {
	 this.id = id;
 }

 public String getTitle() {
    return title;
 }

  public void setTitle(String title) {
    this.title = title;
  }
  
  public String getReleaseDate() {
	  return releaseDate;
  }
  
  public void setReleaseDate (String releaseDate) {
	  this.releaseDate = releaseDate;
  }
  
  public String getImdbUrl () {
	  return imdbUrl;
  }
  
  public void setImdbUrl (String imdbUrl) {
	  this.imdbUrl = imdbUrl;
  }
  
  public void describeMovie() {
	  System.out.println(title + ", ID: " + id + ", was released on " + 
		releaseDate + ". For more info, see " + imdbUrl + ".");
  }
}
```

***
Use `DatasetDescriptor.Builder schema(Movie.class).Build();` to create a new schema.

The Builder uses the field names and data types to construct an Avro schema definition and store it in the .metadata directory, in this example in a file named _movie.avsc_.
***
```
{
  "type":"record",
  "name":"Movie",
  "namespace":"org.kitesdk.examples.data",
  "fields":[
    {"name":"id","type":"int"},
    {"name":"title","type":"string"},
    {"name":"releaseDate","type":"string"},
    {"name":"imdbUrl","type":"string"}
  ]
}
```