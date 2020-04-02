**(i.e. a first sketch of the methods of the board class we need for the web interface and the server communication)**

## Web interface methods
Here is a list of methods of the _board_ class that are needed in the web interface.

- [ ] _get_size_(): this method should return the dimension of the board as a tuple of two numbers

   Currently, the shape of the board is allowed to be non-rectangular.  It is at present possible to get a list of all integer squares which are part of the board.  Is this sufficient, or should we force all boards to be rectangular?
--- 
- [ ] _get_tile_type_(p): this method should return the type of the tile in position p (which will be passed as a tuple (x,y)); returns: empty, mountain, pass, fort, arsenal (when implemented)
---
- [ ] _get_tile_occupant_(p): this method should return the current occupant of the tile in position p (which will be passed as a tuple (x,y)); returns: a tuple whose first entry is the type (pawn, horse, artillery, fast artillery, relay, none) and the second is a boolean representing the army (_True_ = player's army, _False_ = opponent's army)

   There may be several occupants in a tile.  They are held in a list.  Otherwise, implementing this is simple, but with the modification that I can either list the type (as in type(piece)) or a short string representing the class ('I' for infantry, for example).  The name of each player is also a string.
The result will be a list of occupants, with each entry having the information desired.

  Since teams will be displayed by piece colors, it makes less sense to return a Boolian for team than a string. Or are you saying white is inherently True and black inherently False? Also, in the future we may want to implement more than 2 teams.
---
- [ ] _get_tile_moves_(p): this method should return the moves that are allowed for the occupant of tile p (which will be passed as a tuple (x,y)); returns: none if no move is allowed or if the tile has no occupant, a list of the tiles the occupant can move to (as coordinates (x,y))

   Same modification as above.  At present, the only unit which does not occupy a square is the arsenal, which cannot move.  However, keeping this as a possibility leaves future compelling options open.
---
- [x] _move_tile_occupant_(start, end): this method moves the occupant of position _start_ (if any) to the new position _end_ (if allowed); returns: _False_ if there is no occupant in position _start_ or if the move is not allowed, _True_ if the move is accomplished

This is already implemented, as:

    def move_piece(self, game_piece, new_location, impassable_squares)

It also rechecks that the move is valid when attempting to carry it out.

---

## Debug
- [x] \_\__str_\_\_() should return a (very simple) ASCII representation of the board status