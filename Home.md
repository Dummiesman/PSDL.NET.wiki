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

## Turn all roads into sidewalks

```cs
var file = new PSDLFile("C:\\MM2\\MM2HP\\SF.PSDL");
            foreach (var room in file.Rooms)
            {
                foreach(RoadElement road in room.FindElementsOfType<RoadElement>())
                {
                    for (int i = 0; i < road.RowCount; i++)
                    {
                        var row = road.GetRow(i); //get row vertices
                        var center = road.GetRowCenterPoint(i); //get center vertex
                        row[1] = center; //set inner sidewalk to center
                        row[2] = center; //set inner sidewalk to senter
                        road.SetRow(i, row); //reflect  the changes
                    }
                }
            }
file.ReSave(); 
```