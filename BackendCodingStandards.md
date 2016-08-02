Define here all coding standards that we will use in our project 

(the following is based on https://google.github.io/styleguide/javaguide.html).

Class names
* Class names are written in UpperCamelCase.
* Class names are typically nouns or noun phrases.
* Test classes are named starting with the name of the class they are testing, and ending with Test.

Method names
* Method names are written in lowerCamelCase.
* Method names are typically verbs or verb phrases (they perform an action)
* Underscores may appear in JUnit test method names to separate logical components of the name. One typical pattern is test<MethodUnderTest>_<state>.

Constant names

* Constant names use CONSTANT_CASE: all uppercase letters, with words separated by underscores. 
* Every constant is a static final field, but not all static final fields are constants. 
* Merely intending to never mutate the object is generally not enough.

Constant names Examples:

> static final int NUMBER = 5;
> static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");
> static final Joiner COMMA_JOINER = Joiner.on(',');  // because Joiner is immutable
> static final SomeMutableType[] EMPTY_ARRAY = {};
> enum SomeEnum { ENUM_CONSTANT }

> // Not constants
> static String nonFinal = "non-final";
> final String nonStatic = "non-static";
> static final Set<String> mutableCollection = new HashSet<String>();
> static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);

Method/Function parameters: they all start with small "p" followed by the parameter name.

Capitalization	
* Capitalized all defines.
* Lowercase all other identifiers and reserved words.
* Messages being output to the user can be mixed-case so as to make a clean user presentation.

Comments and Java documentation: follow codeAholics.xml format file and import it to Eclipse IDE (if you use Eclipse). You find this file in our Google Drive (Equipo/codeAholics.xml).



