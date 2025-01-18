# Dd7to9 Status

For this page I will be talking about the status of the work to convert DirectX 1-7 to DirectX 9.  This is a more technical discussion.  For game compatibility check out this page here: [Dd7to9 Compatibility](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion)

## Table Key
Note | --Status--
-- | --
| The function is fully implemented. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
| The function is partially implemented.  It may work in some circumstances but not all. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
| The function is either not implemented at all or not enough to work correctly. | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None


# DirectDraw Interfaces

## IDirectDraw

Function | Notes | -Support-
-- | -- | --
Compact() | Not implemented in DirectDraw. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateClipper() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreatePalette() | Using Direct3D9 pixel shader for handling the palette colors.  Does not support `DDPCAPS_PRIMARYSURFACELEFT` flag. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
CreateSurface() | Does not support: CubeMaps, zPixels, BumpDUDV, BumpLuminance, Linear | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
DuplicateSurface() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EnumDisplayModes() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EnumSurfaces() | Does not support: DDENUMSURFACES_DOESEXIST, DDENUMSURFACES_MATCH, DDENUMSURFACES_CANBECREATED | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
FlipToGDISurface() | Does not properly flip to GDI surface. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetCaps() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetDisplayMode() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetFourCCCodes() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetGDISurface() | Does not properly get the GDI surface. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetMonitorFrequency() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetScanLine() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetVerticalBlankStatus() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
RestoreDisplayMode() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetCooperativeLevel() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetDisplayMode() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
WaitForVerticalBlank() | Loops until vertical blink. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetAvailableVidMem() | Does not always properly get the available memory in all cases. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetSurfaceFromDC() | Not implemented. | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
RestoreAllSurfaces() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
TestCooperativeLevel() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetDeviceIdentifier() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
StartModeTest() | Not implemented. | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
EvaluateMode() | Not implemented. | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None


## IDirectDrawSurface

Function | Notes | -Support-
-- | -- | --
AddAttachedSurface() | This function is emulated.  Does not supporting adding MipMaps through this function. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
AddOverlayDirtyRect() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Blt() | Partially emulated. Does not support non-Windows raster operations, depth fill, zBuffer, alpha flags. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
BltBatch() | Same as Blt() | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
BltFast() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DeleteAttachedSurface() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EnumAttachedSurfaces() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EnumOverlayZOrders() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Flip() | This function is emulated. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetAttachedSurface() | This function is emulated. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetBltStatus() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetCaps() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetClipper() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetColorKey() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetDC() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetFlipStatus() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetOverlayPosition() | | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetPalette() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetPixelFormat() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetSurfaceDesc() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
IsLost() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Lock() | May have issues with concurrent locks to the same surface | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
ReleaseDC() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Restore() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetClipper() | Clipper is being set, but does not do anything yet. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
SetColorKey() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetOverlayPosition() | Just stored the position value | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
SetPalette() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Unlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
UpdateOverlay() | Uses Blt to emulate this.  Does not support DDOVER_AUTOFLIP, alpha flags, BOB, interleaving, scale factors, dirty rect or refreashing overlay | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
UpdateOverlayDisplay() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
UpdateOverlayZOrder() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
GetDDInterface() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
PageLock() | Does nothing since it is not needed for `Blt()` in dxwrapper. | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
PageUnlock() | Does nothing since it is not needed for `Blt()` in dxwrapper. | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
SetSurfaceDesc() | Only supports `DDSD_LPSURFACE` flag. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
SetPrivateData() | Private Data may be deleted prematurely in some cases. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetPrivateData() | Private Data may be deleted prematurely in some cases. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
FreePrivateData() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetUniquenessValue() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
ChangeUniquenessValue() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetPriority() | Priority can be set, but is not used. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetPriority() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetLOD() | LOD can be set, but is not used. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetLOD() | Not always getting the correct LOD | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial

## IDirectDrawClipper

Function | Notes | -Support-
-- | -- | --
GetClipList() | Ignores the RECT sent in. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetHWnd() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
IsClipListChanged() | Emulated and does not report the true state of the cliplist. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
SetClipList() | ClipList can be set, but is not used. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
SetHWnd() | HWnd can be set, but is not fully used. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial


## IDirectDrawPalette

Function | Notes | -Support-
-- | -- | --
GetCaps() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetEntries() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetEntries() | Does not support DDPCAPS_PRIMARYSURFACELEFT or DDPCAPS_ALPHA | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial


## IDirectDrawColorControl

Function | Notes | -Support-
-- | -- | --
GetColorControls() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetColorControls() | Color can be set, but is not used. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial


## IDirectDrawGammaControl

Function | Notes | -Support-
-- | -- | --
GetGammaRamp() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetGammaRamp() | Using a shader for gamma support. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


# Direct3D Interfaces

## IDirect3D

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EnumDevices() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateLight() | |  ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateMaterial() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
FindDevice() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateDevice() | Does not properly handle the CLSID sent in to this function. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
CreateVertexBuffer() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EnumZBufferFormats() | Does not properly handle IID_IDirect3DRampDevice. | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
EvictManagedTextures() | Just returns OK, as texture eviction happens automatically in Direct3D9. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


## IDirect3DDevice

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetCaps() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SwapTextureHandles() | This function is emulated. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateExecuteBuffer() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetStats() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Execute() | Does not support D3DOP_PROCESSVERTICES and D3DOP_SPAN.  Partial support for D3DOP_SETSTATUS and D3DOP_BRANCHFORWARD | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
AddViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DeleteViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
NextViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Pick() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
GetPickRecords() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
EnumTextureFormats() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateMatrix() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetMatrix() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetMatrix() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DeleteMatrix() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
BeginScene() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EndScene() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetDirect3D() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetCurrentViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetCurrentViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetRenderTarget() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetRenderTarget() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Begin() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
BeginIndexed() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Vertex() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Index() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
End() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
GetRenderState() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetRenderState() | Does not support D3DRENDERSTATE_FLUSHBATCH, D3DRENDERSTATE_COLORKEYBLENDENABLE, D3DRENDERSTATE_LINEPATTERN, D3DRENDERSTATE_ZVISIBLE, D3DRENDERSTATE_STIPPLE, D3DRENDERSTATE_EXTENTS, among others | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetLightState() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetLightState() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetTransform() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetTransform() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
MultiplyTransform() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DrawPrimitive() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DrawIndexedPrimitive() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetClipStatus() | Just stored the status, does nothing with it.  Does not support D3DCLIPSTATUS_EXTENTS2 or D3DCLIPSTATUS_EXTENTS3 | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetClipStatus() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DrawPrimitiveStrided() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
DrawIndexedPrimitiveStrided() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
DrawPrimitiveVB() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DrawIndexedPrimitiveVB() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
ComputeSphereVisibility() | Just returns all visible | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetTexture() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetTexture() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetTextureStageState() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetTextureStageState() | Does not support D3DTSS_SRGBTEXTURE, D3DTSS_ELEMENTINDEX, D3DTSS_DMAPOFFSET | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
ValidateDevice() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Clear() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetMaterial() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetMaterial() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetLight() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetLight() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
BeginStateBlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
EndStateBlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
PreLoad() | Just returns OK, as texture as there is no need to preload textures in Direct3D9. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
ApplyStateBlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CaptureStateBlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DeleteStateBlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
CreateStateBlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Load() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
LightEnable() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetLightEnable() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetClipPlane() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetClipPlane() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetInfo() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


## IDirect3DViewport

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetViewport() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetViewport() | 'Scale homogeneous' Not Implemented | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
TransformVertices() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
LightElements() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
SetBackground() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetBackground() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetBackgroundDepth() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
GetBackgroundDepth() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Clear() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
AddLight() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
DeleteLight() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
NextLight() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetViewport2() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetViewport2() | 'clip volume' Not Implemented | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
SetBackgroundDepth2() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
GetBackgroundDepth2() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None
Clear2() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


## IDirect3DTexture

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetHandle() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
PaletteChanged() | Just returns OK, as there is no need to notify a texture about the palette change as it happens automatically with the current implementation. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Load() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Unload() | Just returns OK, as texture unloading happens automatically in Direct3D9. | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


## IDirect3DMaterial

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetMaterial() | RampSize Not Implemented | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
GetMaterial() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetHandle() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Reserve() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Unreserve() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


## IDirect3DLight

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetLight() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetLight() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


## IDirect3DExecuteBuffer

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Lock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Unlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
SetExecuteData() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetExecuteData() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Validate() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Optimize() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full


## IDirect3DVertexBuffer

Function | Notes | -Support-
-- | -- | --
Lock() | Does not support DDLOCK_WRITEONLY | ![#ffcc01](https://placehold.co/15x15/ffcc01/ffcc01.png) Partial
Unlock() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
ProcessVertices() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
GetVertexBufferDesc() | | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
Optimize() | Just returns ok, as may not be needed for Direct3D9 | ![#22863a](https://placehold.co/15x15/22863a/22863a.png) Full
ProcessVerticesStrided() | | ![#f03c15](https://placehold.co/15x15/f03c15/f03c15.png) None