Until I add a GUI for adding textures, this will be a guide for adding additional texture maps to a material using .json.

First open the .bfres with Track Studio. Expand the model in the tree to get the materials.

Select the material you want to edit.

![image](https://github.com/MapStudioProject/Track-Studio/assets/13475262/ebac3473-d256-4e7d-9dbd-a198266bebbe)

Next export as .json in the file name.

![image](https://github.com/MapStudioProject/Track-Studio/assets/13475262/ef8b467a-c266-4d43-85cd-57c9466cb6d8)

Open in a text editor like notepad++.
Scroll to "Textures" and add one at the end, make sure to add commas at the end of each one. 

![image](https://github.com/MapStudioProject/Track-Studio/assets/13475262/959d2de1-de22-4ceb-8516-c133f29f5c26)

Next we need to add a sampler which stores the texture info. This is shown like this under **Samplers** :

```    {
      "TexSampler": {
        "ClampX": 2,
        "ClampY": 2,
        "ClampZ": 2,
        "MagFilter": 1,
        "MinFilter": 1,
        "ZFilter": 2,
        "MipFilter": 1,
        "MaxAnisotropicRatio": 0,
        "BorderType": 2,
        "DepthCompareFunc": 0,
        "MinLod": 0.0,
        "MaxLod": 13.0,
        "LodBias": 0.0,
        "DepthCompareEnabled": false
      },
      "Name": "_su0"
    }
```

Copy this and paste it as the last sampler in the list.

![image](https://github.com/MapStudioProject/Track-Studio/assets/13475262/907d375f-d27f-4eec-bcb8-a07f4deb1b35)

Ensure the Name: is the sampler type you want. **_su0** for example is for Splatoon 3 TCL maps.

Next is the final step. Scroll down until you get the **SamplerAssign** section. Ensure the sampler name like _su0 has the proper sampler output next to it. This section determines what shader sampler gets used for the bfres material.

ie "_su0": "_su0"

![image](https://github.com/MapStudioProject/Track-Studio/assets/13475262/0d9d6abe-5c87-4c66-afe0-739ec6b37a88)

Like the texture list, ensure each item has a comma at the end.

Finally replace the json

![image](https://github.com/MapStudioProject/Track-Studio/assets/13475262/a4877278-7f25-47e4-83bb-fa0d434e24f8)

Then export as .bfmat if you want to use with Switch Toolbox. 