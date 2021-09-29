Welcome to the RMays.ChessEncode wiki!

This is Rich's project to encode text and binary files into a collection of chess games.  This will also decode an encoded collection of chess games into a binary file or text.

MVP for text encoding:

* UI for user to enter plaintext and to submit.
  * Text box is sufficient; the character limit should be as high as possible.
* UI for displaying the resulting games.
  * Text box is probably good enough, OR write to a file (user can decide).
  * Output should be in PGN notation and should include more than just the list of moves (eg. plaintext length, encoding scheme?)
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
* Should we be able to review a 'game' (one of the games in the collection), or is it sufficient to return the PGN of the games instead so they can be seen in another app / website (lichess, chess.com)?
  * Of course it'd be easier if we just returned the string.  Let's do that.
* What should we include in the PGN game header?  We shouldn't leave it blank; there's information we'd like to pass along:
  * Length of plaintext message
  * Encoding scheme
    * We might want a different dictionary (possible characters in the source) that we use in encoding:
      * Hex (letters, numbers, and 2 punctuation marks)
      * Text (alphanumeric, punctuation, spaces, new lines; anything that can be typed on a keyboard)
      * ASCII characters
      * Unicode
      * Binary data (include the original filename in the PGN)
  * Encoding version (maybe)
  * Date encoded (do we need this?  we might not care...)
  * ~Encryption key (if we want to turn this into an Encryption algorithm, we can include the key.)~
    * Nope, wouldn't work; we shouldn't send the key with the encrypted text.  The key should be sent separately.
    * Let's not do encryption.  This is purely encoding.
