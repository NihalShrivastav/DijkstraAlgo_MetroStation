# DijkstraAlgo_MetroStation

A DSA project that uses the Graph Data Structure and Dijkstra's Shortest Path Algorithm to solve the shortest route problem in the Chennai Metro network.

## Problem Statement

Commuters and tourists may find it difficult to determine an efficient route between two metro stations in a large and interconnected metro network. Working this out manually can lead to unnecessary stops, wasted time, and travel-related uncertainty.

This project addresses this problem by representing the Chennai Metro network as a graph and applying Dijkstra's Algorithm — twice, in two different ways — to determine the shortest route between a source station and a destination station.

## Project Description

The Chennai Metro network is modeled as a graph where:

* Metro stations are represented as vertices (nodes).
* Connections between stations are represented as edges.
* The network is represented using **two adjacency matrices**, each capturing a different notion of "shortest":
  * An **unweighted matrix** (`graph`), where every direct connection between adjacent stations has a weight of `1`.
  * A **weighted matrix** (`graph2`), where every direct connection is labeled with the real approximate distance between the two stations, in kilometers.
* Dijkstra's Algorithm is applied to both matrices to answer two related but different questions.

The application is implemented in Python and operates through a Command Line Interface (CLI). It models 33 major Chennai Metro stations from the Green Line and Blue Line network.

## How It Works

The program asks the user to enter a source station and a destination station, then runs Dijkstra's Algorithm twice:

1. **`dijkstra()`** — runs on the unweighted matrix (`graph`) to find the path with the **fewest number of stations/hops**, and prints that path station by station.
2. **`dijkstra2()`** — runs on the weighted matrix (`graph2`) to find the route with the **shortest total travel distance** in kilometers, and prints that minimum distance.

Both functions share a common helper, `mindistance()`, which scans all 33 stations to find the closest unvisited station at each step — a straightforward O(V²) implementation of Dijkstra's Algorithm (no priority queue).

## User Input

The program asks the user to enter:

* Source station (exact name, matched against the station list)
* Destination station (exact name, matched against the station list)

## Output

The program provides:

* The minimum number of stations/connections between the source and destination, along with the full hop-by-hop path.
* The minimum travel distance (in km) between the source and destination, based on real inter-station distances.

## Example

Input:

```text
Enter the source station: Chennai Central
Enter the destination station: LIC
```

Output:

```text
Minimum Number of Stations from Chennai Central to LIC: 2
Shortest Path: LIC -> Government Estate -> Chennai Central

Minimum Number of Stations from Chennai Central to LIC: 3.0
```

The exact output depends on the source and destination stations selected by the user. Note that the second line reports total *distance in km* (from the weighted graph), even though it reuses the same print label as the hop-count result.

## Algorithm Used

**Dijkstra's Shortest Path Algorithm**

Dijkstra's Algorithm finds the shortest path from a source vertex to a destination vertex in a weighted graph with non-negative edge weights. In this project, the algorithm:

1. Initializes the distance of the source station to `0`, and all other stations to infinity (`sys.maxsize` during the search, displayed via a sentinel `INF`).
2. Repeatedly selects the unvisited station with the minimum known distance.
3. Examines that station's connected neighbors.
4. Updates a neighbor's distance whenever a shorter route is found.
5. Uses a `parent` array to record the previous station on the shortest route.
6. Reconstructs the full path by walking backward through the `parent` array (used only in `dijkstra()`, for the hop-count path).
7. Displays the result: minimum hop count and path for `dijkstra()`; minimum total distance for `dijkstra2()`.

## Graph Representation

The metro network is represented using two adjacency matrices:

* **`graph`** (unweighted): `1` represents a direct connection between two stations, `0` represents no direct connection. Used to compute the route with the fewest stops.
* **`graph2`** (weighted): each nonzero entry is the real approximate distance (km) between two directly connected stations. Used to compute the route with the shortest overall distance.

Both matrices are 33×33, one row/column per station, and are indexed identically to the `stations` list.

## Technologies Used

* Python
* Graph Data Structure
* Dijkstra's Shortest Path Algorithm
* Adjacency Matrix (weighted and unweighted)
* Command Line Interface (CLI)

## Key Concepts Demonstrated

* Graph Data Structure
* Adjacency Matrix
* Weighted vs. Unweighted Graphs
* Dijkstra's Algorithm
* Shortest Path Calculation (by hop count and by distance)
* Path Reconstruction
* Python Programming
* CLI-based Application Development

## Known Limitations

* Station names must be typed **exactly** as they appear in the printed station list (including punctuation, e.g. `Pachaiyappa's College`); no case-insensitive or fuzzy matching is performed.
* If the entered station name doesn't match any entry, `source`/`destination` remain `-1`. Since Python allows negative indexing, this doesn't raise an error — it silently runs the algorithm using the last station in the list (`St. Thomas Mount Metro`) instead, giving a misleading result rather than a clear failure.
* `dijkstra2()` currently prints only the minimum distance — it does not reconstruct or display the weighted shortest path (even though a `parent` array is computed internally).
* The algorithm uses a simple O(V²) linear scan (`mindistance()`) rather than a priority queue, which is fine at this scale (33 stations) but wouldn't scale to a much larger network.

## Project Outcome

The project demonstrates the practical application of Graph Data Structures and Dijkstra's Algorithm to a real-world transportation routing problem, comparing two definitions of "shortest route" — fewest stops vs. shortest distance — over the same Chennai Metro network.
