Welcome to the RMays.ChessEncode wiki!

This is Rich's project to encode text and binary files into a collection of chess games.  This will also decode an encoded collection of chess games into a binary file or text.

MVP for text encoding:

* UI for user to enter plaintext and to submit.
  * Text box is sufficient; the character limit should be as high as possible.
* UI for displaying the resulting games.
  * Text box is probably good enough, OR write to a file (user can decide).
  * Backend:
    * Convert text into a decimal (of arbitrarily-high precision).
    * Convert a decimal (of arbitrarily-high precision) into a chess game.
      * Create a chess engine that can play chess.  Given a game state (FEN string that includes the board state, current turn, en passant target squares, castling rights), it should return a discrete list of possible moves.  Using these moves, the decimal can be turned into a collection of games (as PGN strings).

Current state:
* Logic for converting text (of any length) into a decimal is complete.
* Chess engine:
  * Given a game state, we return the list of moves.
  * TODO: Detect checkmate, stalemate, 50-move-rule draw, and threefold-repetition draw.

Unanswered questions:
* FEN 