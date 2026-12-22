# Hi, I’m Xinyu (Nevile) Wang 👋

I’m a software developer based in Espoo, Finland, studying at Hive Helsinki. I build backend services in Go and full-stack applications with React and TypeScript.

**[Explore my portfolio ↗](https://nevilewang-promax.github.io/)** · [LinkedIn](https://www.linkedin.com/in/nevile-xinyu-wang)

## Selected projects

Two of my favorite engineering problems started with the same question. What happens when two trains need the same track, or two people try to claim the same chore?

### [Pathfinder](https://github.com/nevilewang-promax/pathfinder) · Go

I used breadth-first search to find alternative rail routes and designed a greedy algorithm to assign trains based on route length, traffic and shared tracks. Our team improved throughput by **over 120%** compared with our first version, measured in trains per turn.

### [Household Chores](https://github.com/nevilewang-promax/chores) · Go, PostgreSQL, React, TypeScript

I built and deployed an app my family uses to claim chores and earn rewards for a shared virtual living room. PostgreSQL transactions and row locks prevent double claims. Integration tests cover simultaneous requests, duplicate rewards and rollbacks.

### [Movies API](https://github.com/nevilewang-promax/movies-api) · Go, SQLite, REST

For this team project, I used repository interfaces to keep SQL separate from the film catalog’s business logic. A movie, its cast and its genres are saved in one transaction, so a failed write leaves no partial record.

### [Racetracker](https://github.com/nevilewang-promax/racetracker) · Node.js, Socket.IO

My teammates and I built a live race management system. Officials can change flags and record lap crossings while drivers and spectators see countdowns, track conditions and lap times update across displays.
