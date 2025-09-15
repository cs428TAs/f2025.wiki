# Web Route Visualizer
## Pitch
Enter a website, press enter, and watch where that request just went and how it got there. An interactive map shows every hop your request took to get back that site - and in only a few milliseconds. Click each node on the map to see more information about it, and click any link between nodes to view the time it took for your message to travel across it. Learn more about computer networking and have a sick visual to show off at the end of it!

## Summary of features
* Resolve DNS, run traceroute from server, show per-hop IP, round-trip time, loss, etc.
* Interactive map - plot hops on a world map, hover or click to view timing, node details, etc.
* Additional cool networking insights and features. Would need to brainstorm more.
* Database to persistently store results, allowing for URL sharing with friends. If you want to do that, I guess.

## Possible Architectures / Technologies
React/NextJS, Typscript, SQL database, etc. Spawn traceroute subprocess or find traceroute library.

Idea by Ethan Wait