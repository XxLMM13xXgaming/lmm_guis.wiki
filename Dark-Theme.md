# This is a GREAT theme for simple addons! Has a little blue pop and is easy to use and make other elements for!

## Functions

**LMMGUIDarkThemeMain(frame)**

This will paint a frame with a title AND add a close button!

_Preview:_

`local DFrame = vgui.Create( "DFrame" )`

`DFrame:SetSize( 500, 65 )`

`DFrame:SetPos(0,0)`

`DFrame:SetDraggable( true )`

`DFrame:MakePopup()`

`DFrame:SetTitle( "" )`

`DFrame:ShowCloseButton( false )`

`LMMGUIDarkThemeMain(DFrame, "Testing!")`