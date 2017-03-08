## Code Style
To ensure **consistency** and better **understanding of the code**, our project is going  to grow using the following code guidelines:
### Initialization
**All variables** HAVE TO BE **initialized**, when possible, when they are defined, to **avoid crashes and unexpected behaviours** on release mode. Keep in mind that release optimizes everything and it's possible that it does not even care of a non initialized variable. 

More info here: <http://softwareengineering.stackexchange.com/questions/223862/how-important-is-to-initialize-a-variable>.
```C++
char      c = 0;
int       i = 0;
uint      ui = 0;
float     f = 0.0f;
bool      b = false;
char*     ch = nullptr;
enum_type e = enum_type::null;
Pointer*  p = nullptr;
SDL_Rect  r = NULLRECT;
SDL_Color co = NULLCOLOR;
iPoint    ip = NULLPOINT;
fPoint    fp = NULLPOINT;
```
**Its very important, please do it.**
### Comments and code structure
Since there is a lot of people looking at the same code, it's important to use the comments tool to make the life easier to everyone. Comments should be used to **explain pieces of code that are doing a defined task**, or in any part that could be **hard to understand**.
It's also useful to **comment functions on the header** since VS shows this comment when putting the mouse over a function in any place of the code.
```C++
// This function is doing something
void Function();
```

When coding, it's also mandatory to **use spacing**, for easy code readability and **avoid visual saturation**.

**This is bad:**  
```C++ 
if (LookForTarget()) PathToTarget();
if (base_path_index < base_path.size()) {
iPoint map_pos = App->map->WorldToMap(GetPos().x, GetPos().y);
if (map_pos.DistanceTo(base_path.at(base_path_index)) < 2)
move_state = Move_FollowBasePath;
}
```
**This is good:**  
```C++ 
if (LookForTarget())
    PathToTarget();

if (base_path_index < base_path.size()) 
{
    iPoint map_pos = App->map->WorldToMap(GetPos().x, GetPos().y);

    if (map_pos.DistanceTo(base_path.at(base_path_index)) < 2)
        move_state = Move_FollowBasePath;
}
```
### Brackets
It's obliged to place brackets down the function/loop/... to improve readability and easy indentation visualization to define code blocks. 
```C++ 
void GoodBrackets
{
   ...
}
```

### Naming conventions
Basic variables should be created using lowercase and **underscore between words**.
```C++
int good_name; 
```
The variable name should explain **in the minimum amount of words**, what is it's **function** or **what is it doing**. This is extrapolable to all code naming.
### Enums
Enum name and variables will also be named using lowercase and underscore between words.
On every enum, it's mandatory to **create a null variable** that will reference nothing and will be used for initialization.
```C++
enum good_enum
{
    null,
    variable1,
    variable2,
    variable3,
} 
``` 
In the moment that in the code we need to use an enum variable, it must be done always **using namespace definition** to **avoid name collisions**.
```C++
good_enum::variable1;
``` 
### Defines 
Defines have to be created using **caps** and **underscore between words**.
```C++
#define GOOD_DEFINE 
``` 
### Structs 
Structs will also be named with **lowercase** and **underscore between words**.
```C++
struct good_struct;
``` 
### Classes
Classes naming should be done using **uppercase for the first letter of each word**, and **no spacings**.
```C++
class GoodClass;
```
It's important not to use classes when we don't need any variable private or any type of inheritance.
Also, name variables on structs and classes should be placed **at the same distance**.
```C++
class GoodClass
{
public:
   int         var = 0;
   list<Class> my_list;
   float       fl = 0.0f
}
```
### Functions
Functions will be named as classes: **uppercase for the first letter of each word**, and **no spacings**.
```C++
void GoodFunction();
```
### Branching Policy
- 'master' branch will only be used to merge finished versions from 'development' branch, already tested by QA.
- Every version will be pushed in 'development' branch at the deadline.
- Every version will have a branch, for example '2.0', '3.0'. 
- Every code block referent to a new feature will be developed in a separate branch, for example 'turrets' branch. Once finished, the branch will be merged to the current development branch version.

### Target Hardware
- Windows 7 or higher.
- Able to run in low-specs machines. 
```
Tests will be performed on an 2016 HP Laptop, Intel inside, 4gb Ram, no gaming graphics card, Win 10. 
```

### Performance budget
The game will be locked by default with Vsync at 60 fps, but without it, it must run in top of 100 fps on low-specs computers, 300-400 on mid-specs, and 800 > fps on high-specs. 

Runtime ms acceptance:
```
- Game starting and loading: 6000 ms, 
- Map printing: 6 - 10 ms.
- Entities logic and printing: 1 ms.
- Spells logic and printing: 0.5 ms.
- UI: 3 ms.
- Audio: 1 ms
```
## UML
Click on the image to see the UML.
[![Alt Description](https://github.com/rogerta97/Project2_Zelda/blob/master/Wiki%20Images/Uml_Image.png?raw=true)](https://www.gliffy.com/go/publish/11852742)

## Version List
Our project is going the be developed during 10 main releases. 
- v0.1 - 2D Engine:
```
- Viewports basic implementation.
- GamePad input detection at any point.
- UI system polish.
- Console implementation.
- Physics implementation.
- Animation control.
- Collision control.
```
- v0.2 - Prototype
```
- Viewports polish.
- Map design.
- Players management.
- Link implemented
- Players UI basic implementation.
- Minions basic implementation.
```
- v0.3 - UI Elements
```
- Initial menu implemented(starting game, player choosing).
- Players UI polish.
- Shop items basic implementation.
```
- v0.4 - Horizontal Slice
```
- Player picking fully implemented.
- Player spawning.
- Towers fully implemented.
- Minions fully implemented.
- Player is able to start and finish a game.
```
- v0.5 - Vertical Slice
```
- Quest system implemented.
- Navi basic implementation.
- Jungle camps basic implementation.
- Zelda basic implementation.
- Shop fully implemented.
```
- v0.6 - Jungle
```
- Navi fully implemented.
- Quest randomization.
- Jungle camps implementation.
- Zelda basic implementation.
```
- v0.7 - Quests
```
- Quest fully implemented.
- Jungle fully implementation.
- Ganon basic implementation.
- Zelda fully implemented.
```
- v0.8 - Ganon
```
- Ganon fully implemented.
- Sounds implementation.
```
### Development Freeze
- v0.9 - Alpha
```
- UI Polish.
- Players polish.
- Gameplay balancing.
- Bug detection.
```
- v1.0 - Gold
```
- All Audio implemented.
- All mechanics working.
- All UI working
- Bug free.
```
### Delivery Method
The game will be delivered on on every milestone using a .zip, containing a folder with the executable, dlls and config.xml, and the remaining files will be placed in the data.zip within folders, organized in audio, textures, gui, etc...

We are also using Appveyor for constant release drafts on github, for every commit.

[Back to Home](Home)