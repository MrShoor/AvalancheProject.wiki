## Initialization
### Allocate a rendered
    FMain := TavMainRender.Create(Nil);
    FMain.Window := Handle;
    FMain.Init3D();
    FMain.Camera.Eye := Vec(-1.6, 1.4,-2.0);
    FMain.Projection.FarPlane := 10.0;
    FMain.Projection.NearPlane := 0.1;  
### Allocate a frame buffer
    FFrameBuffer := Create_FrameBuffer(FMain, [TTextureFormat.RGBA, TTextureFormat.D32f]);
### Allocate program
    FProgram := TavProgram.Create(FMain);
    FProgram.Load('base', True);
### Create and load texture
    FTexture := TavTexture.Create(FMain);
    FTexture.TargetFormat := TTextureFormat.RGBA;
    FTexture.AutoGenerateMips := True;
    FTexture.TexData := LoadTexture('..\Media\tig.jpg', SIZE_DEFAULT, SIZE_DEFAULT, TImageFormat.A8R8G8B8);
### Generate vertex information
    GenCube(H, H, H, 1, 1, vert, ind);
    
    FCubeVertices := TavVB.Create(FMain);
    FCubeVertices.Vertices := vert;
    FCubeIndices := TavIB.Create(FMain);
    FCubeIndices.PrimType := ptTriangles;
    FCubeIndices.Indices := ind;
    FCubeIndices.CullMode := cmNone;
### Initialize camera controller
    cc := TavCameraController.Create(FMain);
    cc.CanRotate := True;
The allocated controller would accept the [[mouse input|Events-Notification#mouse-input-events]] messages and adjust camera position accordingly
## Rendering