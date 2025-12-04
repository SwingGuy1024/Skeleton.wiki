# Skeleton Application
This app lets me edit a simple one-table database. It's written to be cross platform, but right now it's only tested thoroughly on a Macintosh. It has been lightly tested on Windows and should run on any other platform just fine.

## Ostensible Purpose:
The purpose is to let me keep track of the various passwords I've used on various web sites. It has flexible search and sort features and a simple interface.

## Actual Purpose:
I wrote this mainly to gain more experience with the features of Java 8, (particularly Functions, lambdas, function pointers, and Streams) and to experiment with technologies I hadn't tried before, such as jOOQ. At the time, Java 1.8 had been out for a while, but my employers were still using Java 1.6 or 1.7. So this project was my Java 1.8 training.

## Platform:
It was written to generate a Macintosh Application Bundle. The Maven file can generate two different .jar files, one for packaging in a Macintosh application, and the other an executable jar for other platforms.

### Build and Launch
This is built using Maven. Maven must run under Java 8. Running under Java 9 or later doesn't work. (I have read that a later version of JOOQ, 3.11, will fix this problem. I have not yet confirmed this.)
#### Generating jOOQ code
jOOQ generates model code for use with the jOOQ library. This only needs to be done once, or after changing the schema.

***Generate:*** `mvn jooq-codegen:generate`
#### Build and Launch on Mac:

***Build:*** `mvn clean install`

***Launch:*** Open the Mac Application Bundle at target/skeleton-0.n-SNAPSHOT/skeleton

***Notes:*** This uses the standard build command, but it only builds the Mac application bundle.
#### Build Launch on Any Other Platform:
***Build:*** `mvn clean assembly:assembly`

***Launch:*** `java -jar target/skeleton-0.5-SNAPSHOT-jar-with-dependencies.jar`

***Notes:*** This build command is non-standard, but it builds everything, including the executable .jar file and the Mac application bundle. The jar file has faced limited testing on other platforms. But as expected, it works exactly as it does on a Mac.


## The Application

### Experimental Features: 
_Most of these aren't true experiments in the sense that they're something that hasn't been tried before. But they're new to me, so I've taken the opportunity to learn how to use new tools that either didn't exist before, or that I haven't had an opportunity to try out._
1. **Data Binding:** I wrote a primitive data-binding framework built to use function pointers instead of property names. Most data-binding is done using chained property names in Strings. There are many advantages to this approach, but it's lack of type safety has always annoyed me. The system I wrote here doesn't support chaining (yet), and is a bit awkward to use, but it's more typesafe. I haven't done any performance comparisons yet, but since it doesn't use reflection, It may be faster. I'm still not sure if this is a good idea, but I wanted to try it.
2. **jOOQ:** I used jOOQ instead of JPA to handle my database queries. jOOQ is a Java library that wraps SQL calls in java calls, and so lets you access SQL in a typesafe way directly from Java. Except for the CREATE TABLE statement, it worked great. I was able to use it the same way I would use an ORM, and it was easy to write whatever SQL wasn't covered by my DAO. But I found I couldn't let jOOQ create my tables, because it missed some important keywords, like the `collate nocase` clause used by SQLite, which makes my VARCHAR fields case insensitive for sorting and searching. But that was easy to work around.
One advantage of jOOQ is that your java code will read like sql code. Unfortunately, jOOQ was written before Java 7 introduced the try-with-resources statement. When I used this new feature with jOOQ, it broke up the sql statements in surprising ways, and the code no longer read like SQL code. It also made jOOQ somewhat harder to work with. 
3. **EventBus:** Use of Google Guava's EventBus to keep user interface components loosely coupled. (This is not a novel idea at all. But it's the first time I've had an opportunity to use Google Guava, and to apply it to a Swing Application. Past employers have rejected the use of Google Guava for reasons that weren't entirely clear to me.) I found that it worked well, as long as the parameter to a subscribed method wasn't a generic type. But it's easy to overlook the @Subscribe annotation, and to miss the purpose of a method, so it's wise to document all uses carefully. I also decided to put all the `postXxx()` calls inside a Utility class that hides the EventBus instance. This makes the code easier to maintain, and creates a useful facade to handle unforeseen problems. I've heard complaints about Guava's event bus, but my Facade seems to work around those problems.
4. **Java Nullness Checker:** I've long felt that a deficiency of Java was that the interface to a method doesn't provide a way to tell which parameters and return values are allowed to be null. For much of the software I've written, I've worked to a coding standard that I don't particularly like: Test every Object for null before you use it. The purpose is to avoid exceptions in production. Not only is this unnecessary and slows down the development process, it runs the risk of hiding bugs. When I've had the choice, I've used the IntelliJ IDE's @NotNull and @Nullable annotations, along with the "constant conditions and exceptions' inspection. This lets me declare which parameters may be null and which methods might return a null value. The inspection is very good at tracing through the code paths to catch bugs when I improperly use a value that may still be null. It also catches cases where I test a value for null that can't possibly be null. In practical terms, this turns NullPointerExceptions into compiler errors. I like this approach so much that I've been hoping for a similar feature to get added to the official Java language. Well now it has, and this application was my first opportunity to try it out. The Nullness-checker is a lot more complicated than the IntelliJ approach, but it catches more problems. It seems like a lot of work at first, but I eventually got the hang of it. However, I found it to be very hard to work with, particularly with a Swing application, so I eventually removed it and went back to using Swing's @Nullable and @NotNull annotations, which work fine.
Note that I'm not using Java 8's Optional class to handle null values. This is because, while it has its uses, it wasn't written to solve this problem, and if it's used that way, it's very clumsy. In my opinion it's a terrible solution to the problems of null values. I won't go into my reasoning here, but you can check out my gist with [examples of bad usage of Optional] (https://github.com/SwingGuy1024/Blog/blob/master/Bad%20Uses%20of%20Optional.md). I will say, however, that Optional is very useful to support method chaining because it allows you to include operations that may legitimately return null. That's the only situation where I use Optional.

### Why Swing?
I wanted this to be a stand-alone application. I also wanted to try an embedded database, which is more suited to stand-alone applications than a client server architecture. And I don't want the data to ever be shared with another application or on another computer, so a client-server system isn't appropriate or useful.

When I talk about past Swing applications I've written, I often get sneers from developers who prefer a browser based interface. They ask questions like "How is the performance?" I find this question pretty funny coming from developers of browser applications. Unlike many of them, Swing's performance is fine. Years ago, Swing got an unfair reputation for being slow. I'm not sure why, but I have two theories. 

First, many managers look down on UI development, thinking it's easy, so they assign these tasks to beginning developers. With a good UI framework, this is usually fine. But Swing isn't a framework, it's just a toolkit, so it needs a more experienced developer. Consequently, many early Swing applications were written by inexperienced developers. They often didn't understand Swing's single-threaded model, and put long tasks, like loading data, on the event thread where it doesn't belong. I've used some of these applications and they're very annoying and slow to respond. 

Second, many Swing Developers used the NetBeans framework to write their applications. I've never used it, but I have friends who have. In the early days of Swing, they would tell me that it lets them write clean, reliable applications very quickly, but the resulting code runs very slowly. This is no longer an issue, but it may have hurt Swing's reputation.

Also, in the early days of Swing there were some problems with Menus and windows not popping up as quickly as we would like, but it was a pretty minor problem. Swing and computers have improved a lot since them. In today's world, with today's computers, Swing's performance is fine.

All that said, there still are many good reasons for choosing a browser application over Swing. Performance isn't one of them.

### Database Info
This application was originally written using Derby, but jOOQ had problems (since fixed) working with my table definition, so I switched to SqLite. SqLite has the added advantage of keeping everything in a single file, which makes debugging and testing easier. I have no idea how Derby and SqLite compare for performance, but I don't particularly care about that with this application, because the amount of data is so small that the performance is fine. I have since discovered that SqLite isn't supported well by hibernate, so jOOQ is probably a better approach for SqLite databases.