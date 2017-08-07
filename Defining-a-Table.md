# Defining a Table
Suppose you wanted to define a table that looked like this:

| character_name | email | psi |
| -------------- | ----- | --- |
| ness | ness@onett.com | rockin |
| paula | paula@twoson.com | freeze |
| jeff | jeff@winters.com | NULL |
| poo | jeff@dalaam.com | starstorm |

Then you would create a Java interface that looks like this:
```java
@FSTable("earthbound")
public interface EarthboundTable extends FSGetApi {
    @FSColumn("character_name") String characterName(Retriever retriever);
    @FSColumn("email") String email(Retriever retriever);
    @FSColumn("psi") String psi(Retriever retriever);
}
```

## Accessing Records
Then, when you compile your code, you'll get a querying api that allows you to write queries like this:
```java
Retriever r = ForSure.earthboundTable()
        .find()  // <-- enters you into the finding context (from the resolving context)
                .byNotDeleted()  // <-- deleted is a column that you get automatically for the purpose of soft-deleting records
                .and().byCharacterNameBetweenInclusive("j").and("p") // <-- filters out anything less than j and anything equal to p or greater
                .then() // <-- takes you out of finding context and back to resolving context
        .order() // <-- enters you into the ordering context (from the resolving context)
                .byEmail(OrderBy.Order.ASC) // <-- orders the results by email in ascending order
                .then() // <-- takes you out of the ordering context and back to resolving context
        .get();   // <-- executes a SELECT * FROM earthbound WHERE character_name >= 'j' AND character_name < 'p' ORDER BY email ASC;
```
The above would return two records--jeff and ness.
You can treat the ```Retriever``` just like you would a ```Cursor``` (in fact, in Android, it will be a ```CursorWrapper```). Then suppose you just wanted to get the psi column off of the returned records:
```java
EarthboundTable api = ForSure.earthboundTable().getApi();
if (r.moveToFirst()) {
    do {
        String psi = api.psi(r);
        /* any other logic */
    while (r.moveToNext());
}
```

## Storing/Updating Records
The API for accessing records and the API for storing records is very similar. Suppose I wanted to store the four records in the table above:
```java
// In Android, your SaveResult class will most likely be parameterized with the Uri class
// A SaveResult will give you access to the number of records affected, the Uri of the inserted record, and a reference to any exception thrown
SaveResult<Uri> result = ForSure.earthboundTable()
        .set()
                .characterName("ness")
                .email("ness@onett.com")
                .psi("rockin")
        .save();
// do something with result
result = ForSure.earthboundTable()
        .set()
                .characterName("paula")
                .email("paula@twoson.com")
                .psi("freeze")
        .save();
// do something with result
result = ForSure.earthboundTable()
        .set()
                .characterName("jeff")
                .email("jeff@winters.com")
        .save();
// do something with result
result = ForSure.earthboundTable()
        .set()
                .characterName("poo")
                .email("poo@dalaam.com")
                .psi("starstorm")
        .save();
// do something with result
```
If you wanted to update a record, you do this in a similar way--but you put enter the finding context prior to calling the set method. To update Paula's psi to fire:
```java
SaveResult<Uri> result = ForSure.earthboundTable()
        .find()
                .byCharacterName("paula")
                .then()
        .set()
                .psi("fire")
        .save();
```
If there is no match for the criteria entered in the finding context, then a new record will get inserted. You can know if a new record got inserted by inspecting the ```result.inserted()``` method. If this is non-null, then a record got inserted.