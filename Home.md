Welcome to the PSDL.NET wiki!


## A quick example (Abandoned city!)

```cs
var file = new PSDLFile("C:\\MM2\\MM2HP\\SF.PSDL");
foreach (var room in file.Rooms)
{
    room.Elements.Clear(); //empty out all roads, ground, etc
    room.Elements.Add(new TriangleFanElement("s_grass", room.GatherPerimeterVertices())); //use rooms perimeter on one massive fan
}
file.ReSave(); 
```