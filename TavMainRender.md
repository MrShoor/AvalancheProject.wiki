TavMainRender is the primary class providing the base rendering maintenance functions of Avalanche Project.
It should the first class created in a project, following by the initialization of 3D-Graphics API (which in its turn requires that TavMainRender has been associated with a system window).

Rendering a scene, requires MainRender to perform binding to a window, followed by rendering the scene, blitting buffers and presenting the resulting screen to the user. Finishing the rendering process with unbinding. 

## Methods and  Properties

### Time related
    procedure ProcessTimerEvents;
    property UpdateStatesInterval: Integer read FUPS write FUPS;
    function Time64: Int64;
    function Time: Double;
    function BindTime64: Int64;
### Rendering related
    function ActiveApi: T3DAPI;
    function Inited3D: Boolean;
    procedure Init3D();
    procedure Free3D;
    function Context: IRenderContext;
    function  States: IRenderStates;
    function  Bind: boolean;
    function  Binded: boolean;
    procedure Unbind;

    procedure Clear();
    procedure Flush;
    procedure Present;

    FrameID: Int64 
    Camera: TavCamera 
    Projection: TavProjection
    Cursor: TavCursor 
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