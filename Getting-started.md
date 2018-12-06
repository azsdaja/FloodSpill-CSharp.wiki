### Importing FloodSpill using NuGet Package Manager ###

* Run `Install-Package FloodSpill` command in **Package Manager Console**,
* or find FloodSpill package in **Tools —> NuGet Package Manager —> Manage NuGet Packages for Solution...** window in Visual Studio.

### Interpreting the results

(to do)

### Code examples ###

* Simple flood, no walls:

``` csharp
var markMatrix = new int[10, 5];
var floodParameters = new FloodParameters(startX: 1, startY: 1);

new FloodSpiller().SpillFlood(floodParameters, markMatrix);

string representation = MarkMatrixVisualiser.Visualise(markMatrix);
Console.WriteLine(representation);

/* results in:
3333345678
2222345678
1112345678
1012345678
1112345678
*/
```

* Simple flood, some vertical walls:
``` csharp
var markMatrix = new int[10, 5];
Predicate<int, int> positionQualifier = (x, y) => x%2==0 || y == 0;
var floodParameters = new FloodParameters(0, 0)
{
	Qualifier = positionQualifier
};

new FloodSpiller().SpillFlood(floodParameters, markMatrix);

string representation = MarkMatrixVisualiser.Visualise(markMatrix);
Console.WriteLine(representation);

/* results in:
4#5#7#9#b#
3#4#6#8#a#
2#3#5#7#9#
1#2#4#6#8#
0123456789
*/
```

* Simple flood, stop condition:
``` csharp
var markMatrix = new int[10, 5];
Predicate<int, int> neighbourStopCondition = (x, y) => x > 1;
var floodParameters = new FloodParameters(0, 0)
{
	NeighbourStopCondition = neighbourStopCondition
};

new FloodSpiller().SpillFlood(floodParameters, markMatrix);

string representation = MarkMatrixVisualiser.Visualise(markMatrix);
Console.WriteLine(representation);

/* results in:
##########
##########
22########
112#######
012#######
*/
```

* Simple flood, using callbacks for processing neighbours and visiting positions:
``` csharp
var markMatrix = new int[3,2];
Action<int, int, int> neighbourProcessor = 
	(x, y, mark) => Console.WriteLine($"Processing {x}, {y} as a neighbour with {mark} mark.");
Action<int, int> positionVisitor = 
	(x, y) => Console.WriteLine($"Visiting {x}, {y}");
var floodParameters = new FloodParameters(0, 0)
{
	NeighbourProcessor = neighbourProcessor,
	SpreadingPositionVisitor = positionVisitor
};

new FloodSpiller().SpillFlood(floodParameters, markMatrix);

/* results in:
Visiting 0, 0
Processing 0, 1 as a neighbour with 1 mark.
Processing 1, 0 as a neighbour with 1 mark.
Processing 1, 1 as a neighbour with 1 mark.
Visiting 0, 1
Visiting 1, 0
Processing 2, 0 as a neighbour with 2 mark.
Processing 2, 1 as a neighbour with 2 mark.
Visiting 1, 1
Visiting 2, 0
Visiting 2, 1
*/