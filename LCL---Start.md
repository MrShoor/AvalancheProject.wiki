In order to make a project in LCL, one would need to download Avalanche and AvalancheUtils packages.
They should be compiled (no need to rebuild Lazarus IDE) and used by (added to list of Used Packages) of the project.

Avalanche only supports Windows at this point. 

## Start
Create a New Application project. A project with a single form is what we need.

## Painting and Preventing Background Erase
We'll attempt to draw within OnPaint (Windows WN_PAINT) event. 
WinAPI would constantly try to draw the form background and this must be prevented, otherwise it would erase anything drawn by Avalanche project. 

Add the following method to the form
```pascal
  TForm1 = class(TForm)
    ...
  public
    { public declarations }
    procedure EraseBackground(DC: HDC); override;
  end
```
and implement it as following:
```pascal
  procedure TForm1.EraseBackground(DC: HDC);
  begin
     // prevent WinAPI from drawing
  end;
```
## Initialization and Release
Declare a TavMainRender object. In this example it would be a field in TForm.
```pascal
  TForm1 = class(TForm)  
    ...
  public
    { public declarations }
    FMain : TavMainRender; // doesn't have to be a member of TForm, but ok for this example
    procedure EraseBackground(DC: HDC); override;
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