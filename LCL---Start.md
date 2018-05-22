In order to make a project in LCL, one would need to download Avalanche and AvalancheUtils packages.
They should be compiled (no need to rebuild Lazarus IDE) and used by (added to list of Used Packages) of the project.

Avalanche only supports Windows at this point. 

## Start
Create a New Application project. A project with a single form is what we need.

Open "Project Options" and select "Application".

On the right side find "For Windows" section and uncheck "Use manifest file to enable themes"

Theme drawing might come in conflict with GAPI drawing (especially OpenGL)

## Initialization and Release
Declare a TavMainRender object. In this example it would be a field in TForm.
```pascal
  TForm1 = class(TForm)  
    ...
  public
    { public declarations }
    FMain : TavMainRender; // doesn't have to be a member of TForm, but ok for this example
  end;
```

Create both FormCreate and FormDestroy events and assign their bodies as following.
```pascal
procedure TForm1.FormCreate(Sender: TObject);
begin
  // TavMainRender doesn't follow FPC, TComponent structure. Thus the parent passed should be nil (in this case)
  FMain := TavMainRender.Create(Nil);  // creating the object
  FMain.Window := Self.Handle;         // assigning system Window handle. (it should be created by this time
  FMain.Init3D();                      // initializing 3D GAPI. By default it would select OpenGL
                                       // you can call it like this: FMain.Init3D(apiDX11); for Direct X 11
end;

procedure TForm1.FormDestroy(Sender: TObject);
begin
  FMain.Free;   // release and clean
  FMain:=nil;
end;      
```
## Rendering
of emptiness.
As mention earlier Paint event would be used, thus it's a good time to assign FormPaint event.
```pascal
procedure TForm1.FormPaint(Sender: TObject);
begin
  if not Assigned(fMain) then Exit; // in case paint event comes before or after FMain is assigned
  FMain.Bind;                       // binding the rendering context 
  try
    FMain.Present;                  // swapping the buffers, presenting the contents (which is now blank)
                                    // to the window
  finally
    FMain.Unbind;                   // releasing the rendering context
  end;
end;
```

### Rendering Emptiness of Color
TavMainRender provide Clear method, to fill out the current rendering target (in our case it's the backbuffer) if a certain color. It also allows to clear other buffers (such as depth buffer, etc..). In this example we simply want to fill out the back buffer with a certain color, before showing it on the screen.

The first parameter accepts TVec4 describing the color.
There's no (?) function withing Avalanche project itself to conveniently initialize TVec4 structure.

Instead we'd right our own, that accepts R(ed),G(reen) and B(lue) color components as well as would assume that A(lpha) component defaults to 1. 
The code is of function Vec4RGB is straight forward and is given below.

We add the Clear() method call right before the call to Present() method.

```pascal
function Vec4RGB(r,g,b: single; alpha: single=1): TVec4;
begin
  Result.f[0]:=r;
  Result.f[1]:=g;
  Result.f[2]:=b;
  Result.f[3]:=alpha;
end;

procedure TForm1.FormPaint(Sender: TObject);
begin
  if not Assigned(fMain) then Exit;
  FMain.Bind;
  try
    FMain.Clear( Vec4RGB(0,0.75,0.5)); // greenish fill color
    // FMain.Clear( Vec4RGB(random,random,random)); // WARNING!!! resizing of the window might make you sick 
    FMain.Present;
  finally
    FMain.Unbind;
  end;
end;
```