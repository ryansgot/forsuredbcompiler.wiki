# Defining Static Data
The [Defining A Table](https://github.com/ryansgot/forsuredbcompiler/wiki/Defining-a-Table) page showed you how to declare a table like this:

| character_name | email | psi |
| -------------- | ----- | --- |
| ness | ness@onett.com | rockin |
| paula | paula@twoson.com | freeze |
| jeff | jeff@winters.com | NULL |
| poo | poo@dalaam.com | starstorm |

However, all the data had to be entered into it via code. You can define static data to populate a table instead. Static data is especially useful when there is a set of constants that you want recorded in your database.

## Java interface Declaration
Just as before, you'd declare your table as a Java interface, but you'd add the ```@StaticData``` annotation to it:
```java
@FSTable("earthbound")
@FSStaticData(asset = "characters.xml", recordName = "character")
public interface EarthboundTable extends FSGetApi {
    @FSColumn("character_name") String characterName(Retriever retriever);
    @FSColumn("email") String email(Retriever retriever);
    @FSColumn("psi") String psi(Retriever retriever);
}
```
## Static Data XML:
Then, in your assets directory, create characters.xml
```xml
<resource>
    <character character_name="ness" email="ness@onett.com" psi="rockin" />
    <character character_name="paula" email="paula@twoson.com" psi="freeze" />
    <character character_name="jeff" email="jeff@winters.com" />
    <character character_name="poo" email="poo@dalaam.com" psi="starstorm" />
</resource>
```
The platform integration library will do the heavy lifting on when to apply the static data and the DBMS integration library will generate the appropriate SQL (in the case of Android, these libraries are [forsuredbandroid](https://github.com/ryansgot/forsuredbandroid) and [forsuresqlitelib](https://github.com/ryansgot/forsuredbsqlitelib) respectively).