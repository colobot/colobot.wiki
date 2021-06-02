# 1. [Converting to usable format](#Converting-to-usable-format)

## A. [Old way with .txt format](#Old-way)
<details><summary>Click to expand</summary>
<p>

Colobot stores models with its own binary format .mod, which isn't currently supported by any third parts tools. In order to work with them you need to convert them to text format with `convert_model` tool, available to compile from engine sources (you need to add `-DTOOLS=1` to CMake parameters before build, for now there is no way to build this tool without game binary). Its usage info is posted here:
```
Colobot model converter

Usage:

 Convert files:
   convert_model[.exe] -i input_file -if input_format -o output_file -of output_format

 Dump info:
   convert_model[.exe] -d -i input_file -if input_format

 Help:
   convert_model[.exe] -h

Model formats:
 old       => old binary format
 new_bin   => new binary format //not used for now
 new_txt   => new text format
```
For your convenience all original files are already converted and stored here https://www.dropbox.com/sh/o6qrwq8y5b6vx2a/AADwSklc0sHzK5RW0pIF_t1oa?dl=0.

If you have Python installed, then you can instead convert these models with this tool https://github.com/tomaszkax86/Colobot-Model-Converter to `Wavefront .obj`, `Collada .dae` and `Colobot .txt` format. This tool can convert from/to binary `Colobot .mod` format too, so you can work directly on files from the game. Keep in mind that export to `.obj` and `.dae` means losing some features like second UV maps (used for dirt textures) and material states (used for transparency, texture animations and other custom properties). Another thing is this tool can work with models without LOD levels, which aren't supported by Blender plugin.

</p>
</details>

## B. [New, universal way with .glTF format](#New-universal-way)
<details><summary>Click to expand</summary>
<p>

[@tomaszkax86](https://github.com/tomaszkax86) created a [tool](https://github.com/tomaszkax86/ColobotModelConverter) to convert .mod and .txt files to .gltf files and vice versa. This format is supported by popular 3D editors such as Blender, Autodesk 3DS Max,  Autodesk Maya and more, also is able to support every needed information needed for Colobot: Gold Edition. This makes it a very good alternative to old .txt files with Blender custom script.

You can download the converter from links below:

Win32: https://www.dropbox.com/s/di7h3900rjumowu/Colobot%20Model%20Converter%20Windows%2032-bit.zip?dl=0

Win64: https://www.dropbox.com/s/nffxyvhzaitcq54/Colobot%20Model%20Converter%20Windows%2064-bit.zip?dl=0

Linux: https://www.dropbox.com/s/mzvvdl1eiliyzzj/Colobot%20Model%20Converter%20Linux%2064-bit.zip?dl=0


Once you'll run the converter, you should click on File tab and select Config. There you need to provide path to Colobot data folder.
Next step is to click on File->Load, move to models directory and select a file you want to work with. The file should be loaded and displayed in preview window. 
To save it to .gltf format, you need to select File->Save, change name extension to .gltf and click Save. And that's it, you can now import that file in your favorite 3D editor.

</p>
</details>

# 2. [Importing files into 3D editor](#Importing-files-into-editor)
<details><summary>.txt files</summary>
<p>

Currently there is only Blender plug-in that supports .txt format, so if you want to edit models in any other software (like Maya or 3DS Max) you first need to import model into Blender, export it to another format, then import it in your target program. 

Said plug-in is available to download here https://github.com/colobot/colobot/blob/master/tools/blender-scripts.py. All you need to do in order to install it is to open Blender -> File -> User Preferences -> Add-Ons -> Install Add-On from file -> Select downloaded plugin and press Install Add-On from file.

After you install plug-in, only step left now is File -> Import -> Colobot (text format) -> select .txt file -> Import from Colobot. In the import window you can check if different LOD meshes should be imported as separate layers and select a directory with textures. If the button doesn't work, paste the path into window. The model (along with other lower detail variants) should appear in the scene. You can start your work, or export it further.

</p>
</details>

<details><summary>.gltf files</summary>
<p>

This paragraph is about importing .gltf files in Blender, but since it's straightforward it shouldn't be much different than that in other editors.

* Open Blender
* Select File tab->Import-> glTF2.0
* Select file you converted, leave default settings
* Click Import glTF 2.0 button
* Voila

</p>
</details>

# 3. [Working with models](#Working-with-models)
Current format supports dirt texture UV maps via second UV layer, which might be chosen in Properties -> Data -> UV Maps. If you want to have dirt/rust texture dependent on the planet, then you need to have 2 UV maps and 2 textures per material, each texture connected with a UV map. 
First texture should be named as the file it's connected, without extension. Example name: `lemt`
Second texture need a suffix with number of dirt texture in square brackets. If you want it to be dynamic (dependent of planet) you set it as `variable`. Example name: `Dirt [variable]`

Engine is able to apply some custom properties by states. It's a number that's determined by binary operations. Available values are listed here: https://github.com/colobot/colobot/blob/master/src/graphics/engine/engine.h#L85-L135.
You can combine these values with each other, so if you want for example have animated left track texture with transparency, you set state 513 (2^9 + 1). Setting state for material is made by adding suffix `[number]` in square brackets to material name. In this case you want to name the tracks material `track [513]`.

# 4. [Exporting models from Blender](#Exporting-models-from-Blender)

<details> <summary> Export to .mod/.txt </summary>
<p>

There are 2 ways to export models from Blender to file.

## A. [Use official Blender plug-in](#Use-official-Blender-plug-in)
One way to do it is export models to .txt file with installed plug-in and then converting them to .mod files with `convert_model` tool.
First you go in Blender File -> Export -> Colobot (text format). Then you select location and name of exported file. Click Export to Colobot. In another window there are 4 fields:
* Mode: Overwrite/Append - determines if you want to override existing file, or add another mesh to existing file.
* Default LOD level: Constant/Low/Medium/High - determines quality of mesh. The game doesn't support LODs anymore, so suggested option would be Constant.
* Default variable 2nd texture: On/Off - affects dirt textures selected by engine.
* Default state: number - determines which state should be applied to faces without specified state.
Then you click OK. And voila, your .txt file is ready. Now you need to convert it to binary .mod file with `convert_model` tool.

## B. [Use Python exporter](#Use-Python-exporter)
Another way is to use our export script in Python, which you run from Blender Text Editor. This method allows to direct export to binary .mod format. **This method should be easier to use.**

**This script doesn't work with Blender 2.8**

All you need to do is to paste this script into Blender Text Editor:

<details><summary>Show script</summary>
<p>

```Python
import bpy
import array
import re
import struct
import copy

class Vertex:
    def __init__(self):
        self.coord = [ 0.0, 0.0, 0.0 ]
        self.normal = [ 0.0, 0.0, 1.0 ]
        self.uv1 = [ 0.0, 0.0 ]
        self.uv2 = [ 0.0, 0.0 ]
        self.diffuse = [ 0.0, 0.0, 0.0 ]
        self.ambient = [ 0.0, 0.0, 0.0 ]
        self.specular = [ 0.0, 0.0, 0.0 ]
        self.state = 0
        self.tex1 = ''
        self.tex2 = ''
        self.vartex2 = 'N'


class Model:
    def __init__(self):
        self.vertices = []
        self.crash_spheres = []

def v3to4(vec):
    return array.array('f', [vec[0], vec[1], vec[2], 0.0])

def v4to3(vec):
    return array.array('f', [vec[0], vec[1], vec[2]])

# state dictionary
state_to_number = {}
state_to_string = {}

def add_state(text, number):
    state_to_number[text] = number
    state_to_string[number] = text

add_state('normal',            0)      # standard texture
add_state('ttexture_black',    1)      # black texture is transparent
add_state('ttexture_white',    2)      # white texture is transparent
add_state('part1',           256)      # right track
add_state('right_track',     256)      # right track
add_state('part2',           512)      # left track
add_state('left_track',      512)      # left track
add_state('part3',          1024)      # energy level
add_state('energy',         1024)      # energy level
add_state('2face',          4096)      # two face
add_state('alpha',          8192)      # alpha transparency


def string_to_state(text):
    parts = text.split(',')
    state = 0
    
    for part in parts:
        if part.isdigit():
            state = state + int(part)
        elif part in state_to_number:
            state = state + state_to_number[part]
    
    return state


class ModelFormat:
    def __init__(self):
        self.extension = '.bin'
    
    def read(self, filename, model):
        raise Exception('Not implemented')
    
    def write(self, filename, model):
        raise Exception('Not implemented')


class OldModFormat:
    def __init__(self):
        self.extension = '.mod'
    
    def read(self, filename, model):
        inp = open(filename, 'rb')
        
        header = struct.unpack('=iii', inp.read(12))
        
        if header[0] != 1 or header[1] != 2:
            raise Exception('Unsupported version: {}.{}'.format(header[0], header[1]))
        
        triangle_count = header[2]
        
        # Padding
        inp.read(40)
        
        # Read all vertices
        for index in range(triangle_count):
            triangle = []
            
            # Useless data
            inp.read(4)
            
            # Read vertices
            for i in range(3):
                vertex = Vertex()
                
                floats = struct.unpack('=ffffffffff', inp.read(40))
                
                vertex.coord[0] = floats[0]
                vertex.coord[1] = floats[1]
                vertex.coord[2] = floats[2]
                
                vertex.normal[0] = floats[3]
                vertex.normal[1] = floats[4]
                vertex.normal[2] = floats[5]
                
                vertex.uv1[0] = floats[6]
                vertex.uv1[1] = 1.0 - floats[7]
                
                vertex.uv2[0] = floats[8]
                vertex.uv2[1] = 1.0 - floats[9]
                
                triangle.append(vertex)

            # Read material
            # Colors
            floats = struct.unpack('=fffffffffffffffff', inp.read(17 * 4))

            vertex = triangle[2]
            
            for i in range(3):
                vertex.diffuse[i] = floats[0 + i]
                vertex.ambient[i] = floats[4 + i]
                vertex.specular[i] = floats[8 + i]

            # Texture name
            chars = inp.read(20)

            for i in range(20):
                if chars[i] == '\0':
                    vertex.tex1 = struct.unpack('={}s'.format(i), chars[:i])[0]
                    break
            
            print(vertex.tex1)

            # Remaining attributes
            values = struct.unpack('=ffiHHHH', inp.read(20))

            vertex.state = values[2]
            
            if values[3] == 1:
                vertex.tex2 = ''
                vertex.vartex2 = 'Y'
            else:
                vertex.tex2 = 'dirty{:02d}.png'.format(values[3])
                vertex.vartex2 = 'N'
            
            for i in range(3):
                model.vertices.append(triangle[i])
        
        inp.close()
    
    def write(self, filename, model):
        out = open(filename, 'wb')
        
        triangles = int(len(model.vertices) / 3)
        
        # header
        out.write(struct.pack('=i', 1))      # version major
        out.write(struct.pack('=i', 2))      # version minor
        out.write(struct.pack('=i', triangles))   # total triangles
        
        # padding
        for x in range(10):
            out.write(struct.pack('i', 0))
        
        dirt_pattern = re.compile('dirty([0-9]+)\.png')
        
        # triangles
        for i in range(len(model.vertices)):
            v = model.vertices[i]
            
            # triangle header
            if (i % 3) == 0:
                out.write(struct.pack('=B', 1))     # used
                out.write(struct.pack('=B', 0))     # selected ?
                out.write(struct.pack('=xx'))       # padding (2 bytes)
            
            # write vertex
            out.write(struct.pack('=fff', v.coord[0], v.coord[1], v.coord[2]))       # vertex coord
            out.write(struct.pack('=fff', v.normal[0], v.normal[1], v.normal[2]))    # normal
            out.write(struct.pack('=ff', v.uv1[0], 1.0 - v.uv1[1]))                # tex coord 1
            out.write(struct.pack('=ff', v.uv2[0], 1.0 - v.uv2[1]))                # tex coord 2
            
            
            # after each 3rd vertex
            if (i % 3) == 2:
                # material info
                out.write(struct.pack('=ffff', v.diffuse[0], v.diffuse[1], v.diffuse[2], 0.0))       # diffuse color
                out.write(struct.pack('=ffff', v.ambient[0], v.ambient[1], v.ambient[2], 0.0))       # ambient color
                out.write(struct.pack('=ffff', v.specular[0], v.specular[1], v.specular[2], 0.0))    # specular color
                out.write(struct.pack('=ffff', 0.0, 0.0, 0.0, 0.0))                                  # emissive color
                out.write(struct.pack('=f', 0.0))                                                    # power
                
                # texture name
                b = v.tex1.encode('utf-8')
                out.write(b)
                
                # texture name padding
                for i in range(20 - len(b)):
                    out.write(struct.pack('=x'))
                
                dirt = 1
                
                if v.vartex2 == 'N':
                    match = dirt_pattern.match(v.tex2)
                    
                    if match:
                        dirt = int(match.group(1))
                
                out.write(struct.pack('=ff', 0.0, 10000.0))            # rendering range
                out.write(struct.pack('=i', v.state))                   # state
                out.write(struct.pack('=H', dirt))                     # dirt texture
                out.write(struct.pack('=HHH', 0, 0, 0))                # reserved
            
        out.close()


class NewTxtFormat(ModelFormat):
    def __init__(self):
        self.extension = '.txt'
    
    def write(self, filename, model):
        out = open(filename, 'w')
        
        triangles = int(len(model.vertices) / 3)
        
        out.write('# Colobot text model\n\n');
        out.write('### HEAD\n');
        out.write('version 2\n')
        out.write('total_triangles {}\n\n'.format(triangles))
        out.write('### TRIANGLES\n');
        
        for i in range(len(model.vertices)):
            v = model.vertices[i]
            
            out.write('p{} '.format(i % 3 + 1))
            out.write('c {} {} {} '.format(v.coord[0], v.coord[1], v.coord[2]))
            out.write('n {} {} {} '.format(v.normal[0], v.normal[1], v.normal[2]))
            out.write('t1 {} {} '.format(float(v.uv1[0]), float(1.0 - v.uv1[1])))
            out.write('t2 {} {}\n'.format(float(v.uv2[0]), float(1.0 - v.uv2[1])))
            
            if i % 3 == 2:
                out.write('mat dif {} {} {} 0.0 '.format(v.diffuse[0], v.diffuse[1], v.diffuse[2]))
                out.write('amb {} {} {} 0.0 '.format(v.ambient[0], v.ambient[1], v.ambient[2]))
                out.write('spc {} {} {} 0.0\n'.format(v.specular[0], v.specular[1], v.specular[2]))
                out.write('tex1 {}\n'.format(v.tex1))
                out.write('tex2 {}\n'.format(v.tex2))
                out.write('var_tex2 {}\n'.format(v.vartex2))
                out.write('state {}\n'.format(v.state))
                out.write('\n')
        
        out.close()


# Formats
formats = {}

formats['old'] = OldModFormat()
formats['new_txt'] = NewTxtFormat()


def create_model_from_object(object):
    model = Model()
    uv_layers = object.data.uv_layers
    
    for polygon in object.data.polygons:
        indices = polygon.loop_indices
        verts = []
        
        mat = object.data.materials[polygon.material_index]
        state = 0
        
        index = mat.name.find('[')
        if index != -1:
            text = mat.name[index+1:-1]
            state = string_to_state(text)
        
        smooth = polygon.use_smooth
        
        for loop_index in indices:
            vertex = Vertex()
            
            for i in range(3):
                index = object.data.loops[loop_index].vertex_index
                vertex.coord[i] = object.data.vertices[index].co[i]
                
                if smooth:
                    vertex.normal[i] = object.data.vertices[index].normal[i]
                else:
                    vertex.normal[i] = polygon.normal[i]
            
            for i in range(2):
                vertex.uv1[i] = uv_layers[0].data[loop_index].uv[i]
                vertex.uv2[i] = uv_layers[1].data[loop_index].uv[i]
            
            vertex.ambient = [ mat.ambient, mat.ambient, mat.ambient ]
            vertex.diffuse = mat.diffuse_color
            vertex.specular = mat.specular_color
            
            vertex.tex1 = bpy.path.basename(mat.texture_slots[0].texture.image.filepath)
            vertex.tex2 = bpy.path.basename(mat.texture_slots[1].texture.image.filepath)
            vertex.vartex2 = 'N'
            
            if mat.texture_slots[1].texture.name.find('[variable]') != -1:
                vertex.tex2 = ''
                vertex.vartex2 = 'Y'
            
            vertex.state = state
            
            verts.append(vertex)
        
        for i in range(len(verts) - 2):
            model.vertices.append(verts[0])
            model.vertices.append(verts[1 + i])
            model.vertices.append(verts[2 + i])
    
    return model


def add_material(materials, vertex):
    # Search for existing material
    for m in materials:
        if m.tex1 != vertex.tex1: break
        if m.tex2 != vertex.tex2: break
        if m.vartex2 != vertex.vartex2: break
        if m.state != vertex.state: break
        
        for i in range(3):
            if abs(m.ambient[i] - vertex.ambient[i]) > 1e-3: break
            if abs(m.diffuse[i] - vertex.diffuse[i]) > 1e-3: break
            if abs(m.specular[i] - vertex.specular[i]) > 1e-3: break
        
        # Return existing material
        return m
    
    # Create new material
    m = Vertex()
    
    m.tex1 = vertex.tex1
    m.tex2 = vertex.tex2
    m.vartex2 = vertex.vartex2
    m.state = vertex.state
    
    m.diffuse = copy.copy(vertex.diffuse)
    m.ambient = copy.copy(vertex.ambient)
    m.specular = copy.copy(vertex.specular)
    
    materials.append(m)
    
    return m


def add_model_to_scene(model, name):
    # Simplify materials
    materials = []
    
    for i in range(int(len(model.vertices) / 3)):
        v = model.vertices[3 * i + 2]
        
        add_material(materials, v)
    
    for m in materials:
        print(m.tex1)


def export_model(filename, object, format):
    model = create_model_from_object(object)
    
    format.write(filename, model)


def export_scene(directory, format):
    scene = bpy.context.scene
    
    for object in bpy.data.objects:
        if object.type == 'MESH':
            filename = directory + '/' + object.name + format.extension
            
            export_model(filename, object, format)


def import_model(filename, object_name, format):
    model = Model()
    
    format.read(filename, model)
    
    add_model_to_scene(model, object_name)


def import_scene(directory, format):
    raise Exception('Not implemented')


# Supported formats:
#   old         - old binary format
#   new_txt     - new text format

# Export a single mesh
#export_model('/path/to/file.mod', bpy.data.objects['mesh'], formats['old'])
#or
#export_model('/path/to/file.txt', bpy.data.objects['mesh'], formats['new_txt'])

# Export all meshes in the scene
#export_scene('/path/to/directory', formats['old'])
#or
#export_scene('/path/to/directory', formats['new_txt'])
```

</p>
</details>

Then uncomment the lines you need, edit paths and mesh names according to your needs and press Run Script button. Model is already exported, in case of exporting to binary (`old`) format it's already ready to be used in game.

</p>
</details>

<details><summary>Export to .gltf</summary>

<p>

(Again, this is how to do it in Blender, different programs should have follow similar steps)

* Select File->Export->glTF 2.0
* Name the file as you wish
* On the right panel switch Format to **glTF Separate**
* Select Export glTF 2.0
* Done

To import exported .gltf file into game you need to convert it back to .mod file with steps described [here](https://github.com/colobot/colobot/wiki/Working-with-Colobot%3A-Gold-Edition-models#b-new-universal-way), you just need to switch input and output formats. Move the .mod file into game directory and you're good to go.

</p>
</details>
