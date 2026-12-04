1.

=== THE LABYRINTH ===

What is your name, adventurer? Court

Welcome, Court.
The shelves and niches are all behind you now. This last hall holds no
beasts at all ΓÇö only the dark between the doors. The Nameless Bard walks
a pace ahead, tuning a low string. "Eleven halls you filled, and locked
each beast in its place," he says. "This one keeps nothing ΓÇö only which
passage opens onto which. A map is not a list of rooms; it is a web of
ways between them. The only questions left are CAN you reach the bottom,
and by the SHORTEST road." He smiles. "You will not build a new thing to
cross it. You will reach back: the Queue you built becomes the
breadth-first walk, the Stack becomes the deep one, and the hash set
remembers where you have been ΓÇö so a corridor that loops on itself does
not walk you in circles forever."

(commands:
   search <name>                 ΓÇö look up by name in bestiary, inventory, OR event log
   list                          ΓÇö list the bestiary
   inventory                     ΓÇö list your inventory
   inspect <n>                   ΓÇö show the nth item in your inventory
   take <name>                   ΓÇö add a small item by that name to your inventory
   sort inventory by <key> [asc|desc]
                                 ΓÇö key is name, weight, or value
   undo                          ΓÇö reverse the most recent mutating command
   lint <text>                   ΓÇö check that brackets/parens/braces in <text> balance
   provoke <name>                ΓÇö enqueue an enemy action onto the line
   simulate                      ΓÇö drain the enemy line in FIFO order
   potato <name>... <k>          ΓÇö classical hot-potato survivor (FIFO elimination)
   taxonomy                      ΓÇö print McCown's classification tree as an outline
   taxonomy --dfs                ΓÇö list every entry depth-first (pre-order)
   taxonomy --bfs                ΓÇö list every entry breadth-first (level-order)
   lineage <name>                ΓÇö show the root-to-creature classification path
   catalogue                     ΓÇö list the bestiary in name order (BST in-order)
   recall <name>                 ΓÇö look up a monster fast in the BST
   forget <name>                 ΓÇö remove a monster from the BST
   balance                       ΓÇö is McCown's catalogue tree balanced? (height + factor)
   knows <name>                  ΓÇö does the Registry (std::map) know this name?
   lookup <name>                 ΓÇö look up a monster in the Registry (one std::map::find)
   strike <name>                 ΓÇö remove a monster from the Registry (keeps the maps consistent)
   names                         ΓÇö list the bestiary in name order (std::map + structured bindings)
   weaknesses                    ΓÇö the distinct weaknesses (std::set), each with its count
   weakness <w>                  ΓÇö how many monsters fear <w>? (set membership + map count)
   hash <name>                   ΓÇö show hashKey(name) and the bucket it computes to
   buckets                       ΓÇö print the hash table: which names share each bucket (collisions)
   whisper <name>                ΓÇö look up a monster in the HashTable (scan one bucket, O(1) avg)
   banish <name>                 ΓÇö remove a monster from the HashTable (only the HashTable)
   load                          ΓÇö show count, bucketCount, and load factor (rehash made visible)
   map                           ΓÇö print the Labyrinth: every room and the doors out of it
   doors <room>                  ΓÇö list the rooms one passage away (the room's neighbors)
   reach <from> <to>             ΓÇö is there any path from <from> to <to>? (BFS)
   cross <start> --bfs           ΓÇö walk the map breadth-first from <start> (level by level)
   cross <start> --dfs           ΓÇö walk the map depth-first from <start> (plunge, then backtrack)
   descend <from> <to>           ΓÇö the shortest way down, in doors (BFS distance)
   log [n]                       ΓÇö show the last n events, newest first
   log --oldest [n]              ΓÇö show the first n events, oldest first
   clone hero                    ΓÇö deep-copy the hero, print both logs, let the copy die
   selftest chain                ΓÇö Chain<T> leak + deep-copy harness
   selftest iterator             ΓÇö Chain<T>::iterator harness
   selftest stack                ΓÇö Stack<T> push/pop/top/LIFO harness
   selftest queue                ΓÇö Queue<T> enqueue/dequeue/front/FIFO harness
   selftest tree                 ΓÇö Tree<T> addChild/size/height/traversal/lineage harness
   selftest bst                  ΓÇö BST<T> insert/find/inorder/remove harness
   selftest balance              ΓÇö BST<T> balance factor / rotation harness
   selftest registry             ΓÇö Registry std::set/std::map/std::pair harness
   selftest whispers             ΓÇö HashTable hash/insert/find/erase/rehash harness
   selftest crossing             ΓÇö Graph addRoom/connect/neighbors/reachable/bfs/dfs harness
   benchmark [N]                 ΓÇö race the search algorithms
   benchmark sort [N] [--sorted] [--bad-pivot]
                                 ΓÇö race the sorting algorithms
   benchmark log [N]             ΓÇö race Chain::push_front vs vector insert(begin)
   benchmark bst [N]             ΓÇö race linear scan vs BST lookup over the bestiary
   benchmark balance [N]         ΓÇö same sorted input: plain BST (stick) vs std::set
   benchmark names [N]           ΓÇö std::map::find vs BST::find vs linear scan
   benchmark whispers [N]        ΓÇö your HashTable vs unordered_map vs std::map vs BST vs linear
   benchmark crossing [N]        ΓÇö adjacency LIST vs adjacency MATRIX graph crossing (BFS)
   battle warden                 ΓÇö face the Warden of the Foundations
   help                          ΓÇö this screen
   quit                          ΓÇö leave the dungeon)

> selftest crossing
  addRoom: two rooms added, idempotent, absent room absent: OK
  connect: undirected edge ΓÇö both rooms exist, B in A and A in B: OK
  neighbors: C -> {A,B,D}; absent room empty AND no phantom insert: OK
  reachable: A->E true, A->A true, A->Z false (sealed room): OK
  bfsOrder: from A is [A, B, C, D, E], each room once: OK
  dfsOrder: from A is [A, C, D, E, B], each room once: OK
  all phases OK
> map
  Necrothrall -> Skeleton, Lich
  Entrance -> Goblin, Skeleton
  Stair -> Lich, Frostmaw
  Wraith -> Goblin, Shadow Hound, Lich
  Skeleton -> Entrance, Goblin, Necrothrall
  Goblin -> Entrance, Skeleton, Wraith
  Shadow Hound -> Wraith
  Lich -> Wraith, Necrothrall, Stair
  Frostmaw -> Stair
  Oubliette -> (no doors)
  (10 rooms, 10 passages)
> doors Lich
  From Lich: Wraith, Necrothrall, Stair
> reach Entrance Frostmaw
  Yes ΓÇö a path runs from Entrance to Frostmaw.
> reach Entrance Oubliette
  No path from Entrance to Oubliette.
> cross Entrance --bfs
  breadth-first from Entrance:
    Entrance
    Goblin
    Skeleton
    Wraith
    Necrothrall
    Shadow Hound
    Lich
    Stair
    Frostmaw
  (9 rooms reached, level by level)
> cross Entrance --dfs
  depth-first from Entrance:
    Entrance
    Skeleton
    Necrothrall
    Lich
    Stair
    Frostmaw
    Wraith
    Shadow Hound
    Goblin
  (9 rooms reached, deepest-first)
> descend Entrance Lich
  The shortest way from Entrance to Lich is 3 doors.
> descend Entrance Entrance
  The shortest way from Entrance to Entrance is 0 doors.
> descend Goblin Frostmaw
  The shortest way from Goblin to Frostmaw is 4 doors.
> benchmark crossing

-- The Labyrinth: adjacency MATRIX vs adjacency LIST crossing (BFS) (100 iterations per cell) --
  V=     50  matrix=    26.749 us  list=     7.841 us  YourGraph=   345.819 us
  V=    200  matrix=   206.113 us  list=    16.706 us  YourGraph=  1224.858 us
  V=    800  matrix=  2226.125 us  list=    36.780 us  YourGraph=  3596.309 us
  V=   3200  matrix= 27188.038 us  list=   184.910 us  YourGraph= 14708.436 us

The map is SPARSE ΓÇö a few doors per room, not a door to every other room.
The adjacency LIST stores only the doors that exist, so one crossing costs
O(V + E) and stays flat in the map's sparsity. The adjacency MATRIX reserves
V┬▓ slots whether or not the doors exist, so finding a room's neighbors means
scanning a whole row of V ΓÇö one crossing costs O(V┬▓) and the gap explodes as
the map grows. That is why a graph traversal stores the doors that exist: the
list is what scales on a real sparse map. (If the YourGraph column shows `--`,
write bfsOrder() first ΓÇö see `selftest crossing`.)

> quit
The Bard lets the string fall silent. "Go well. I have your
ending already ΓÇö I have been singing it since the first floor."


2. 
A vertex is an item/room, and an edge is the line that connects them (or passage between them). 
The graph stores the connections between the items, while bag only had the items.


3. 
It needs to be undirected because doors are two-way. If you had to make it directed, you would
be creating double the amount of connections needed. If there was only one direction, you could
only walk from A->B (not B->A) on the chart, you could get stuck and never be able to get back to A.


4.
> cross Entrance --bfs
  breadth-first from Entrance:
    Entrance
    Goblin
    Skeleton
    Wraith
    Necrothrall
    Shadow Hound
    Lich
    Stair
    Frostmaw
  (9 rooms reached, level by level)
> cross Entrance --dfs
  depth-first from Entrance:
    Entrance
    Skeleton
    Necrothrall
    Lich
    Stair
    Frostmaw
    Wraith
    Shadow Hound
    Goblin
  (9 rooms reached, deepest-first)
  
 They both use an unordered set for the 'visited' container. BFS uses a queue for 'frontier' and
 DFS uses a stack. Since queue is FIFO, BFS looks at them and spits them back out in order. Stack
 is LIFO, so it goes down the chart first and then can start returning the items.