A separate scene was created for each developer so we can modify/save a scene without affecting someone elses and having to merge the scene files.  While we are sharing asset files, I am assuming we won't modify the same script/texture/model at the same time, so once someone updates their copy it will get to everyone.

# Normal flow:
1) Pull the latest changes into your local copy
2) Add new assets to appropriate asset folders (Assets/Textures, Assets/Models, etc) with a subfolder naming the object.  If the object is a complex set of files (fbx+texture+etc) then you can put them all in the same folder under Models?
3) Modify your user scene to test additions
4) Commit your changes (only saves locally)
5) "Push" your changes to the github.com repo (saves globally), and possibly let anyone know that needs to know changes were made.
6) Repeat 1-5
