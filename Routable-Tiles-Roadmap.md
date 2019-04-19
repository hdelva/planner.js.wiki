## 1. Gotta go fast, part I

Planning a route through a transport hub during rush hour easily takes 30 minutes on an empty cache. The CSA algorithm explores foot paths between nearby stops, which currently all go through the default road planner. This in turn means that a query can end up downloading well over 1000 tiles, which takes a while. 

This can be fixed by computing the distances between all/nearby stops and publishing the results as a derived linked open data set. A separate `ReachableStopsSearchPhase.Transfer` implementation can use those results so that the planner no longer needs all the individual tiles.

The distances should probably be computed using the planner itself to maintain consistency. We’ll also need separate entries for different modes of travel once we get there.

## 2. Give directions

The planner currently only outputs durations. This means that routes between stations are simply ‘walk 24,896 seconds from point A to point B’. For usability reasons this  should become more like ‘Walk 100m, take a left on road Y, walk 600m, …’.

The CSA algorithm is centered around durations, and the code is complex enough as it is. I'd propose  we add an extra step at the end of the route planning. The planner currently yields ‘rough’ `IPath` instances, we can (optionally) ask it to clarify the paths afterwards. This could take a while because the necessary routable tiles might not have been loaded yet. 

It would be nice to have a custom Dijkstra implementation that doesn't just yield the nodes in the path but also the way that was followed to navigate between those nodes.

## 3. Add restrictions, part I

The road planner currently assumes all roads are bidirectional and accessible. We need to read and use the relevant OSM tags such as `bicycle=no` to make it more realistic. This relies on the results of <https://github.com/openplannerteam/routeable-tiles/issues/23>.

This could be achieved using an extra service in inversify that constructs an edge graph based on a given set of tiles and restrictions. The edge weights also shouldn't get interpreted as distances anymore as this restricts us to shortest-path routing. 

## 4. Documentation

If we want the data sets and the planner.js project to get used, we'll need to make things as accessible as possible. 

- We'll need to explain what advantages linked data fragments have over existing APIs they know and love. 
- We should also give some examples of what it can do. 
  - We could take some inspiration from https://tour.golang.org/basics/1
- We should create a 'cook book' with examples of how to build upon the existing functionality. 
  - Running them through the steps of adding an extra public transport service
  - How to add a different kind of road planner
  - How to create their own derived data and use the results
  - ... 
- We should give a high-level description of the code base. Which services interact with which services, which libraries we use, ... 
- Publishing the function signatures and all the rest is arguably the least important. Once people get to this stage they can easily look at the code itself. 

## 5. Gotta go fast, part II

- Requests from node.js don’t seem to happen in parallel. I assume this has to be configurable somewhere.

-  It can take several seconds to find a path between nodes that are ‘just’ 30 km apart. Dijkstra is purely computational, so a great place to give WebAssembly a shot.
- Downloading a routable tile file can take around 20 ms but it takes another 200 ms to parse. A lot of this time is spent in json-ld’s expand function. Perhaps we can fork the library and try to reimplement that specific part in WebAssembly. This is more a nice-to-have than something we should do. 

## 6. Data selection

If we want to get from point A to point B, how do we know which tiles to download? If we download too many tiles our application might become too slow, to the point that from a UX point of view it becomes worthless. On the other hand, if we don't download enough data we risk not finding any path at all, which would be even worse.

Right now we fetch all tiles in a bounding boxes, with some extra padding on all sides to make sure we fetch everything we need. We _could_ publish another derived data set to improve this though. In particular, an index that contains a list of useful tiles to get from one tile to another. Useful is a subjective term though.  The tiles to find the shortest path might not be the same as those to find the most scenic route. The good news is that we don't have to construct an index that defines which tiles are the most useful in all applications. Everyone is free to derive their own indexes as needed and using them should be trivial as long as they're described the same way.

Some rough pseudocode to illustrate the principle:

```python
def tiles_needed(target_tile, source_tile):
    source_boundary_nodes = get_boundary_nodes(source_tile)
    target_boundary_nodes = get_boundary_nodes(source_tile)
    
    used_tiles = set()
    for source_node in source_boundary_nodes:
        for target_node in target_boundary_nodes:
            path = find_optimal_path(source_node, target_node)
            used_tiles.add_all(tiles_used(path))
    return used_tiles
```

In terms of computational feasibility, it's not as bad as it sounds. There's a lot of duplicate work in computing all the paths which we should be able to exploit. One approach that comes to find is adding the weights between boundary nodes to the edge graph after it's been computed. This seems like a great use-case for contraction hierarchies. The boundary nodes of a tile at zoom level 10 are also boundary nodes from 4 tiles at zoom level 11. 

## 7. Add restrictions, part II

Our route planner is multi-modal but the travel modes it uses are too rigid. We should find a way to model that a user has an electric bike at home, a bike sharing subscription in Brussels, a bike next to a certain station, … 

## 8. Branch out

Quoting [Bernstein and Noy](https://www.merlin.uzh.ch/contributionDocument/download/6915):

> The real test in such work is convincing our peers from other communities (not semwebbers) that we have indeed made a contributions. Researchers outside of the semantic web community will not really care whether or not we used a particular technology. But can we publish our paper in a conference outside of our field that deals with the problem area. For instance, can we publish our improvements to the movie recommendations in the ACM RecSys conference? Will researchers in that field care? If we improved the performance, they sure will!

We should test this. Some areas worth exploring:

- Geography: Isochrones and mobility scores were a hot topic a few years ago. We could reach out to http://www.idm.ugent.be/ and see what they think.
- Can we create cool visualizations on top of our data? If we can cook something up with https://observablehq.com/ and share it with communities such as https://www.reddit.com/r/dataisbeautiful/ we might raise some awareness.
- There are some external sites that seem like they could use some data:
  - https://www.mapnificent.net/ seems to give incomplete results
  - https://mobility-explorer.interline.io doesn't seem to have recovered yet from MapZen stopping. 