# Dd7to9 Status

For this page I will be talking about the status of the work to convert DirectX 1-7 to DirectX 9.  This is a more technical discussion.  For game compatibility check out this page here: [Dd7to9 Compatibility](/elishacloud/dxwrapper/wiki/DirectDraw-to-Direct3D9-Conversion)

## Table Key
Note | --Status--
-- | --
| The function is fully implemented. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
| The function is partially implemented.  It may work in some circumstances but not all. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
| The function is either not implemented at all or not enough to work correctly. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None


# DirectDraw Interfaces

## IDirectDraw

Function | Notes | -Support-
-- | -- | --
Compact() | Not implemented in DirectDraw. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
CreateClipper() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
CreatePalette() | Using Direct3D9 pixel shader for handling the palette colors.  Does not support `DDPCAPS_PRIMARYSURFACELEFT` flag. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
CreateSurface() | Does not support: CubeMaps, MipMaps, FourCCs, zBuffers, zPixels, StencelBuffers, YUV, DUDV, BumpDUDV, BumpLuminance, Luminance, Linear | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
DuplicateSurface() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
EnumDisplayModes() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
EnumSurfaces() | Does not support: DDENUMSURFACES_DOESEXIST, DDENUMSURFACES_MATCH, DDENUMSURFACES_CANBECREATED | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
FlipToGDISurface() | Does not properly flip to GDI surface. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetCaps() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetDisplayMode() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetFourCCCodes() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetGDISurface() | Does not properly get the GDI surface. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetMonitorFrequency() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetScanLine() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetVerticalBlankStatus() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
RestoreDisplayMode() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetCooperativeLevel() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetDisplayMode() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
WaitForVerticalBlank() | Loops until vertical blink. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetAvailableVidMem() | Does not always properly get the available memory. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetSurfaceFromDC() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
RestoreAllSurfaces() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
TestCooperativeLevel() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetDeviceIdentifier() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
StartModeTest() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
EvaluateMode() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None


## IDirectDrawSurface

Function | Notes | -Support-
-- | -- | --
AddAttachedSurface() | This function is emulated.  Does not fully replicate DirectDraw. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
AddOverlayDirtyRect() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Blt() | Does not support non-Windows raster operations, depth fill, zBuffer, alpha flags. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
BltBatch() | Does not support non-Windows raster operations, depth fill, zBuffer, alpha flags. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
BltFast() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DeleteAttachedSurface() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
EnumAttachedSurfaces() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
EnumOverlayZOrders() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Flip() | This function is emulated. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetAttachedSurface() | This function is emulated. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetBltStatus() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetCaps() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetClipper() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetColorKey() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetDC() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetFlipStatus() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetOverlayPosition() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetPalette() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetPixelFormat() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetSurfaceDesc() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
IsLost() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Lock() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
ReleaseDC() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Restore() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetClipper() | Clipper is being set, but does not do anything yet. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetColorKey() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetOverlayPosition() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
SetPalette() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Unlock() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
UpdateOverlay() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
UpdateOverlayDisplay() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
UpdateOverlayZOrder() | Not implemented. | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetDDInterface() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
PageLock() | Does nothing since `Blt()` is emulated. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
PageUnlock() | Does nothing since `Blt()` is emulated. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetSurfaceDesc() | Only supports `DDSD_LPSURFACE` flag. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetPrivateData() | Private Data may be deleted prematurely in some cases. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetPrivateData() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
FreePrivateData() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetUniquenessValue() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
ChangeUniquenessValue() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetPriority() | Priority can be set, but is not used. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetPriority() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetLOD() | LOD can be set, but MipMaps are not yet supported. | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetLOD() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full


## IDirectDrawClipper

Function | Notes | -Support-
-- | -- | --
GetClipList() | Ignores the RECT sent in. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetHWnd() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
IsClipListChanged() | Emulated and does not report the true state of the cliplist. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetClipList() | ClipList can be set, but is not used. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetHWnd() | HWnd can be set, but is not used. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial


## IDirectDrawPalette

Function | Notes | -Support-
-- | -- | --
GetCaps() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetEntries() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetEntries() | Does not support DDPCAPS_PRIMARYSURFACELEFT or DDPCAPS_ALPHA | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial


## IDirectDrawColorControl

Function | Notes | -Support-
-- | -- | --
GetColorControls() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetColorControls() | Color can be set, but is not used. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial


## IDirectDrawGammaControl

Function | Notes | -Support-
-- | -- | --
GetGammaRamp() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetGammaRamp() | Gamma can be set, but is not used. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial


# Direct3D Interfaces

## IDirect3D

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
EnumDevices() | Emulated and does not return correct flags in all cases. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
CreateLight() | |  ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
CreateMaterial() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
CreateViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
FindDevice() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
CreateDevice() | Does not properly handle the CLSID or the surface sent in to this function. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
CreateVertexBuffer() | Does not fully handle everything in the VertexBufferDesc that is sent in. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
EnumZBufferFormats() | Does not properly handle IID_IDirect3DRampDevice | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
EvictManagedTextures() | Dos not fully evict all managed surfaces. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial


## IDirect3DDevice

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetCaps() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SwapTextureHandles() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
CreateExecuteBuffer() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetStats() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Execute() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
AddViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DeleteViewport() | Does not properly handle a case where the viewport is the current one. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
NextViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Pick() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetPickRecords() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
EnumTextureFormats() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
CreateMatrix() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
SetMatrix() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetMatrix() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
DeleteMatrix() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
BeginScene() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
EndScene() | Does not properly present the changes made directly to the render target or primary surface. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetDirect3D() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetCurrentViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetCurrentViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetRenderTarget() | Only works when setting the surface specified in CreateDevice() | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetRenderTarget() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Begin() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
BeginIndexed() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Vertex() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Index() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
End() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetRenderState() | Does not support D3DRENDERSTATE_COLORKEYENABLE, D3DRENDERSTATE_COLORKEYBLENDENABLE, D3DRENDERSTATE_LINEPATTERN, D3DRENDERSTATE_ZVISIBLE, D3DRENDERSTATE_STIPPLEDALPHA, D3DRENDERSTATE_EXTENTS | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetRenderState() | Does not support D3DRENDERSTATE_COLORKEYENABLE, D3DRENDERSTATE_COLORKEYBLENDENABLE, D3DRENDERSTATE_LINEPATTERN, D3DRENDERSTATE_ZVISIBLE, D3DRENDERSTATE_STIPPLEDALPHA, D3DRENDERSTATE_EXTENTS | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetLightState() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetLightState() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetTransform() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetTransform() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
MultiplyTransform() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DrawPrimitive() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DrawIndexedPrimitive() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetClipStatus() | Just stored the status, does nothing with it.  Does not support D3DCLIPSTATUS_EXTENTS2 or D3DCLIPSTATUS_EXTENTS3 | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetClipStatus() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DrawPrimitiveStrided() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
DrawIndexedPrimitiveStrided() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
DrawPrimitiveVB() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
DrawIndexedPrimitiveVB() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
ComputeSphereVisibility() | Just returns all visible | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetTexture() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetTexture() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetTextureStageState() | Does not support D3DTSS_SRGBTEXTURE, D3DTSS_ELEMENTINDEX, D3DTSS_DMAPOFFSET | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetTextureStageState() | Does not support D3DTSS_SRGBTEXTURE, D3DTSS_ELEMENTINDEX, D3DTSS_DMAPOFFSET | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
ValidateDevice() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Clear() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetMaterial() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetMaterial() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetLight() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetLight() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
BeginStateBlock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
EndStateBlock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
PreLoad() | Just returns OK. | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
ApplyStateBlock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
CaptureStateBlock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
DeleteStateBlock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
CreateStateBlock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Load() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
LightEnable() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetLightEnable() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetClipPlane() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetClipPlane() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetInfo() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full


## IDirect3DViewport

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetViewport() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetViewport() | 'Scale homogeneous' Not Implemented | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
TransformVertices() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
LightElements() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
SetBackground() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetBackground() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
SetBackgroundDepth() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetBackgroundDepth() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Clear() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
AddLight() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
DeleteLight() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
NextLight() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetViewport2() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetViewport2() | 'clip volume' Not Implemented | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
SetBackgroundDepth2() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetBackgroundDepth2() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Clear2() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full


## IDirect3DTexture

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetHandle() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
PaletteChanged() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Load() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Unload() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full


## IDirect3DMaterial

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetMaterial() | D3DTEXTUREHANDLE and RampSize Not Implemented | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
GetMaterial() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetHandle() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Reserve() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Unreserve() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full


## IDirect3DLight

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
SetLight() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetLight() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full


## IDirect3DExecuteBuffer

Function | Notes | -Support-
-- | -- | --
Initialize() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Lock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Unlock() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
SetExecuteData() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
GetExecuteData() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
Validate() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Optimize() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None


## IDirect3DVertexBuffer

Function | Notes | -Support-
-- | -- | --
Lock() | Does not support DDLOCK_WRITEONLY | ![#ffcc01](https://via.placeholder.com/15/ffcc01/000000?text=+) Partial
Unlock() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
ProcessVertices() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
GetVertexBufferDesc() | | ![#22863a](https://via.placeholder.com/15/22863a/000000?text=+) Full
Optimize() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None
ProcessVerticesStrided() | | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) None