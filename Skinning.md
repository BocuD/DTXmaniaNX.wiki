## Skin Editor

<img width="736" height="822" alt="image" src="https://github.com/user-attachments/assets/be3e3fec-e6fa-4ce4-9ac3-16f56f019e80" />

The skin editor can be opened by first pressing `CTRL + I` and then opening it from the `Window` menu. 
When a skin is loaded, any changes made to the active stage using the Hierarchy and Inspector windows can be saved using the `Save Changes` option. This will serialize the stage hierachy as it is right now, as well as any components used by that stage. Note that any elements highlighted in red will not be saved, as these currently don't support skinning.

## Hierarchy and Inspector

<img width="1166" height="731" alt="image" src="https://github.com/user-attachments/assets/74871e4d-1b05-4d80-b341-539e459a3205" />

These are the main windows that you interact with to edit the skin. The hierarchy shows each element in the stage, according to its hierarchical relationship. Moving, scaling, or otherwise transforming an element will move its children as well. Elements can be selected in the hierarchy, and then edited from the inspector. The inspector shows all editable properties for the selected element.

## File structure overview
Skinning is handled through a few new systems. Skins are located inside the game directory in the `Skins` folder. A skin is built up from a few components, located in these folders:
- /Layout/*
- /Components/*
- /Resources/*

## /Layout/*
These are files containing the hierarchy for stages. When a new skin is created, it will not contain any stage layouts yet, until you save the current stage at least once using the skin editor.

Not all stages can currently be skinned, as the system is still in development.

| Stage | Supported  | Layout name  |
|---|---|---|
| Startup       | Full* | Startup_1.json |
| Title screen  | Full | Title_2.json  |
| Config | Full | Config_3.json  |
| Song Selection | Full | SongSelection_4.json |
| Song loading | Partial | SongLoading_5.json |
| Performance | No - support will be added soon | Performance_6.json |
| Result | Partial | Result_7.json |
| Closing | Full* | End_8.json |

*These stages are fully skinnable, but as there is currently no simple / proper way to navigate to them with the skin editor, they can't currently be easily edited through the GUI

**Serialization format**

The layout files follow a pretty basic json structure, where each element defines a `type`, `id`, `name` and possible `children` if its type derives from  `UIGroup`. Elements then also define any property that they want to assign a non default value to, such as `position`, `anchor`, `size` or `scale`. Different element types will have different properties. Common basic elements are UIImage, UIGroup, and UIText.
This format is not intended to be edited by hand, but as it is just JSON, nothing would prevent you from doing so.

## /Components/*
These are reusable parts that may be created by the game in various places. Examples of components are song selection wheel elements, config list rows, and various buttons that get reused. You can edit any component used by the default skin and save its structure. By default when a stage is saved in the skin editor, any components used by that stage will also be saved automatically.

Components use the same serialization system and file format as Stages.

## /Resources/*
Any file inside this folder or its subfolders is accessible as a resource, local to the skin. For example, you may choose to use a new texture, audio clip, video or font as part of a skin. If these are imported through the skin editor, this will be handled automatically. You can also manually add files to these directories, and any compatible files will show up as resources when picking an object from a resource.

Any element that can load a resource from a skin will have a section like the one below, allowing you to select a resource from either the skin or from System (the default skin). Browse will pop up a dialog showing available files from either source. When you press import, it will allow you to select any resource of that type (for example an image will allow png, jpeg, etc) and if you select a file outside of the skin file structure, it will ask you if you want to copy it into the skin as a resource.

<img width="567" height="145" alt="image" src="https://github.com/user-attachments/assets/ccf7f4a4-f8d9-4a63-9771-ec2181c902f1" />
