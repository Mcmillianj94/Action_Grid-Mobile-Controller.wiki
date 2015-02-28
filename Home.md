#Welcome to the Action_Grid-Mobile-Controller wiki!

##Set-Up
To Set-up Action_Grid simply download the GitHub project then copy and paste the .h/.m files into your project.

##Functions
#### Init
######Square Style
-(id)initWithScene: (SKScene*)scene actionSpaceSelectedColor: (UIColor*)asSelectedColor actionSpaceBorderColor: (UIColor*)asBorderColor actionSpaceSize: (float)asSize;

_Scene_ - Pass in the scene which holds this object.

_ActionSpaceSelectedColor_ - Pass in an UIColor object to specify what color the Action_Space changes when selected.

_ActionSpaceBorderColor_ - Pass in UIColor object to specify what color you want the border of the Action_Spaces

_ActionSpaceSize_ - Defines the height and width of each ActionSpaces (9 Total)

######Circle Style
-(id)initWithSceneForCircleStyle: (SKScene*)scene actionSpaceSelectedColor: (UIColor*)asSelectedColor actionSpaceBorderColor: (UIColor*)asBorderColor actionSpaceRadius: (float)asRadius;

_SceneForCircleStyle_ - Makes the style circle, Pass in Scene that holds this object

_ActionSpaceSelectedColor_ - Pass in an UIColor object to specify what color the Action_Space changes when selected.

_ActionSpaceBorderColor_ - Pass in UIColor object to specify what color you want the border of the Action_Spaces

_ActionSpaceRadius_ - Defines the Radius of each action space

#### CountAction Functions
These are the methods called based on the count of the touchedActionSpaces Array. Once inside the method it sets each index of the array to a variable so you know the order the Action Spaces were selected.

When inside of these functions use if-statements to set the actions based on which Action_Spaces were selected and what order the were selected in.

##Note
This is one of my first open projects Questions, Comments and Concerns welcome as well as feedback on any aspect of the project (code, instructions, wireframe etc...)
Thanks have a great day!