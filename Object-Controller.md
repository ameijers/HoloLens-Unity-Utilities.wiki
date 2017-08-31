This utility is called ObjectController and it allows you to control the size, rotation and position of a hologram as gameobject in your HoloLens application.  

## Adding the ObjectController via Editor
Make sure you have added all files in a folder of your assets in your Unity project. Than drag the ObjectController prefab onto a GameObject in the Hierarchy and make sure it becomes a child of that GameObject. Start configuring the settings and you are ready to go!

## Adding the ObjectController via code
Create an instance of the ObjectController as a GameObject. Than set the parent via transform.SetParent() to the GameObject you wish to control. Configure the settings of the component script ObjectController in your GameObject.

## Settings
The following settings are present

********ObjectToControl********  
This is the GameObject whic is controlled by the ObjectController

********LineWidth********  
Width of the line drawn between the controllers

********LineColor********  
Color of the line drawn between the controllers. Make sure that the lineShader is set. If not the lines will not be colored

********ControllerSize********  
The size of the controllers as a Vector3

********lineShader********  
A shader is needed to allow the lines being drawn in the specified color. The ObjectController has a Custom/ParticleShader in the project folder which can be used

********ControllerLayer********  
This specifies the Unity layer which can be used for the controllers to be hit. You can use the same layer to create a cursor which can be used to visualize the selection. When a controller is hit, the size of the controller gets larger.

    public float OutboundOfObject = .1f;

    [Header("Rotation")]
    public float RotationSensitivity = 10.0f;

    [Header("Sizing")]
    public float ResizeSensitivity = .5f;

    public Vector3 MinimalSize = new Vector3(.1f, .1f, .1f);

    public Vector3 MaxiumSize = new Vector3(1f, 1f, 1f);

    [Header("Positioning")]
    public int PositionLayer = 0;

    public float PositionHitdistance = .25f;

    public float PositionDistance = 2.5f;


