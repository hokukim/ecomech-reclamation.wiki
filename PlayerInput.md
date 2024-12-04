```mermaid
classDiagram
PlayerInput--*InputDeviceFactory
InputDeviceFactory<..IInputDevice

class PlayerInput{
  +InputDeviceFactory : InputDeviceFactory
  +Start() void
  +Update() void
}

class InputDeviceFactory{
  +GetInputDevice(inputType: InputType) IInputDevice
}

class IInputDevice{
  +LeftKeys : HashSet&lt;Key&gt;
  +RightKeys : HashSet&lt;Key&gt;
  +UpKeys : HashSet&lt;Key&gt;
  +DownKeys : HashSet&lt;Key&gt;
  +JumpKeys : HashSet&lt;Key&gt;
  +InteractKeys : HashSet&lt;Key&gt;
  +ToggleInventoryKeys : HashSet&lt;Key&gt;
}
```