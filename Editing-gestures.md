The standalone program `wstroke-config` can be used to edit gestures and corresponding actions. The interface should be familiar to users of [Easystroke](https://github.com/thjaeger/easystroke).

![](https://github.com/dkondor/wstroke/blob/master/example/config.png)

Each row corresponds to a configured gesture, along with the necessary information about it:
 - Stroke: this is the gesture shape; this can be edited by double clicking on the image or by clicking on the "Record stroke" button (see below for more details)
 - Name: this is a display name for the gesture (it can be anything)
 - Type: this is the type of action carried out (see below for an explanation for action types)
 - Details: this is any additional information needed to carry out the action (e.g. detailed action, or keypress combination)

### Editing gestures

Double clicking on the gesture image or clicking on the "Record stroke" button brings up a separate dialog that allows recording a new gesture shape. This can be done by drawing on the white canvas in the dialog. By default, this should be done by a different button than the one configured for gestures, so that the drawing attempt is not interpreted as a gesture itself if wstroke is enabled. (Adding `wstroke-config` to the list of exceptions can be used to allow recording with the real gesture button.)

### Action types

 - Command: a program name can be given in the Details field; the gesture triggers this program to be run
 - Key: a keypress (or combination) is emulated. Key combinations can be recorded by clicking in the Details column.
 - Ignore: Pressing and holding a modifier key is emulated until the next mouse click. Note that this currently only works with mouse clicks and not with other keyboard keys (any idea to fix this is welcome). To record the modifier, press it together with _any_ regular key.
 - Button: a mouse button click is emulated.
 - Global Action: an action on the desktop is triggered (specified in Details). Currently supported actions are starting Scale or Expo (if these plugins are enabled) and opening `wstroke-config`.
 - WM Action: an action is triggered on the currently active view (the view under the pointer when starting the gesture in the default configuration). Possible actions include moving, closing, minimizing or resizing the view.
 - Custom Plugin: triggers the activator of another Wayfire plugin, given by the Details column. Activator names can be found in the plugin's XML metadata (e.g. [here](https://github.com/WayfireWM/wayfire/tree/master/metadata) or under `/usr/local/share/wayfire/metadata/` on a typical installation). E.g. `grid/slot_r` will tile the currently active view to the right. Note that this only works for plugins that implement the new [IPC interface](https://github.com/WayfireWM/wayfire/issues/1811). Beyond the interactions already available as Global or WM Actions, this currently means the Grid plugin. Two examples are given in the [example config](https://github.com/dkondor/wstroke/blob/master/example/actions-wstroke) for tiling views on the left or right.

### App-specific gestures and actions

It is possible to customize gestures and actions based on the target app (i.e. the app under the pointer or the currently active app, based on the settings). These can be accessed by the "Applications" section on the top. Apps are arranged in a tree: lower levels inherit gesture and actions from upper levels, but can also override some of them. Actions that are overridden are shown in bold in the list. E.g. in the example configuration, the gestures for changing tabs are overridden for gedit, since it uses a different key combination than usual.

![](https://github.com/dkondor/wstroke/blob/master/example/config_apps.png)

Apps can be arranged in groups as well to share some of the overridden actions.

See also the "Application and Groups" section of the [original Easystroke documentation](https://github.com/thjaeger/easystroke/wiki/Documentation) for more details.

### Exceptions

On a separate tab, apps can be added for which gestures are completely disabled. This can be useful e.g. if an app already interprets dragging with the gesture button.

