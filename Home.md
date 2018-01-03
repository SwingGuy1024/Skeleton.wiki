This app lets me edit a simple one-table database.

# Ostensible Purpose:
The purpose is to let me keep track of the various passwords I've used on various web sites. It has flexible search and sort features and a simple interface.

# Actual Purpose:
I wrote this to gain more experience with the features of Java 8, (particularly Functions, lambdas, and function pointers) and to experiment with technologies I haven't tried before, such as jOOQ. I am only just now gaining experience with Java 8 because every employer I've worked for since Java 8 was released has been using Java 1.6 or 1.7. (Yeah, annoying!)

# Experimental Features: 
1. Primitive data-binding framework built to use function pointers instead of property names.
2. Using jOOQ instead of JPA to handle my database queries. jOOQ is a Java library that wraps SQL calls in java calls, and so lets you access SQL in a typesafe way directly from Java. 
3. Use of Google Guava's EventBus to keep user interface components loosely coupled. (This is not a novel idea at all. But it's the first time I've had an opportunity to use Google Guava, and to apply it to a Swing Application. Past employers have rejected the use of Google Guava for reasons that weren't entirely clear to me.)