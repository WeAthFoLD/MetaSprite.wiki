You can use specially named layers and frame tags to make MetaSprite perform certain special actions in the importer. Those features are called **metadata feature**. Example of an aseprite file using several metadata features:

*image*

## 1. Commenting

You can comment out frame tags or layers by prefixing the name with `//`. Those frame tags and layers are ignored during the import.

## 2. Frame Tag Properties

You can add certain properties to a frame tag like `tagName #prop1 #prop2 ...`. 

Currently there is only one `#loop` property used for frame tag, which make the generated animation clip loop.

## 3. Meta Layer
