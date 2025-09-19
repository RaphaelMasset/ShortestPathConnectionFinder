# ShortestPathConnectionFinder


A Python program that determines the shortest connection between two actors based on the movies they starred in.  
It computes "degrees of separation" using breadth-first search over a movie-actor graph.

## Overview

- Loads data from CSV files (people, movies, stars) into memory.  
- Uses a graph search algorithm to find the shortest path between two actors.  
- Outputs the degree of separation and lists the connecting movies.  
- Works with small or large datasets (default: `large` dataset).  

## Usage

### Windows

```bash
python degrees.py [directory]
```

### macOS / Linux

```bash
python3 degrees.py [directory]
```

- `[directory]` is optional.  
- Defaults to `large` if not provided.  
- Directory must contain `people.csv`, `movies.csv`, and `stars.csv`.

## Example Session

```text
Loading data...
Data loaded.
Name: Kevin Bacon
Name: Tom Hanks
2 degrees of separation.
1: Kevin Bacon and Bill Paxton starred in Apollo 13
2: Bill Paxton and Tom Hanks starred in Apollo 13
```

## Notes

- If multiple people share the same name, the program will ask you to choose by ID.  
- If no connection exists, it will display **"Not connected."**  
