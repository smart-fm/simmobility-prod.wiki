The C++ Style Guide explains how to structure your code in Sim Mobility. C++ is a very expressive language, and there are some things which should be done one way and not another. This document covers all of these cases. If there is still some confusion, please add your questions to the Discussion page. 

Some of the points here were inspired by the [http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml Google C++ Style Guide].


## The Most Important Rule 

In general, '''follow the style of existing code'''. For example, if you are editing someone's code, and that person does not use const-correctness, then do not re-write every function call to be const-correct. If someone's code uses C-style elements like char* instead of std::string, there is no need to "fix" everything just because you are making a few minor changes.

That said, there is plenty of existing code that was written before these guidelines came into place which ''should'' be re-written. If you intend to do a stylistic re-write, please email the list first and explain what you intend to do.

###  The Second Most Important Rule 

If you need help, ask for it. In other words, if you don't understand something in the Coding Standards, or if, for example, you don't know how to program something without using macros, then send an email to the coders list and ask for help. (Try it first yourself, of course, but if you're really stuck we're happy to help you.)


## Naming Conventions 

### File Names 

Header and source files that contain C++ code shall use the extensions .hpp and .cpp. Only use the extensions .h and .c if the header or source file in question contains only C code and it is intended for C-style compilation. 

''NOTE'': Currently, some temporary files use the .h extension. 

### Class Names 

When naming a class or struct, the following guidelines apply:

* Name the class after what it is or what it accomplishes.
* A class should stand on its own. It doesn't matter what it derives from.
* The first letter of each word in a class's name (including the first word) should be uppercase. Remaining letters are lowercase, except where uppercase makes sense (e.g., acronyms).
* An underscore, "_", should be used as a seperator between two words if the last letter of the first word is uppercase. Underscores should not otherwise be used in class names.

|           Right              |            Wrong             |
|------------------------------|------------------------------|
| class AutonomousVehicle {};  | class AutonomousVehicle {};  |
| class TypeO_Positive {};     | class TYPE_O_POSITIVE {};    |
| class MainGPS_Receiver {};   | class MainGPSReceiver {};    |
| class PhD_Student {};        | class PhdStudent {};         |




### Constant Names 

Constants and definitions names should be spelled using all uppercase letters with underscores, "_" as
separators. Enum elements are like class naming, and all enum elements within the same enum should be
given the same single-word prefix.

|                 Right                |                 Wrong                 |
|--------------------------------------|---------------------------------------|
| #define DEBUG_ON                     |  #define DEBUGON                      |
| const int SIMULATION_END_TIME = 10;  | const int SimulationEndTime = 10;     |
| enum DriverTypes {                   | enum DriverTypes {                    |
|     DRIVER_AGGRESSIVE,               |     AGGRESSIVE,                       |
|     DRIVER_DEFENSIVE,                |     DRIVE_TYPE_DEFENSIVE,             |
|     DRIVER_SITUATIONAL               |     DriveT_situational                |
| };                                   | };                                    |


### Method and Function Names

Method and function names follow a set of simple guidelines:
* Generally speaking, a function or method exists to perform an **action**, so its name should clearly indicate what it does. Since classes are usually nouns, treating functions as verbs will allow the source code to be read more naturally.
* Suffixes can help to bring attention to two related functions; e.g.,
 * **max** – highest possible value
 * **count** – current value
* Prefixes must be used for wrapping access to private fields. They may also be used to structure functions:
 * **set** – Change a value
 * **get** – Retrieve a value
 *  **is** – Test a value
* Use the same rule as for class names.

|                 Right                |                 Wrong                 |
|--------------------------------------|---------------------------------------|
| //Good: self-descriptive <br>   void saveDataToFile();          | //Bad: vague, uninformative <br>   void dataFile();    
| //Good: proper use of suffixes <br>  int retryCount(); <br>int retryMax(); | //Bad: unclear; suffixes not used <br> int currentRetryCount(); <br> int maxNumberOfRetries();
|//Good: prefixes used correctly <br> class NetworkReader { <br> public: <br> int getRetryCount(); <br> void setRetryCount(int newVal); <br> bool isHitRetryLimit(); <br><br> private:<br>int retryCount;<br><br>private:<br>int retryMax;<br>}; | //Bad: Prefixes used inconsistently <br> class NetworkReader {<br>public:<br>int getRetryCount();<br>void setRetryNumber(int newVal);<br>bool hasHitRetryLimit();<br><br>public:<br>int retryCount;<br><br>private:<br>int retryMax;<br>};




| valign="top" | 
<syntaxhighlight lang="cpp">

class NetworkReader { 
public: 
  int getRetryCount(); 
  void setRetryCount(int newVal); 
  bool isHitRetryLimit(); 

private:
  int retryCount;

private:
  int retryMax;
};
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
//Bad: Prefixes used inconsistently
class NetworkReader {
public:
  int getRetryCount();
  void setRetryNumber(int newVal);
  bool hasHitRetryLimit();

public:
  int retryCount;

private:
  int retryMax;
};
</syntaxhighlight>

|}


### Function Parameter Names 

Arguments of a method, function, or macro should be named in accordance with the following:
* The first character should be lower case.
* All words after the first should begin with an uppercase letter.
* Underscores should be used similarly to how they are used for class names.

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right
! Wrong 

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
#include "Engine.hpp"
class SimulationEngine {
public:
  int Start(Engine& someEngine, const Engine* anotherEngine);
};
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
#include "Engine.hpp"
class SimulationEngine {
public:
  int Start(Engine& SomeEngine, const Engine* another_engine);
};
</syntaxhighlight>

|}



### Namespaces 

All classes shall be in the '''sim_mob''' namespace, or in a sub-namespace of sim_mob. The three most common sub-namespaces are '''sim_mob::short_term''', '''sim_mob::med_term''', and '''sim_mob::long_term'''. If a component's ''primary'' intended usage is in, e.g., the short term simulator, then it should be in the '''short_term''' sub-namespace. Components which are very generic should be directly in the sim_mob namespace. The closing brace for a namespace should be commented; this is optional if that closing brace appears at the
end of a file.

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
namespace sim_mob {
  class RoadNetwork {};
  
  namespace short_term {
    class PedestrianModel {};
  } // short_term namespace
} // sim_mob namespace
</syntaxhighlight>

|}


### Units 

If a named entity represents a quantifiable measurement in some unit (such as time, length, or mass) then it should include this as a suffix. 

Coders should understand that this requirement is meant to prevent careless unit conversion errors, and they should use their discretion. Some cases that require discretion include:

* The function void '''GetLength(Meters& result)''', which writes the return value into a parameter of a specific unit type. This does not need to be named '''GetLengthM'''; the parameter type already limits the unit.
* A confusing suffix, even if it is standardized, such as '''DM'''. Does this mean decimeter or decameter? In this case, the coder should spell out, e.g., '''GetLengthDeciM()'''.


{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right
! Wrong 

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
int timeoutMS = 10;
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
int timeout = 10;
</syntaxhighlight>

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
float timeoutSecs = 0.01;
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
float timeoutQ = 0.01;
</syntaxhighlight>

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
int getLengthKM();
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
int getLengthLY();
</syntaxhighlight>

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
int getLengthMiles();
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
int getLengthDM();
</syntaxhighlight>

|}



### Const Syntax 

When naming constant pointer variables, you have two options:

* '''Traditional Syntax''' - Put const before the variable and after the pointer.
* '''Suffix Syntax''' - Put const after the variable and after the pointer.

For non-pointer variables, the syntax choice seems arbitrary. "Traditional" syntax seems easier to read naturally in English, since <tt>const int& x;</tt> can be read as "a constant integer reference named x". The following table compares non-pointer syntax:

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Traditional
! Suffix
! Meaning

|- 
| <syntaxhighlight lang="cpp">int radius = 10;</syntaxhighlight>
| <syntaxhighlight lang="cpp">int radius = 10;</syntaxhighlight>
| valign="top" | Non-constant variable, not a pointer.

|- 
| <syntaxhighlight lang="cpp">const float PI = 3.14;</syntaxhighlight>
| <syntaxhighlight lang="cpp">float const PI = 3.14;</syntaxhighlight>
| valign="top" | Constant variable (cannot change its value). Not a pointer

|- 
| <syntaxhighlight lang="cpp">int& radius = 10;</syntaxhighlight>
| <syntaxhighlight lang="cpp">int& radius = 10;</syntaxhighlight>
| valign="top" | Non-constant variable reference.

|- 
| <syntaxhighlight lang="cpp">const int& test = radius;</syntaxhighlight>
| <syntaxhighlight lang="cpp">int& const test = radius;</syntaxhighlight>
| valign="top" | Constant variable reference (cannot change its value).

|}


For pointer types, the choice of syntax becomes more important:

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Traditional
! Suffix
! Meaning

|- 
| <syntaxhighlight lang="cpp">int* len = new int(10);</syntaxhighlight>
| <syntaxhighlight lang="cpp">int* len = new int(10);</syntaxhighlight>
| valign="top" | Non-constant pointer to integer.

|- 
| <syntaxhighlight lang="cpp">const int* myLen = len;</syntaxhighlight>
| <syntaxhighlight lang="cpp">int const * myLen = len;</syntaxhighlight>
| valign="top" | Pointer to constant integer. (Cannot change integer's value.)

|- 
| <syntaxhighlight lang="cpp">int* const yourLen = len;</syntaxhighlight>
| <syntaxhighlight lang="cpp">int *const yourLen = len;</syntaxhighlight>
| valign="top" | Pointer to an integer, pointer is constant. (Cannot change what pointer is pointing to.)

|- 
| <syntaxhighlight lang="cpp">const int* const ourLen = len;</syntaxhighlight>
| <syntaxhighlight lang="cpp">int const *const ourLen = len;</syntaxhighlight>
| valign="top" | Pointer to constant integer, pointer is constant. (Cannot change integer's value, cannot change what pointer is pointing to.)

|}

There are pros and cons to each approach in naming. Suffix-style naming is easy to understand, since the "const" always modifies whatever it comes after. So, for:
  int const *
...the "const" modifies the "int", since it comes after it. However, traditional-style naming has the benefit of spacing the consts as far apart as possible, since, these two declarations:
  int const *
  int * const
...look very similar to novice programmers. In addition, traditional naming reads very naturally for all examples except:
   const int* const
However, this type of naming is much rarer than all other forms, since pointers which cannot be re-assigned are similar to references. 

We do not require the use of one syntax over the other, but we recommend Traditional syntax to those who do not feel strongly either way. However, if you are editing existing code, then matching the style of that code ''is'' required. 


## Scope 

### Anonymous Namespaces 

Anonymous (un-named) namespaces are allowed as a means of declaring constants or functions which will only be used in a single class. (The alternative, which is also allowed, is to declare them as '''private''' and '''static''' within the class). Anonymous namespaces are guaranteed to be unique to the translational unit (e.g., the file), and are thus  hidden from all other files. 

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
///file: Signal.hpp
enum Phases {
  PHASE_RED = 1,
  PHASE_YELLOW = 2,
  PHASE_GREEN = 3,
};
class Signal {
  bool testChangePhase(int elapsedTime, Phases currPhase);
};

///file: Signal.cpp
namespace {
  const int PHASE_TIMING[] = {30, 10, 20};
}  //end anonymous namespace

bool Signal::testChangePhase(int elapsedTime, Phases currPhase) 
{
  if (elapsedTime > PHASE_TIMING[(int)currPhase]) {
    return true;
  }
  return false;
}
</syntaxhighlight>

|}



### Declaring Local Variables 

Declare local variables as close to their use as is reasonably possible. This makes is much easier to determine the purpose of each variable. If possible, initialize the variable when you declare it. In some cases (e.g., variables local to a loop) you may choose to declare a variable earlier than normal.

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right
! Wrong 

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
int x = 10;
int y = 12;

/* some code */

int radius = 30;
int circumference = 2 * 3.14 * radius;
</syntaxhighlight>

| valign="top" | 
<syntaxhighlight lang="cpp">
int x, y, radius, circumference;
x = 10;
y = 12;

/* some code */

radius = 30;
circumference = 2 * 3.14 * radius;
</syntaxhighlight>

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
//Initialize a variable on the same line if possible.
int x = 10;
</syntaxhighlight>

| valign="top" | 
<syntaxhighlight lang="cpp">
int x;
x = 10;
</syntaxhighlight>

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
Agent ag;  //It is ok to declare this "early"
for (size_t i=0; i<1000; i++) {
  ag.setPos(i, i*2);
  ag.doSomething();
}
</syntaxhighlight>

| valign="top" | 
<syntaxhighlight lang="cpp">
for (size_t i=0; i<1000; i++) {
  Agent ag;   //ag will be constructed 1000 times.
  ag.setPos(i, i*2);
  ag.doSomething();
}
</syntaxhighlight>

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
int items[20];
for (int id=0; id<20; id++) {
  items[id]++;
}
</syntaxhighlight>

| valign="top" | 
<syntaxhighlight lang="cpp">
int items[20];
int id;
for (id=0; id<20; id++) {
  items[id]++;
}
</syntaxhighlight>

|}

### Avoid Global Items, Esp. Macros 

Avoid declaring global variables, global functions, and macros (which are global by default). Most global variables or functions can be represented as static class items (e.g., <tt>sim_mob::Driver::MAX_DRIVER_SPEED</tt>). Most macros can be represented as enums, constants, or inline functions. If you must #define a macro, try to do it within a local scope and then immediately #undef it.

See also: 
* [http://www.parashift.com/c++-faq-lite/inline-functions.html#faq-9.5 C++ FAQ - Macros are Evil #1]
* [http://www.parashift.com/c++-faq-lite/misc-technical-issues.html#faq-39.4 C++ FAQ - Macros are Evil #2]
* [http://www.parashift.com/c++-faq-lite/misc-technical-issues.html#faq-39.5 C++ FAQ - Macros are Evil #3]
* [http://www.parashift.com/c++-faq-lite/misc-technical-issues.html#faq-39.6 C++ FAQ - Macros are Evil #4]


'''NOTE:''' The current code has a lot of globally-scoped data. This is slowly being shuffled into classes. 





## Header Files 

### Include Guards 

A “header guard” is a way to prevent linking the same file multiple times. All header files (.hpp) must begin with:

<syntaxhighlight lang="cpp">#pragma once</syntaxhighlight>

...as the first non-commented, non-empty line of text. This is preferred over defining constants, since it does not introduce arbitrary definitions into the global namespace.

There are a set of specific, limited circumstances in which #pragma once is not effective; in these cases you may use define-based header guards as long as the source includes a comment justifying your needs.

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right
! Wrong 

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
///file: test.hpp

#pragma once

class Test {
};
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
///file: test.hpp

#ifndef _test_hpp_
#define _test_hpp_

class Test {
};

#endif  //_test_hpp_
</syntaxhighlight>
|}



### Forward Declarations 

Use forward declarations when possible. Consider the following code segment:

<syntaxhighlight lang="cpp">
class RoadSegment {
public:
    Link* parentLink;
};
</syntaxhighlight>

In order to access the Link class, you have two options:
* '''Header Include''': Add the line <tt>#include "Link.hpp"</tt> to the top of the file. 
* '''Forward Declaration''': Add the line <tt>class Link;</tt> to the top of the file (within the namespace).

Using forward declarations leads to faster compile times, because changing Link.hpp will not force RoadSegment.hpp to recompile. You should always use forward declarations, except in these cases:
* If you are defining a sub-class.
* If you are using a class by '''value''' (e.g., <tt>Link parentLink</tt>) 
* If you are accessing a static method of a class
* If you are creating or deleting a pointer to an object using ''new''. (This includes deleting pointers to objects which are passed in to functions).

In each of the above cases, you must use a '''header include''', because the compiler will need specific information about an object's size or layout.

'''Note:''' There's a good example of using a forward declaration in a .hpp file and then including the header files in the cpp file. (We use this in the config file loader). Might want to put that in its own section on ''where'' to include header files.



### Include paths 

You should always include a file by giving its fully qualified path (from the project's root folder), unless that file is in the same folder as the file you are including it from.


{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right
! Wrong 

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
///file: entities/roles/Stagecoach.hpp

#pragma once

#include "entities/Agent.hpp"

#include "StagecoachProperties.hpp"  //Same folder

//Also ok, but the previous line is preferred.
//#include "entities/roles/StagecoachProperties.hpp" 
</syntaxhighlight>
| valign="top" | 
<syntaxhighlight lang="cpp">
///file: entities/roles/Stagecoach.hpp

#pragma once

//Going backwards is always wrong.
#include "../Agent.hpp"

//Technically correct, but confusing.
#include "./StagecoachProperties.hpp"

//Going backwards is always wrong.
#include "../../entities/roles/StagecoachProperties.hpp"
</syntaxhighlight>
|}


### Order of included files 

You should include any needed files in the following order:

* Include the class header file if this is an implementation of this class.
* Include any system libraries with angle brackets.
* Include anything else which uses angle brackets (3rd party libraries, etc.)
* Include files which start from the top level directory.
* Include files which are in the same folder as this file.

{| border="1" cellspacing="0" cellpadding="5" align="left" style="float:none;"
! Right

|- 
| valign="top" | 
<syntaxhighlight lang="cpp">
///file: entities/roles/Stagecoach.cpp

#pragma once

#include "Stagecoach.hpp"

#include <vector>
#include <cmath>

#include <boost/thread.hpp>
#include <boost/bind.hpp>

#include "entities/Agent.hpp"
#include "geospatial/Point2D.hpp"

#include "StagecoachProperties.hpp"

</syntaxhighlight>
|}


### Declaring and Defining Functions 

First, note that a function '''declaration''' includes only the function name, its parameters, and return value. This is sometimes called a ''function prototype''. On the other hand, a function '''definition''' contains the entire body of the function. 

As a general rule, your header files should contain only '''declarations'''. There are a few exceptions to this rule:
* Simple "get" and "set" functions may be defined in the header file if they do not require another file to be #included as a result.
* Constructors which do not contain any logic should be defined in the header file. Initializer lists are ok, but if you are doing anything inside the braces of the constructor it should go in the cpp file.
* Un-implemented functions should be defined inside the header file (and should throw a runtime_exception).
* Templates should usually be defined inside the header file.

Also, as a general rule, you should avoid putting a lot of logic into constructors, unless you fully understand how C++ manages constructor chaining. 

### Comments 

<syntaxhighlight lang="cpp">
/**
 * Saves data to the given file.
 *
 * @param fileName to save the data.
 * @return true if data was saved to the file, false otherwise.
 */
bool saveDataToFile(const string& fileName);
</syntaxhighlight>

### Including C system libraries 

When including C system libraries, prefer the syntax '''#include <cmath>''' over '''#include<math.h>'''. This makes it easier to determine when we are using system libraries and when we are using third-party libraries. 

This is a minor guideline (e.g., no need to go scouring the code base for "wrong" examples; just consider doing this in any new code.)

## Repository Conventions 

### Using Distributed Version Control 

Git distinguishes between the '''local''' repository on your computer, and the '''shared''' repository on the server.
Make sure you understand the difference, or the following guidelines will not make much sense.


### Single-Purpose Commits; Stable Pushes 

Each commit to your local repository should attempt to accomplish one single task '''or less'''. Do not lump all your changes into a single commit. Finally, once you are sure that your changes do not break existing code, push all your commits to the repository.

If, for example, you encounter an undocumented bug while adding a new feature, do not present both the bug fix and the feature as one commit. Instead, do one of the following:
* Stash your changes. Then, fix the bug and commit the bug fix. Un-stash your earlier changes, finish adding the new feature, and commit that. Now, push both commits to the shared repository.
* Commit your work on the feature. Then, fix the bug and commit the bug fix. Finally, finish your feature and commit that. Now, push all three commits to the shared repository.

Remember, the more local commits you make, the easier it is to detect which change caused a specific regression. That change can then be rolled back independently (or backported) if the commit history is sane.

Finally, multiple small commits are easier to merge than one big commit, in the event that someone else is working on the same file as you.