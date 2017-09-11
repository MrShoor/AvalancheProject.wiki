The event notification system is based on FPC/Delphi run-time [Dispatch() mechanism](https://www.freepascal.org/docs-html/ref/refsu31.html#x82-1040006.5.7).
Any object inheriting from [[TavObject|TavObject]] within the objects hierarchy could get a notification from the main engine about a particular event. In order to handle it, the object must declare a message handler

    procedure EMWindowDestroy(var msg: TavMessage); message EM_WINDOWDESTROY;

using [message]((https://www.freepascal.org/docs-html/ref/refsu31.html#x82-1040006.5.7)) keyword to identify the event that the mechanism need to process.

Each event is delivered via TavMessage structure, that contains the information about event

## Event Message

Each event is provided with an information about it. The information comes as a record (passed via Dispatch call).

The actual structure of the record is event dependent. 

The most common structure used is:
   
    TavMessage = packed record   
      msg    : Cardinal;
      param  : Integer;
      sender : TObject;
      result : boolean;
    end;

(Why packed? the structure is not serialized; should it be faster for CPU to process an unpacked record?)

* **msg** - contains the code of the event (the engine events are described below)
* **param** - is the additional data about event. It's event dependant
* **sender** - the source of the event 
* **result** - the indicator for broadcasting; if setup at true, the broadcasting stops

(if Message structure is event dependent, how can one the engine  "result" to stop the broadcast)
## Broadcasting

todo: describe methods

## Events

Here's the list of basic events 

### EM_NONE              
   EM_NONE = $0000;

### EM_UPS (Process Timer Event)

    EM_UPS = $0010;

The message is triggered by [[ProcessTimerEvents|TavMainRender#processtimerevents]] method. **param** indicates the number of time intervals passed since the last call of the event. The "logical" time passed could be calculated as [[UpdateStatesInterval|TavMainRender#updatestatesinterval]] * param. 

### EM_MOUSEDOWN, EM_MOUSEUP, EM_MOUSEDBLCLICK, EM_MOUSEMOVE, EM_MOUSEWHEEL (Mouse Input)
    EM_MOUSEDOWN         = $0020;
    EM_MOUSEUP           = $0021;
    EM_MOUSEDBLCLICK     = $0022;
    EM_MOUSEMOVE         = $0023;
    EM_MOUSEWHEEL        = $0024;

Each event is using Mouse event structure (not TavMessage)

    TavMouseBtnMessage = packed record
      msg       : Cardinal;
      button    : integer; // 0=nothing 1=left 2=right 3=middle 4=xbutton1 5=xbutton2
      xPos      : integer;
      yPos      : integer;
      wheelShift: integer;
      shifts    : TShifts;
      result    : boolean; //setup at true if message is processing (broadcasting will be stopped)
    end;

The event is typically triggered by an underlying operating system to indicate an input action.

(...in the rendering engine... yes. But it's for your own convenience!)
### EM_KEYDOWN
  EM_KEYDOWN           = $0030;

### EM_KEYUP
  EM_KEYUP             = $0031;

### EM_CHAR
  EM_CHAR              = $0032;

### EM_WINDOWDESTROY
  EM_WINDOWDESTROY     = $0100;

### EM_3D_AFTER_INIT
  EM_3D_AFTER_INIT     = $0101;

### EM_3D_BEFORE_FREE
  EM_3D_BEFORE_FREE    = $0102;

### EM_3D_AFTER_FREE
  EM_3D_AFTER_FREE     = $0103;

### EM_EVENTS_START_CONTROLS
  EM_EVENTS_START_CONTROLS = $0200;

### EM_EVENTS_END_CONTROLS
  EM_EVENTS_END_CONTROLS   = $02FF;  