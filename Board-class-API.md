**(i.e. a first sketch of the methods of the board class we need for the web interface and the server communication)**

## Web interface methods
Here is a list of methods of the _board_ class that are needed in the web interface.

- [ ] _getSize_(): this method should return the dimension of the board as a tuple of two numbers

- [ ] _getTileType_(p): this method should return the type of the tile in position p (which will be passed as a tuple (x,y)); returns: empty, mountain, pass, fort, arsenal (when implemented)

- [ ] _getTileOccupant_(p): this method should return the current occupant of the tile in position p (which will be passed as a tuple (x,y)); returns: a tuple whose first entry is the type (pawn, horse, artillery, fast artillery, relay, none) and the second is a boolean representing the army (_True_ = player's army, _False_ = opponent's army)

- [ ] _getTileMoves_(p): this method should return the moves that are allowed for the occupant of tile p (which will be passed as a tuple (x,y)); returns: none if no move is allowed or if the tile has no occupant, a list of the tiles the occupant can move to (as coordinates (x,y))

- [ ] _moveTileOccupant_(start, end): this method moves the occupant of position _start_ (if any) to the new position _end_ (if allowed); returns: _False_ if there is no occupant in position _start_ or if the move is not allowed, _True_ if the move is accomplished


## Debug
- [x] \_\__str_\_\_() should return a (very simple) ASCII representation of the board status