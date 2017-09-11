TavMainRender is the primary class providing the base rendering maintenance functions of Avalanche Project.
It should the first class created in a project, following by the initialization of 3D-Graphics API (which in its turn requires that TavMainRender has been associated with a system window).

Rendering a scene, requires MainRender to perform binding to a window, followed by rendering the scene, blitting buffers and presenting the resulting screen to the user. Finishing the rendering process with unbinding. 

## Methods and  Properties

### Time related
* [function Time64](#time64)
* [function Time](#time)
* [function BindTime](#bindtime64)
* [procedure ProcessTimerEvents](#processtimerevents)
* [property UpdateStatesInterval](#updatestatesinterval)
### Rendering related
* [function ActiveApi](#activeapi)
* [function Inited3D](#inited3d)
* [procedure Init3D](#init3d)
* [procedure Free3D](#free3d)
* [function Context](#context)
* [function States](#states)
* [function Bind](#bind)
* [function Binded](#binded)
* [procedure Unbind](#unbind)

* [procedure Clear](#clear)
* [procedure Flush](#flush)
* [procedure Present](#present)

* [property FrameID](#frameid)
* [property Camera](#camera)
* [property Projection](#projection)
* [property Cursor](#cursor)
### Window management
    procedure InvalidateWindow;
    procedure Dispatch(var message); override;
    property Window: TWindow read GetWindow write SetWindow;
    property WindowSize: TVec2i read GetWindowSize;
 
## Time Related ##
### ProcessTimerEvents

    procedure ProcessTimerEvents;

### UpdateStatesInterval

    property UpdateStatesInterval: Integer read FUPS write FUPS;

### Time64

    function Time64: Int64;

Number of milliseconds? Seconds? counts? passed since the start.
### Time

    function Time: Double;

Number of milliseconds? Seconds? counts? passed since the start.
### BindTime64

    function BindTime64: Int64;

Returns the ticks count when then the graphic API was bound

## Window management

### InvalidateWindow

    procedure InvalidateWindow;

Notifies that underlying OS that the system window that is associated with the MainRender must be repainted as soon as possible. The method doesn't call the rendering right away, instead the rendering will occur as soon as possible via message loop used by OS.

### Window

    property Window: TWindow read GetWindow write SetWindow;

Returns/sets associated window Handle. For Windows it's HWND structure.

### WindowSize

    property WindowSize: TVec2i 

Returns the client rectangle, within the window coordinates. If no window is associated returns (0,0) size

### Dispatch

    procedure Dispatch(var message); 

Window-ism to dispatch a TMessage structure